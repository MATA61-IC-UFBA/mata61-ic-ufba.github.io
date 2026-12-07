---
layout: remark
title: MATA61 – Compiladores
footer: 'Representação Intermediária · baseado em Thain, cap. 8'
style: |
  section { font-size: 26px; }
  pre { font-size: 19px; }
  table { font-size: 22px; }
  h1 { color: #1f3a5f; }
---

{::nomarkdown}
template: inverse

# Representação Intermediária

---

# Representação Intermediária (RI)

### MATA61 – Compiladores

Baseado em: Douglas Thain, *Introduction to Compilers and Language Design*, 2ª ed., Cap. 8 – *Intermediate Representations*
<https://www3.nd.edu/~dthain/compilerbook/>

---

## Roteiro

1. Por que uma RI?
2. AST como RI
3. DAG – grafo acíclico dirigido
4. Número de valor e *constant folding*
5. CFG – grafo de fluxo de controle
6. SSA – atribuição única estática
7. RI linear (código de três endereços)
8. RI de máquina de pilha
9. RIs reais: GIMPLE, LLVM IR, bytecode JVM

---

## Processo de compilação

```
  código-fonte
      │  análise léxica (Flex)
      ▼
   tokens
      │  análise sintática (Bison)
      ▼
     AST
      │  análise semântica / tipos
      ▼
 ┌──────────────────────┐
 │  REPRESENTAÇÃO           │  ◀── otimizações e análises
 │  INTERMEDIÁRIA (RI)      │      (módulos RI → RI)
 └──────────────────────┘
      │  geração de código
      ▼
  assembly / bytecode
```

---

## O que é uma RI?

- Representação **entre** a estrutura abstrata da linguagem-fonte e a estrutura concreta do assembly-alvo.
- Projetada com estrutura **simples e regular**, para facilitar:
  - otimização,
  - análise,
  - geração de código eficiente.
- Compiladores modulares: cada otimização é um módulo que **consome e produz a mesma RI** → fácil compor passes em ordens diferentes.

---

## Duas faces de uma RI

| Forma | Para quê |
|---|---|
| **Externa** (texto em arquivo) | Troca entre ferramentas independentes; depuração |
| **Interna** (estrutura de dados em memória) | Algoritmos que percorrem e transformam a RI |

- A forma externa é "legível para o programador determinado", mas não é feita para humanos.
- Há RIs próximas da AST e outras quase iguais ao assembly.
- Alguns compiladores usam **várias RIs**, em camadas de abstração decrescente.

---

## A AST como RI

Funciona quando o objetivo é **emitir assembly sem muita otimização**:

1. Verificação de tipos concluída.
2. Otimizações simples direto na AST (*constant folding*).
3. Percurso **pós-ordem**, emitindo poucas instruções por nó.

> É a abordagem usada no projeto de compilador de um semestre.

---

## Por que a AST não basta em compiladores de produção?

- A estrutura é **rica demais**: cada nó tem muitas opções e subestruturas.
- Exemplo: um nó `ADD` pode significar
  - soma inteira,
  - soma em ponto flutuante,
  - "ou" lógico,
  - concatenação de strings
  
  … dependendo dos tipos envolvidos.
- Isso dificulta transformações robustas e uma representação externa.

- É necessária uma representação de **mais baixo nível e mais explícita**.

---

## DAG – Grafo Acíclico Dirigido

- Pode ter **estrutura de grafo** (nós compartilhados), não só árvore.
- Nós **muito simples**: praticamente só tipo e valor.
- Consequência: **mais tipos de nó**, cada um explícito sobre seu propósito (`IADD`, `FADD`, `ITOF`, `DEREF`...).

---

## Estrutura de dados de um DAG

```c
typedef enum {
    DAG_ASSIGN, DAG_DEREF,
    DAG_IADD,   DAG_IMUL,  /* ... */
    DAG_NAME,   DAG_FLOAT_VALUE, DAG_INTEGER_VALUE
} dag_kind_t;

struct dag_node {
    dag_kind_t kind;
    struct dag_node *left;
    struct dag_node *right;
    union {
        const char *name;
        double float_value;
        int integer_value;
    } u;
};
```

---

## Exemplo: 

`x = (a+10)*(a+10)`


- **AST** (estrutura sintática)
```
        ASSIGN
       /      \
      x       MUL
            /     \
         ADD       ADD
        /   \     /   \
       a    10   a    10
```


- **DAG** (após tipos; `a` é float)
```
      ASSIGN
     /      \
    x       FMUL
            | |  (2 arestas)
           FADD
          /    \
         a     ITOF
                |
                10
```

- `ITOF`: conversão inteiro → float explícita.
- `FADD`, `FMUL`: operações de ponto flutuante explícitas.
- `a+10` é calculado **uma única vez** e usado duas vezes.

---

## DAG e cálculo de endereços: 

`x = a[i]`

- **AST**
```
     ASSIGN
    /      \
   x      LOOKUP
          /    \
         a      i
```


- **DAG**
```
     ASSIGN
    /      \
   x      DEREF
            |
           IADD
          /    \
         a     IMUL
              /    \
             i      4
```


- Endereço = início de `a` + `i` * tamanho do elemento (da tabela de símbolos).
- Cálculos de endereço explícitos podem ser **compartilhados e otimizados**.

---

## Expandindo variáveis locais

Se `a` está em `FP+16` e `i` em `FP+20`:

```
ASSIGN
├── x
└── DEREF
    └── IADD
        ├── DEREF            (#a)
        │   └── IADD(FP, 16)
        └── IMUL
            ├── DEREF        (#i)
            │   └── IADD(FP, 20)
            └── 4
```

Último passo antes da geração de código: o DAG já mostra o acesso à pilha via *frame pointer*.

---

## Construindo o DAG: método 'value-number'

- Um **vetor** em que cada entrada guarda: tipo do nó + índices dos filhos.
- Antes de criar um nó, **procura** um equivalente no vetor e o reutiliza.
- Construção por percurso **pós-ordem** da AST.

| # | Tipo | Esq. | Dir. | Valor |
|---|---   |---   |---   |---    |
| 0 | NAME |      |      | x     |
| 1 | NAME |      |      | a     |
| 2 | INT  |      |      | 10    |
| 3 | ITOF | 2    |      |       |
| 4 | FADD | 1    | 3    |       |
| 5 | FMUL | 4    | 4    |       |
| 6 | ASSIGN | 0  | 5    |       |

Busca linear tem custo polinomial, mas os DAGs são pequenos (um por expressão).

---

### Representação externa do DAG

Toda a informação está no **tipo do nó**

```
ASSIGN(x,DEREF(IADD(DEREF(IADD(FP,16)),
                    IMUL(DEREF(IADD(FP,20)),4))))
```

- Baixas legibilidade e redigibilidade.
- Trivial de imprimir e trivial de analisar sintaticamente.
- Ideal para passar entre estágios de análise e otimização.


---

### Otimização no DAG: *constant folding*

Reduzir uma expressão só com constantes a **um único valor**.

```
ConstantFold(DagNode n):
  se n é folha:
      retorna
  senão:
      n.left  = ConstantFold(n.left)
      n.right = ConstantFold(n.right)
      se n.left e n.right são constantes:
          n.value = n.operator(n.left, n.right)
          n.kind  = constante
          remove n.left e n.right
```

O programador mantém a forma legível; o executável tem o valor da constante.

É um caso particular de **execução parcial** 
- parte do programa roda em tempo de compilação.

---

### *Constant folding* em ação: 

`secs = days*24*60*60`

```
  ASSIGN                 ASSIGN                 ASSIGN
  ├─ secs                ├─ secs                ├─ secs
  └─ IMUL                └─ IMUL                └─ IMUL
     ├─ days                ├─ days                ├─ days
     └─ IMUL                └─ IMUL                └─ 86400
        ├─ 24                  ├─ 3600
        └─ IMUL                └─ 24
           ├─ 60
           └─ 60
```

`IMUL(60,60)` → `3600`; depois `IMUL(3600,24)` → `86400`.

---

### Limite do DAG

- O DAG é bom para **expressões**, mas não para **fluxo de controle** ou estruturas ordenadas.
- Subexpressões comuns são fundidas supondo que:
  - podem ser avaliadas em qualquer ordem (respeitando precedência);
  - os valores no DAG **não mudam**.
- Essa suposição falha com:
  - vários comandos que modificam variáveis;
  - laços e desvios que repetem ou pulam comandos.

> Como representar a estrutura de controle?

---

## CFG – Grafo de Fluxo de Controle

- Grafo dirigido (**possivelmente cíclico**).
- Cada nó é um **bloco básico**: sequência de comandos sem desvios internos.
- Arestas: fluxos de controle possíveis entre blocos.
- `if` / `switch` → **ramificações**.
- `for` / `while` → **arestas de retorno**.

---

## Exemplo de CFG


```c
for(i=0;i<10;i++) {
    if(i%2==0) {
        print "even";
    } else {
        print "odd";
    }
    print "\n";
}
return;
```

<img src="./controlflow.png" width="25%">

---

## CFG × AST

- Na AST, as três expressões de controle do `for` são **filhos diretos** do nó do laço.
- No CFG, cada uma aparece **na ordem em que é executada**.
- No `if`, cada ramo tem aresta para o nó seguinte → é fácil **rastrear a execução** de um componente ao próximo.

- Uso típico: CFG para a estrutura de alto nível + DAG/RI linear dentro de cada bloco básico.

---

## SSA – Atribuição Única Estática

- Muito usada em **otimizações complexas** (Cytron et al., 1991).
- Usa o CFG e impõe uma restrição: **variáveis não mudam de valor**.
- Cada nova atribuição cria uma **nova versão** da variável.


```c
int x = 1;
int a = x;
int b = a + 10;
x = 20 * b;
x = x + 30;
```

```c
int x_1 = 1;
int a_1 = x_1;
int b_1 = a_1 + 10;
x_2 = 20 * b_1;
x_3 = x_2 + 30;
```

---

## SSA e a função 'φ (phi)'

Quando dois ramos atribuem valores diferentes à mesma variável:


```c
if(y<10) {
   x=a;
} else {
   x=b;
}
```

```c
if(y_1<10) {
   x_2=a;
} else {
   x_3=b;
}
x_4 = phi(x_2,x_3);
```


- `φ(x, y)`: qualquer um dos valores pode ser escolhido em tempo de execução.

---

## RI linear

- **Sequência ordenada de instruções**, próxima do assembly.
- Perde a flexibilidade do DAG (que não fixa uma ordem).
   - … mas captura **expressões, comandos e fluxo de controle** numa única estrutura e
     permite otimizações que atravessam várias expressões.
- Não há padrão universal: tipicamente um **assembly idealizado** com muitos (ou infinitos) registradores.

---

## RI linear: 

 `x = (a+10)*(a+10)`

`LOAD`/`STOR` movem valores entre memória e registradores; operações de três endereços leem dois registradores e escrevem em um terceiro.

```
1. LOAD a        -> %r1
2. LOAD $10      -> %r2
3. ITOF %r2      -> %r3
4. FADD %r1, %r3 -> %r4
5. FMUL %r4, %r4 -> %r5
6. STOR %r5      -> x
```

- Cada instrução cabe numa **4-tupla** de tamanho fixo (operação + até 3 argumentos).
- Representação externa direta.

---

## Registradores virtuais e tempo de vida

Um novo registrador virtual para cada valor calculado 
   - É fácil ver o **tempo de vida** (da primeira escrita ao último uso).

```
1. LOAD a        -> %r1      vivos: %r1
2. LOAD $10      -> %r2      vivos: %r1 %r2
3. ITOF %r2      -> %r3      vivos: %r1 %r2 %r3
4. FADD %r1, %r3 -> %r4      vivos: %r1 %r3 %r4
5. FMUL %r4, %r4 -> %r5      vivos: %r4 %r5
6. STOR %r5      -> x        vivos: %r5
```

Tempo de vida de `%r1`: instrução 1 até 4.

---


## RI de máquina de pilha

- Executa numa **máquina virtual de pilha**, sem registradores tradicionais.
- `PUSH`: empilha variável ou literal. `POP`: desempilha e grava na memória.
- Binários (`FADD`, `FMUL`): desempilham 2, empilham o resultado.
- Unários (`ITOF`): desempilham 1, empilham 1.
- Utilitários, como `COPY` (duplica o topo).
- Geração: percurso **pós-ordem**:
   - `PUSH` por folha, operação por nó interno, `POP` na atribuição.

---

## Máquina de pilha: execução do exemplo (a = 5.0)

```
PUSH a  ;  
PUSH 10  ;  
ITOF  ;  
FADD  ;  
COPY  ;  
FMUL  ;  
POP x
```

| Op     | PUSH a | PUSH 10 | ITOF | FADD | COPY | FMUL | POP x |
|---     |---     |---      |---   |---   |---   |---   |---|
| topo   | 5.0    | 10      | 10.0 | 15.0 | 15.0 | 225.0 | – |
| abaixo | –      | 5.0     | 5.0  | –    | 15.0 | –    | – |

---

## Máquina de pilha: prós e contras

**Vantagens**
- Muito mais **compacta** que 3-tuplas/4-tuplas (não registra registradores).
- Fácil de implementar num **interpretador** simples.

**Desvantagens**
- Mais difícil traduzir para assembly baseado em registradores: os nomes explícitos se perdem.
- Para otimizar, é preciso reconstruir as dependências implícitas em forma explícita (DAG ou RI linear com registradores).

---

## Comparando as RIs

| RI  | Nível | Ordem fixa? | Bom para |
|---  |---    |---          |---       |
| AST | alto  | não         | compilador simples, otimizações locais |
| DAG | médio | não         | expressões, subexpressões comuns, *folding* |
| CFG | estrutura | entre blocos | fluxo de controle, laços, desvios |
| SSA | sobre o CFG | – | otimizações complexas, fluxo de dados |
| Linear (3 end.) | baixo | sim | reordenação, tempo de vida, registradores |
| Pilha | baixo | sim | compacidade, interpretação |

---

## RIs reais: a função de exemplo

```c
float f( int a, int b, float x ) {
    float y = a*x*x + b*x + 100;
    return y;
}
```

Vamos ver como três compiladores (versões de 2017) a representam:
**GIMPLE** (GCC), **LLVM IR** e **bytecode JVM**.

---

## GIMPLE (GCC)

C drasticamente simplificado: um operador por comando, em SSA; laços com `goto`.

```c
f (int a, int b, float x)
{
  float D.1597; float D.1598; /* ... */ float y;

  D.1597 = (float) a;
  D.1598 = D.1597 * x;
  D.1599 = D.1598 * x;
  D.1600 = (float) b;
  D.1601 = D.1600 * x;
  D.1602 = D.1599 + D.1601;
  y = D.1602 + 1.0e+2;
  D.1603 = y;
  return D.1603;
}
```

Cada valor SSA é uma variável local; o tipo do operador vem da declaração.

---

## LLVM IR

```llvm
define float @f(i32 %a, i32 %b, float %x) #0 {
  %1 = alloca i32, align 4
  %2 = alloca i32, align 4
  %3 = alloca float, align 4
  %y = alloca float, align 4
  store i32 %a, i32* %1, align 4
  store i32 %b, i32* %2, align 4
  store float %x, float* %3, align 4
  %4 = load i32* %1, align 4
  %5 = sitofp i32 %4 to float
  %6 = load float* %3, align 4
  %7 = fmul float %5, %6
  ...
  %15 = fadd float %14, 1.000000e+02
  store float %15, float* %y, align 4
  %16 = load float* %y, align 4
  ret float %16
}
```

- `alloca` reserva locais; cálculos em SSA; **tipo e alinhamento explícitos** em cada passo.

---

## Bytecode JVM

Máquina **de pilha** abstrata; `.class` contém bytecode binário. 
- Interpretação
- Compilação *just-in-time* (JIT).

```
 0: iload   1    // a
 1: i2f
 2: fload   3    // x
 4: fmul
 5: fload   3
 7: fmul
 8: iload   2    // b
```

```
 9: i2f
10: fload   3
12: fmul
13: fadd
14: ldc     #2   // 100
16: fadd
17: fstore 4     // y
19: fload   4
21: freturn
```


- Parâmetros são as primeiras variáveis locais; constantes ficam numa tabela do `.class`.

---

# Exercício

Para `z = (b*2 + b*2) * 3 + 4*5`, com `b` do tipo `int`:

1. Desenhe a **AST**.
2. Construa o **DAG** e a **tabela de número de valor**.
3. Aplique ***constant folding***.
4. Escreva a **RI linear** e anote os registradores vivos.
5. Escreva a versão em **máquina de pilha** e simule com `b = 3`.

---

## Leituras complementares

- R. Cytron, J. Ferrante, B. Rosen, M. Wegman, F. K. Zadeck. *Efficiently computing static single assignment form and the control dependence graph.* ACM TOPLAS 13(4), 1991. <https://doi.org/10.1145/115372.115320>
- J. Merrill. *Generic and GIMPLE: A new tree representation for entire functions.* GCC Developers Summit, 2003.
- C. Lattner, V. Adve. *LLVM: A Compilation Framework for Lifelong Program Analysis & Transformation.* CGO, 2004. <https://dl.acm.org/citation.cfm?id=977673>
- D. Thain. *Introduction to Compilers and Language Design*, 2ª ed., Cap. 8. <https://www3.nd.edu/~dthain/compilerbook/>

---

## Resumo

- RI = ponte entre fonte e alvo, com estrutura **simples e regular**.
- **DAG** para expressões; **CFG** para controle; **SSA** para otimizações.
- **RI linear** e **pilha** aproximam-se do código final.
- Compiladores reais (GCC, LLVM, JVM) combinam essas ideias.

{:/}

