---
layout: remark
title: MATA61 – Compiladores
footer: 'Organização de Memória · baseado em Thain, cap. 9'
style: |
  section { font-size: 26px; }
  pre { font-size: 19px; }
  table { font-size: 22px; }
  h1 { color: #1f3a5f; }
---

{::nomarkdown}
template: inverse

# Organização de Memória

---

# Organização de Memória


Baseado em: Douglas Thain, *Introduction to Compilers and Language Design*, 2ª ed., Cap. 9 – *Memory Organization*
<https://www3.nd.edu/~dthain/compilerbook/>

---

## Roteiro

1. Por que estudar a memória antes do assembly?
2. Segmentação lógica: código, dados, heap, pilha
3. Proteção, *page fault* e *segmentation fault*
4. Crescimento do heap (`brk`) e da pilha (*guard page*)
5. Gerência do heap: `malloc`, `free`, fragmentação, estratégias *fit*
6. Gerência da pilha: *frames*, *frame pointer*, convenções de chamada
7. Localizando dados: globais, locais, heap, arrays, structs
8. Carga de programas: *binary blob*, `a.out`, ELF

---

## Onde estamos no compilador?

```
     AST

      │  análise semântica
      ▼

 Representação Intermediária  

      │
      │  ┌───────────────────────────────────────┐
      │  │  ORGANIZAÇÃO DE MEMÓRIA                       │
      │  │  onde ficam código, globais, locais,          │
      │  │  parâmetros e dados dinâmicos?                │
      │  └───────────────────────────────────────┘
      ▼
  
  Geração de assembly
```

Antes de traduzir a RI para assembly, é preciso saber **como a memória de um programa em execução está organizada**.

---

## Modelo de memória plana

Um programa vê a memória como uma **sequência linear de palavras**, com endereços de 0 até um número grande (ex.: 4 GB num processador de 32 bits).

<img src="./figs/fig9.1.png" width="100%">

- Em princípio, código e dados poderiam estar misturados em qualquer ordem.
- A CPU poderia até modificar o próprio código em execução.
- Programar assim seria **complexo, confuso e difícil de depurar**.

---

## Segmentação lógica

Por convenção, a memória é dividida em **segmentos lógicos**: faixas sequenciais de endereços, cada uma com um propósito e uma estratégia de gerência.


<img src="./figs/fig9.2.png" width="95%">

- O **heap** cresce "para cima" (endereços maiores).
- A **pilha** cresce "para baixo" (endereços menores).
- Entre eles, uma região **inválida**, que só é usada quando um dos segmentos avança sobre ela.

---

## Os quatro segmentos

| Segmento | Conteúdo | Em C |
|---|---|---|
| **Código** (*text*) | código de máquina | corpos das funções |
| **Dados** | dados globais; leitura/escrita e somente leitura | variáveis globais, constantes |
| **Heap** | memória gerida dinamicamente | `malloc`/`free` (`new`/`delete`) |
| **Pilha** | estado da execução e variáveis locais em uso | *frames* das funções |

O 'topo' do heap é historicamente chamado de ***break***.

---

## Sem proteção: sistemas embarcados

- Em computadores simples (embarcados, microcontroladores), segmentos são **apenas uma convenção**.
- Nada impede o uso indevido da memória.
- Se o heap crescer demais e invadir a pilha (ou vice-versa):
  - o programa **trava** (com sorte), ou
  - sofre **corrupção silenciosa de dados** (sem sorte).

---

## Com SO: multiprogramação e proteção

<img src="./figs/fig9.3.png" width="95%">


- Cada processo tem seu **espaço de memória privado**, com a ilusão de começar no endereço zero.
- Pode acessar a própria memória livremente, mas **não** a de outros processos.
- Dentro do seu espaço, cada processo organiza seus próprios segmentos.

---

## Permissões por segmento

Ao carregar o programa, alguns SOs definem permissões conforme o propósito:

| Região             | Permissão |
|---                 |---        |
| Dados, heap, pilha | leitura e escrita |
| Constantes         | somente leitura |
| Código             | leitura e execução |
| Área não usada     | nenhuma |

- Protege o processo de **acidentes**: código não pode ser modificado; dados do heap não podem ser executados.

---

## *Page fault* e *segmentation fault*

1. O processo acessa memória de forma proibida ou acessa a área não usada.
2. Ocorre um ***page fault***: o controle passa ao SO.
3. O SO examina o processo e o endereço que causou a falha.
4. Se o acesso viola a segmentação lógica, o processo é encerrado com a mensagem:

```
Segmentation fault
```

---

## Crescimento do heap: `brk`

- O processo recebe inicialmente **pouca memória** para o heap e a gerencia internamente (`malloc`/`free`).
- Se ela se esgotar, o processo pede mais ao SO.
- No Unix tradicional: chamada de sistema **`brk`**, que pede para estender o heap até um novo endereço.
  - SO concorda: aloca novas páginas no início da área inválida.
  - SO recusa: `brk` devolve erro e `malloc` devolve **ponteiro nulo**, que o programa precisa tratar.

---

## Crescimento da pilha: *guard page*

- A pilha cresce a cada chamada de função ou nova variável local: é difícil saber **quando** pedir mais.
- Solução dos SOs modernos: uma ***guard page*** no topo da área inválida, adjacente à pilha.

```
   ... │  área inválida  │ guard page │ ← pilha atual ...
```

1. A pilha avança sobre a *guard page* → *page fault*.
2. O SO percebe que o endereço está na *guard page*.
3. Aloca mais páginas para a pilha, ajusta permissões e **desloca a guard page** para baixo.

- Limites: políticas do SO controlam quanta memória um processo ou usuário pode consumir.

---

## Segmentação em hardware x paginação

- Por décadas, a segmentação foi implementada **em hardware**: 
a CPU mantinha uma tabela de segmentos (início, tamanho, permissões).
   - Usada em SOs até os anos 1980; depois, substituída pela **paginação**, mais simples e flexível.

- Exemplo: 

O 'x86', do 8086 ao Pentium, suportava segmentação no modo protegido de 32 bits; as arquiteturas de **64 bits** oferecem apenas paginação.

- A **segmentação lógica** continua sendo a forma útil de organizar programas na memória.

---
# Gerência do heap

## Quem gerencia o heap?

- O SO **não** controla a organização interna do heap, só limita o tamanho total.
- Quem gerencia é a **biblioteca padrão** ou o **suporte de tempo de execução** ligado ao programa.
  - C: `malloc` e `free`
  - C++: `new` e `delete`
  - Outras linguagens: implicitamente, ao criar e descartar objetos e arrays.

---

## Implementação simples: lista encadeada de blocos

```c
struct chunk {
    enum { FREE, USED } state;
    int size;
    struct chunk *next;
    struct chunk *prev;
    char data[0];
};
```

- Cada bloco registra **estado** (livre/em uso), **tamanho** e ponteiros para os vizinhos.
- `data[0]`: array de tamanho zero, um truque para tratar `data` como **array de tamanho variável**, desde que a memória exista.

---

## `malloc(100)`: dividindo um bloco

Estado inicial: um único bloco livre.

```
┌──────┬──────┬─────────────────────────────────────────┐
│ FREE │ 1000 │                  data                   │
│ prev │ next │                                         │
└──────┴──────┴─────────────────────────────────────────┘
```

Após `malloc(100)`: um novo cabeçalho é escrito no `data` após 100 bytes.

```
┌──────┬─────┬──────┐┌──────┬─────┬──────────────────────┐
│ USED │ 100 │ data ││ FREE │ 900 │         data         │
│ prev │next │      ││ prev │next │                      │
└──────┴─────┴──────┘└──────┴─────┴──────────────────────┘
```

- `malloc` devolve o endereço de `data`, não o nó da lista (detalhe de implementação).
- Sem bloco grande o suficiente → pede ao SO com `brk`.

---

## `free` e o perigo de escrever fora do bloco

- `free`: marca o bloco como `FREE` e o **funde** com vizinhos livres.
- Escrever fora dos limites de um bloco pode:
  - afetar **outros blocos**;
  - corromper a **própria lista encadeada** → comportamento imprevisível no próximo `malloc` ou `free`.

> Pergunta: por que um *buffer overflow* no heap pode só se manifestar muito depois do erro?

---

## Fragmentação de memória

- Se a memória fosse liberada sempre na ordem inversa da alocação, o heap ficaria bem dividido.
- Na prática, aloca-se e libera-se **em qualquer ordem**.
- Com o tempo, o heap vira uma mistura de blocos de tamanhos variados, usados e livres: **fragmentação**.

```
│USED│free│ USED │f│USED│ free │USED│f│ USED │ free │
```

- Muitos blocos pequenos livres, nenhum grande o bastante → o heap precisa crescer, e os pedaços pequenos ficam sem uso.
- Em C, blocos em uso **não podem ser movidos**: a fragmentação não pode ser corrigida depois, só **evitada** na escolha de onde alocar.

---

## Estratégias de alocação

| Estratégia | Como escolhe o bloco | Efeito |
|---|---|---|
| **Best Fit** | o **menor** bloco livre que caiba (lista inteira) | preserva blocos grandes, mas gera fragmentos minúsculos |
| **Worst Fit** | o **maior** bloco livre (lista inteira) | contraintuitivamente, reduz fragmentação ao evitar sobras inúteis |
| **First Fit** | o **primeiro** que caiba, a partir do início | menos trabalho, mas cresce com o tamanho da lista |
| **Next Fit** | o próximo que caiba, a partir do **último ponto examinado** | menos trabalho por alocação; distribui alocações pelo heap |

Sabedoria convencional para alocadores de uso geral: **Next Fit** tem bom desempenho com fragmentação aceitável.

---

# Gerência da pilha


## Pilha, *stack pointer* e *frames*

- A pilha registra o **estado atual** do programa em execução.
- ***Stack pointer*** (SP): registrador com o endereço onde o próximo item será empilhado ou desempilhado.
- Convenção confusa: como a pilha cresce para baixo,
  - **empilhar** → SP vai para um endereço **menor**;
  - **desempilhar** → SP vai para um endereço **maior**;
  - o "topo" da pilha está no **menor endereço**.
- Cada chamada de função ocupa um ***stack frame*** com parâmetros e variáveis locais: empilhado na chamada, desempilhado no retorno.

---

## *Frame pointer*

- Registrador que indica o **início do frame atual** (também chamado *base pointer*).
- O código da função usa o FP para localizar **parâmetros e variáveis locais**.

`main` chama `f`, que chama `g`; parando no meio de `g`:

```
            ┌────────────────────────┐
  frame     │ parâmetros de main     │
  de main   │ FP antigo              │
            │ variáveis locais       │
            ├────────────────────────┤
            │ endereço de retorno    │
  frame     │ parâmetros de f        │
  de f      │ FP antigo              │
            │ variáveis locais       │
            ├────────────────────────┤
            │ endereço de retorno    │
  frame     │ parâmetros de g        │ ← Frame Pointer
  de g      │ FP antigo              │
            │ variáveis locais       │ ← Stack Pointer
            └────────────────────────┘
               ↓ (a pilha cresce para baixo) ↓
```

---

## Convenção de chamada

- Ordem e detalhes do frame variam entre arquiteturas e SOs.
- Se chamador e chamado **concordam** sobre o conteúdo do frame, qualquer função pode chamar outra, mesmo escrita em **outra linguagem** ou gerada por **outro compilador**.
- Esse acordo sobre o **registro de ativação** é a ***calling convention***, descrita em documentos técnicos usados por projetistas de compiladores, SOs e bibliotecas.

Duas grandes famílias (com variações entre elas):

1. argumentos **na pilha**;
2. argumentos **em registradores**.

---

## Convenção de pilha

Argumentos empilhados **em ordem inversa**; `CALL` salta e deixa o endereço de retorno:

```
PUSH $20
PUSH $10
CALL f
```

Ao iniciar, `f` salva o FP antigo e reserva espaço para suas locais.

```
  ┌──────────────────────┐
  │ 2º argumento (20)    │
  │ 1º argumento (10)    │
  │ endereço de retorno  │
  │ FP antigo            │ ← Frame Pointer
  ├──────────────────────┤
  │ variáveis locais     │
  │                      │ ← Stack Pointer
  └──────────────────────┘
      ↓ (cresce para baixo)
```

- Argumentos em posições fixas **acima** do FP; locais **abaixo**.
- Ordem inversa permite **número variável de argumentos**: o 1º está sempre 2 palavras acima do FP, o 2º, 3 palavras acima, e assim por diante.

---

## Convenção de registradores

Suponha que `%R10`, `%R11`, ... sejam reservados para argumentos:

```
MOVE $10 -> %R10
MOVE $20 -> %R11
CALL f
```


```
  ┌──────────────────────┐
  │ endereço de retorno  │
  │ FP antigo            │ ← Frame Pointer
  │ 1º argumento (10)    │
  │ 2º argumento (20)    │
  ├──────────────────────┤
  │ variáveis locais     │
  │                      │ ← Stack Pointer
  └──────────────────────┘
      ↓ (cresce para baixo)
```


- `f` usa os valores direto dos registradores: **evita acessos à memória**.
- Se `f` chamar outras funções, precisa **salvar** os registradores de argumento → o frame reserva espaço para eles, abaixo do endereço de retorno e do FP antigo.
- Mais argumentos que registradores → os excedentes vão para a pilha.

---

## Pilha × registradores

- Na visão geral, a escolha **importa pouco**: o essencial é que todos concordem com os detalhes.
- Vantagem dos registradores: uma ***leaf function*** (que não chama outras) calcula um resultado simples **sem acessar a memória**.
- Registradores são preferidos em arquiteturas com **muitos registradores** que ficariam ociosos.
- É possível **misturar** convenções num programa, desde que chamador e chamado saibam. Ex.: nos compiladores Microsoft para x86, `cdecl` usa a pilha e `fastcall` usa registradores para os dois primeiros argumentos.

---

# Localizando dados

## Cálculo de endereços por classe de armazenamento

Para cada dado, o compilador precisa gerar um **cálculo de endereço** sem ambiguidade, a partir das informações do símbolo.

| Classe | Como localizar |
|---|---|
| **Global** | o compilador passa o **nome** ao montador, que escolhe o cálculo |
| **Local** | **deslocamento** relativo ao *frame pointer* |
| **Heap** | via **ponteiro** guardado numa global ou local, depois desreferenciado |

---

## Dados globais: três formas de endereço

- **Absoluto**: localização exata na memória. Simples, mas ocupa uma palavra inteira (ex.: 64 bits) → várias instruções (RISC) ou instruções de várias palavras (CISC).
- **Relativo a uma base** (*base-relative*): registrador com endereço-base + deslocamento fixo dado pelo montador.
  - Ex.: início do segmento de dados + deslocamento; início do código + deslocamento.
  - Útil em **bibliotecas carregadas dinamicamente**, cuja posição não é fixa.
- **Relativo ao PC** (*PC-relative*): distância em bytes entre a instrução e o dado, codificada na instrução, se for pequena (ex.: 16 bits). Feito pelo montador, invisível ao programador.

---

## Dados locais e parâmetros

- Variáveis locais ficam na pilha: uma mesma variável **não ocupa sempre o mesmo endereço absoluto**.
- Com **recursão**, podem existir **várias instâncias** da mesma variável ao mesmo tempo.

```c
int fat(int n) {
    int r;                     // uma instância de r por chamada ativa
    if (n <= 1) return 1;
    r = n * fat(n - 1);
    return r;
}
```

- Por isso, locais são sempre um **deslocamento relativo ao FP** (positivo ou negativo, conforme a convenção).
- Parâmetros são um caso especial de locais: a posição é dada pela **ordem** do parâmetro.

> Ligação com a aula anterior: o DAG expandido usava `DEREF(IADD(FP,16))` para `a`.

---

## Arrays

Um array pode estar em memória global, local ou no heap; seu início é encontrado por um dos métodos anteriores.

```
address(a[i]) = address(a) + sizeof(type) * i
```

E o **tamanho** do array?

- **Linguagem insegura (C)**: não fazer nada. Acesso fora dos limites → endereço fora do array → caos. Em aplicações em que desempenho é tudo, a simplicidade compensa.
- **Abordagem segura**: guardar o tamanho no **endereço-base** do array e verificar o índice antes de calcular o endereço.

---

## Verificação de limites: o custo

A cada `a[i]`, o código gerado precisa:

1. Calcular o endereço de `a`.
2. Carregar o tamanho de `a` num registrador.
3. Comparar o índice `i` com o registrador.
4. Se `i` estiver fora dos limites, **lançar exceção**.
5. Senão, calcular o endereço de `a[i]` e continuar.

- Padrão tão comum que algumas arquiteturas dão suporte: o x86 tem a instrução **`BOUND`**, que compara um valor com dois limites e lança uma "Array Bounds Exception".

---

## Structs

- Na memória, uma struct é como um array, mas com itens de **tamanhos irregulares**.
- Acesso a um campo: endereço do início da struct + **deslocamento** do campo (o *structure tag*).
- Não há verificação de limites: os deslocamentos são **fixos em tempo de compilação**.

```c
struct card { int suit; int rank; };
struct deck { int is_shuffled; struct card cards[52]; };
struct deck d;

d.cards[10].rank = 10;
```

```
address(d.cards[10].rank) =
      address(d)
    + offset(cards)
    + sizeof(struct card) * 10
    + offset(rank)
```

---

## Atividade: calculando endereços

Suponha `int` com 4 bytes, sem preenchimento (*padding*).

1. Calcule `offset(cards)`, `sizeof(struct card)`, `offset(rank)` e o deslocamento total de `d.cards[10].rank` em relação a `address(d)`.
2. Se `d` for **local**, a 64 bytes abaixo do FP, escreva o endereço como expressão sobre `FP`.
3. Escreva o DAG (aula anterior) para `d.cards[i].rank = 10`, com `i` local em `FP-8`.
4. Como mudaria o cálculo se `d` fosse um ponteiro `struct deck *p` para o heap?

---

# Carga de programas

## *Binary blob*

O executável é uma **cópia bruta** de código, dados e estado inicial de heap e pilha. O SO carrega o arquivo e salta para a primeira posição.

Limitações:
- **desperdiça espaço** com dados não inicializados (um grande array global de zeros é gravado zero a zero);
- o SO não sabe como o programa usará a memória → **não define permissões** por segmento;
- **não há identificação** de que o arquivo é executável.

Ainda usado onde simplicidade é essencial: o **primeiro estágio do boot** do PC (um setor do disco) e **sistemas embarcados** com programas de poucos KB.

---

## Formato `a.out`

Usado por muitos anos no Unix clássico (o primeiro montador do Unix gravava em `a.out` por padrão, e o nome ficou).

```
 ┌────────┬────────┬────────┬───────────┐
 │ Header │  Text  │  Data  │  Symbols  │
 └────────┴────────┴────────┴───────────┘
```

Cabeçalho:

| Campo | Significado |
|---|---|
| *Magic number* | identifica executável, objeto não ligado ou biblioteca |
| Tamanho de *text* | bytes de código |
| Tamanho de *data* | dados **inicializados** presentes no arquivo |
| Tamanho de BSS | dados **não inicializados** (não gravados; alocados na carga) |
| Tamanho da tabela de símbolos | nomes e posições, para o depurador |
| *Entry point* | endereço inicial (tipicamente `main`) |

BSS: *Block Started by Symbol*, de um montador do IBM 704 nos anos 1950.

---

## ELF – *Extensible Linking Format*

- Amplamente usado para **executáveis, arquivos-objeto e bibliotecas compartilhadas**.
- Como `a.out`, tem seções de código, dados e BSS, mas também **número arbitrário** de seções extras: depuração, código de inicialização e finalização, metadados das ferramentas…
- Há mais **seções** no arquivo do que **segmentos** na memória: uma **tabela de seções** indica como várias seções são mapeadas num segmento.

```
 ┌───────────────────┐
 │ File Header       │
 │ Program Header    │
 │ Code Section      │
 │ Data Section      │
 │ Read-Only Section │
 │ ...               │
 │ Section Header    │
 └───────────────────┘
```

---

## Para explorar no terminal (complemento)

```c
// mem.c
#include <stdio.h>
#include <stdlib.h>
int global_init = 42;          // data
int global_zero[100000];       // bss
const char *msg = "ola";       // rodata
int main(void) {
    int local = 0;
    int *heap = malloc(16);
    printf("codigo %p\nglobal %p\nbss    %p\nheap   %p\npilha  %p\n",
           (void *)main, (void *)&global_init, (void *)global_zero,
           (void *)heap, (void *)&local);
    return 0;
}
```

```sh
gcc -o mem mem.c && ./mem
size mem                 # tamanhos de text, data e bss
readelf -S mem           # seções do ELF
readelf -l mem           # segmentos e mapeamento seção → segmento
```

- Perguntas: a ordem dos endereços confere com a Figura 9.2? Por que `global_zero` não aumenta o tamanho do arquivo?

---

## Resumo

- A memória do processo é organizada em **segmentos lógicos**: código, dados, heap e pilha.
- O SO protege segmentos com **permissões**; violações viram ***segmentation fault***.
- O **heap** é gerido pela biblioteca (`malloc`/`free`); estratégias *fit* buscam reduzir a **fragmentação**.
- A **pilha** guarda *frames*; a **convenção de chamada** garante a interoperabilidade.
- O compilador gera **cálculos de endereço** diferentes para globais, locais, heap, arrays e structs.
- Formatos de executável (*blob*, `a.out`, ELF) dizem ao SO **como carregar** o programa.

**Próximo passo:** tradução da RI para assembly.

---

## Leituras complementares

- R. Arpaci-Dusseau, A. Arpaci-Dusseau. *Operating Systems: Three Easy Pieces*. Arpaci-Dusseau Books, 2015. <http://www.ostep.org>
- J. R. Levine. *Linkers and Loaders*. Morgan Kaufmann, 1999.
- P. R. Wilson. *Uniprocessor Garbage Collection Techniques*. LNCS 637, 1992. <https://link.springer.com/chapter/10.1007/BFb0017182>
- D. Thain. *Introduction to Compilers and Language Design*, 2ª ed., Cap. 9. <https://www3.nd.edu/~dthain/compilerbook/>

{:/}
