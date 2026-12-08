# Projeto Compilador: função com retorno

Compilador da linguagem **SIMPLES** que gera código para a **MVS** (Máquina Virtual Simples), com suporte a **funções com retorno de valor**.

Trabalho da disciplina **Teoria de Linguagens e Compiladores**, UNIFAL (Universidade Federal de Alfenas), Bacharelado em Ciência da Computação.

- **Professor:** Luiz Eduardo da Silva (autor do código-base e da MVS)
- **Aluno:** Petrônio Dias de Carvalho Júnior
- **Parte implementada:** funções (`fn ... fimfn`), parâmetros, variáveis locais, chamada de função em expressões e o comando `retorne`.

---

## Sumário

1. [Visão geral](#visão-geral)
2. [Estrutura do repositório](#estrutura-do-repositório)
3. [Como compilar e executar](#como-compilar-e-executar)
4. [A linguagem SIMPLES](#a-linguagem-simples)
5. [Funções e retorno: o que foi implementado](#funções-e-retorno-o-que-foi-implementado)
6. [Como a chamada funciona na MVS](#como-a-chamada-funciona-na-mvs)
7. [Mensagens de erro](#mensagens-de-erro)
8. [Exemplo completo](#exemplo-completo)
9. [Testes](#testes)
10. [Limitações conhecidas](#limitações-conhecidas)

---

## Visão geral

```
programa.simples → léxico → tokens → sintático + ações → programa.mvs → mvs.c → resultado
                   (flex)            (bison)              (código)      (simulador)
```

| Etapa | Arquivo | O que faz |
|---|---|---|
| Léxico | `lexico.l` | Divide o texto em tokens (palavras reservadas, nomes, números, operadores) |
| Sintático + ações | `sintatico.y` | Confere a gramática e, a cada regra, executa **ações semânticas**: valida tipos e escopo e escreve o código MVS |
| Apoio | `utils.c` | Pilha semântica, tabela de símbolos e funções auxiliares |
| Execução | `mvs.c` | Simulador da MVS: lê o `.mvs` e o executa |

O compilador **não monta árvore sintática**: ele é dirigido pela sintaxe e escreve o código MVS direto nas ações, em uma única passada.

---

## Estrutura do repositório

| Arquivo / pasta | Descrição | Origem |
|---|---|---|
| `lexico.l` | Especificação do analisador léxico (flex) | editado à mão |
| `sintatico.y` | Gramática e ações semânticas (bison) | editado à mão |
| `utils.c` | Pilha semântica e tabela de símbolos | editado à mão |
| `mvs.c` | Simulador da MVS | código do professor, **sem alterações de lógica** |
| `makefile` | Gera o compilador `simples` | editado à mão |
| `lexico.c`, `sintatico.c`, `sintatico.h`, `sintatico.output` | Gerados pelo flex e pelo bison | **gerados, não editar** |
| `simples`, `mvs` | Executáveis (Linux x86-64) | gerados |
| `exemplos_roteiro/` | Exemplos do roteiro do trabalho (`exemplo1` a `exemplo4`) e testes `t1` a `t12` | |
| `testes/` | Programas sem função (do código-base) e `ret.simples` | |

> O `sintatico.y` inclui `lexico.c` e `utils.c` com `#include`, então o `gcc` compila **um único arquivo** (`sintatico.c`).

---

## Como compilar e executar

**Requisitos:** `flex`, `bison` e `gcc`.

### 1. Gerar o compilador

```bash
make            # gera lexico.c, sintatico.c, sintatico.h e o executável "simples"
make limpa      # apaga os arquivos gerados
```

Ou manualmente:

```bash
flex -o lexico.c lexico.l
bison -o sintatico.c sintatico.y -v -d
gcc sintatico.c -o simples
```

### 2. Gerar o simulador da MVS (se necessário)

```bash
gcc mvs.c -o mvs
```

### 3. Compilar e executar um programa SIMPLES

```bash
./simples exemplos_roteiro/exemplo1       # lê exemplo1.simples e gera exemplo1.mvs
./mvs exemplos_roteiro/exemplo1           # executa e mostra a saída
```

O nome pode ser dado com ou sem a extensão `.simples`. A `mvs` aceita as opções `+m` (mostra o código carregado) e `+d` (modo depuração).

> Se a compilação der erro, o compilador mostra a linha e a mensagem e **encerra**. O arquivo `.mvs` fica **incompleto**: não o execute.

O projeto também foi usado no Windows (o léxico aceita `\r`, fim de linha CRLF). Os executáveis versionados são para Linux; em outro sistema, recompile.

---

## A linguagem SIMPLES

### Estrutura de um programa

```
programa nome
    <variáveis globais>
    <funções>
inicio
    <comandos>
fimprograma
```

### Tipos, nomes e literais

| Elemento | Forma |
|---|---|
| Tipos | `inteiro`, `logico` |
| Declaração | `inteiro x y` / `logico b` (vários nomes por tipo, separados por espaço) |
| Identificador | letra seguida de letras ou dígitos (não aceita `_`) |
| Números | inteiros sem sinal (para negativo, use `0 - a`) |
| Lógicos | `V` (verdadeiro) e `F` (falso) |

### Comandos

| Comando | Forma |
|---|---|
| Leitura | `leia x` |
| Escrita | `escreva expressao` |
| Atribuição | `x <- expressao` |
| Seleção | `se condicao entao ... senao ... fimse` (o `senao` é obrigatório) |
| Repetição | `enquanto condicao faca ... fimenquanto` |
| Retorno | `retorne expressao` (só dentro de função) |

### Operadores (da menor para a maior precedência)

| Operadores | Tipo dos operandos → resultado |
|---|---|
| `E`, `OU` (também `ou`) | lógico → lógico |
| `=` | inteiro → lógico |
| `>`, `<` | inteiro → lógico |
| `+`, `-` | inteiro → inteiro |
| `*`, `div` (divisão inteira) | inteiro → inteiro |
| `NAO` | lógico → lógico |

Parênteses agrupam. **A divisão é `div`**, não `/`.

### Funções

```
fn <tipo> nome(<tipo> p1 <tipo> p2 ...)
    <variáveis locais>
inicio
    <comandos>
fimfn
```

Chamada, dentro de qualquer expressão:

```
nome(arg1 arg2 ...)
```

Regras da linguagem:

- Os parâmetros e os argumentos são separados **por espaço**, **sem vírgula**.
- O `(` da chamada precisa estar **colado** no nome: `maior(1 2)` é chamada; `maior (1 2)` **não é**. Isso desfaz a ambiguidade com `(expressao)` como argumento, por exemplo `maior(x (10))` tem dois argumentos.
- Toda função devolve um valor (`inteiro` ou `logico`) e precisa ter ao menos um `retorne`, do mesmo tipo da função.
- Passagem de parâmetros **por valor**.
- Parâmetros e variáveis locais só existem dentro da função, e podem ter o mesmo nome de uma global (o local "esconde" o global).
- Aceita **recursão**, chamadas aninhadas (`f(f(x))`) e chamadas como argumentos (`f(1 g(2))`).
- As funções ficam entre as variáveis globais e o `inicio` do programa, e uma função só pode chamar a si mesma e as **declaradas antes dela**.
- No máximo 10 parâmetros por função (`MAXPAR`).

---

## Funções e retorno: o que foi implementado

Alterações em relação ao código-base do professor:

### `lexico.l`

| Alteração | Motivo |
|---|---|
| Palavras reservadas `fn`, `fimfn`, `retorne` | novos comandos da linguagem |
| Identificador seguido de `(` devolve `T_FUNC` em vez de `T_IDENTIF` | a gramática, vendo um token por vez, não distingue chamada de variável; o léxico espia o caractere seguinte (`input()` / `unput()`) |
| `espaco` aceita `\r` | arquivos com fim de linha do Windows |
| `ou` minúsculo aceito como `OU` | teste `t7` |

### `utils.c` (tabela de símbolos e pilha)

| Alteração | Para que serve |
|---|---|
| Campo `cat` em `tiptab` | categoria do símbolo: `'V'` global, `'L'` local, `'P'` parâmetro, `'F'` função |
| Campos `rotulo`, `npar`, `tpar[]` | rótulo MVS da função, número de parâmetros e tipo de cada um |
| `MAXPAR` | limite de parâmetros |
| `base_escopo` | onde começa o escopo atual na tabela; a checagem de nome duplicado só olha daí em diante (0 fora de função) |
| `inseresimbolo` | busca de duplicados limitada por `base_escopo` |
| `consulta(tipo)` | lê o topo da pilha semântica **sem remover** |
| `carrega(pos)` / `armazena(pos)` | geram `CRVL`/`ARZL` para local e parâmetro, e `CRVG`/`ARZG` para global; recusam função |

### `sintatico.y`

**Variáveis de controle** (todas globais, pois as ações precisam "lembrar" de uma regra para outra):

| Variável | Função |
|---|---|
| `rotulo_main` | rótulo do programa principal (`L0`), usado no `DSVS` inicial e no `NADA` depois das funções |
| `tem_funcoes` | garante que o `DSVS L0` seja escrito uma só vez, antes da primeira função |
| `dentro_funcao` | indica se estamos no corpo de uma função (decide local/global e valida o `retorne`) |
| `nparam` | conta os parâmetros da função em leitura |
| `pos_funcao` | posição da função na tabela de símbolos |
| `tipo_retorno_funcao` | tipo declarado da função, comparado com o do `retorne` |
| `tem_retorno` | indica se a função tem ao menos um `retorne` |
| `end_retorno` | endereço do espaço do resultado, `-(nparam + 3)` |
| `contalocal` | conta as variáveis locais (endereços e tamanho do `AMEM`/`DMEM`) |

**Função auxiliar:** `declara_variavel()` registra uma variável na tabela, como local (`'L'`, endereço de `contalocal`) ou global (`'V'`, endereço de `contavar`), conforme `dentro_funcao`.

**Regras novas:** `rotinas`, `lista_funcoes`, `funcao`, `lista_parametros`, `parametros`, `parametro`, `retorne`, a chamada (alternativa `T_FUNC` em `termo`), `lista_argumentos`, `argumentos`, `argumento`.
**Regras alteradas:** `programa` (ganhou `rotinas`), `comando` (ganhou `retorne`), `lista_variaveis`, `leitura`, `atribuicao` e `termo` (passaram a usar `declara_variavel`, `armazena` e `carrega`).

### A regra `funcao` em quatro momentos

```
funcao : T_FN tipo T_FUNC            { ① }
         T_ABRE lista_parametros T_FECHA   { ② }
         variaveis                   { ③ }
         T_INICIO lista_comandos T_FIMFN   { ④ }
```

| Bloco | Quando | O que faz |
|---|---|---|
| ① | ao ler `fn tipo nome` | escreve `DSVS L0` (só na 1ª função); insere a função na tabela com rótulo novo **antes** do corpo (permite recursão); abre o escopo (`base_escopo`); liga `dentro_funcao` |
| ② | ao fechar o `)` | agora o total de parâmetros é conhecido: corrige o endereço de cada um (`i - nparam - 2`), grava `npar`, calcula `end_retorno` e escreve `Lk ENSP` |
| ③ | depois das variáveis locais | escreve `AMEM contalocal` (se houver locais) |
| ④ | ao ler `fimfn` | erro se não houve `retorne`; apaga parâmetros e locais da tabela (`topotab = pos_funcao`); fecha o escopo |

### O comando `retorne`

Depois de reconhecida a expressão, a ação:

1. confere que está dentro de uma função;
2. confere que o tipo da expressão é o tipo da função;
3. escreve `ARZL end_retorno` (grava o valor no espaço do resultado);
4. escreve `DMEM contalocal` (libera as locais, se houver);
5. escreve `RTSP npar` (volta ao chamador e remove os argumentos).

O `DMEM` precisa vir **antes** do `RTSP`, que espera encontrar no topo o `d` antigo e o endereço de retorno.

### A chamada

1. Ao ler o nome (`T_FUNC`): confere que é função, empilha `(posição, 'f')` e `(0, 'n')` na pilha semântica e escreve `AMEM 1` (espaço do resultado).
2. A cada argumento: confere se ainda cabe e se o tipo bate com `tpar[n]`; incrementa o contador `'n'`.
3. Ao fechar o `)`: confere o total, escreve `SVCP` e `DSVS` para a função, e empilha o tipo da função como o de um termo comum.

A pilha semântica (e não uma variável global) é o que permite chamadas aninhadas, pois cada chamada tem o seu contador.

---

## Como a chamada funciona na MVS

### Esqueleto do código gerado

```
INPP
AMEM n_globais          ← só se houver globais
DSVS L0                 ← só se houver funções
Lk   ENSP               ← início de cada função
     AMEM n_locais      ← só se houver locais
     ...corpo...
     (valor) ARZL -(npar+3) / DMEM n_locais / RTSP npar     ← cada retorne
L0   NADA               ← início do programa principal
     ...comandos...
DMEM n_globais          ← só se houver globais
FIMP
```

Uma chamada `f(a1 a2)` vira:

```
AMEM 1         ← espaço do resultado
(a1)  (a2)     ← argumentos
SVCP           ← empilha o endereço de retorno
DSVS Lf        ← desvia para a função
               ← na volta, o resultado está no topo da pilha
```

### Pilha durante a função (2 parâmetros e locais)

```
M[0]  resultado               ← d - 5   (end_retorno)
M[1]  a  (argumento)          ← d - 4
M[2]  b  (argumento)          ← d - 3
M[3]  endereço de retorno
M[4]  d antigo
M[5]  ← d aponta aqui         ← d + 0   1ª variável local
M[6]                          ← d + 1   2ª variável local
```

| Símbolo | Endereço | Instruções |
|---|---|---|
| global | 0, 1, 2… (absoluto) | `CRVG` / `ARZG` |
| local | 0, 1, 2… (relativo a `d`, acima) | `CRVL` / `ARZL` |
| parâmetro `i` (de `npar`) | `i - npar - 2` (o último é sempre `-3`) | `CRVL` / `ARZL` |
| resultado | `-(npar + 3)` | `ARZL` |

### Instruções da MVS usadas

| Instrução | Efeito |
|---|---|
| `INPP` | inicia o programa (pilha vazia) |
| `AMEM n` / `DMEM n` | aloca / libera `n` posições |
| `CRCT n` | empilha a constante `n` |
| `CRVG e` / `ARZG e` | empilha / grava a variável global `e` |
| `CRVL e` / `ARZL e` | empilha / grava em `M[d + e]` |
| `SOMA` `SUBT` `MULT` `DIVI` | aritmética sobre os dois do topo |
| `CMMA` `CMME` `CMIG` | `>`, `<`, `=` |
| `CONJ` `DISJ` `NEGA` | `E`, `OU`, `NAO` |
| `DSVS L` / `DSVF L` | desvia sempre / desvia se o topo for falso |
| `NADA` | só marca um rótulo |
| `SVCP` | empilha o endereço de retorno (`i + 2`) |
| `ENSP` | empilha o `d` antigo e faz `d` apontar logo acima |
| `RTSP n` | restaura `d`, volta ao chamador e remove `n + 2` posições |
| `LEIA` / `ESCR` | lê para a pilha / imprime o topo |
| `FIMP` | fim do programa |

---

## Mensagens de erro

Qualquer erro encerra o compilador (código de saída 10) e mostra a linha.

| Mensagem | Causa |
|---|---|
| Comando RETORNE fora de função | `retorne` no programa principal |
| Função sem comando RETORNE | função sem nenhum `retorne` |
| Incompatibilidade de tipos no retorno da função | tipo do `retorne` diferente do tipo da função |
| Número de argumentos diferente do número de parâmetros | poucos argumentos na chamada |
| Número de argumentos maior que o de parâmetros | argumentos demais na chamada |
| Incompatibilidade de tipo no argumento da chamada | argumento com tipo diferente do parâmetro |
| Função usada como variável | nome de função sem `(` colado, em uma expressão |
| Função não pode receber atribuição ou leitura | `f <- 1` ou `leia f` |
| Identificador não é uma função | chamada de um nome que não é função |
| Identificador duplicado | nome repetido no mesmo escopo |
| Identificador não encontrado | nome não declarado |
| Número máximo de parâmetros excedido | mais de 10 parâmetros |
| Erro de sintaxe (símbolo encontrado / esperado) | estrutura fora da gramática |

---

## Exemplo completo

`exemplos_roteiro/exemplo1.simples`:

```
programa teste1
fn inteiro maior(inteiro a inteiro b)
inicio
    se a > b
        entao retorne a
        senao retorne b
    fimse
fimfn
inicio
    escreva maior(10 20)
fimprograma
```

Código MVS gerado:

```
	INPP
	DSVS	L0          ← pula as funções
L1	ENSP                ← maior (a = -4, b = -3, resultado = -5)
	CRVL	-4
	CRVL	-3
	CMMA
	DSVF	L2
	CRVL	-4
	ARZL	-5
	RTSP	2
	DSVS	L3
L2	NADA
	CRVL	-3
	ARZL	-5
	RTSP	2
L3	NADA
L0	NADA                ← início do programa principal
	AMEM	1           ← espaço do resultado
	CRCT	10
	CRCT	20
	SVCP
	DSVS	L1
	ESCR
	FIMP
```

Saída: `Saida = 20`.

---

## Testes

Para rodar um teste: `./simples <caminho/nome>` e depois `./mvs <caminho/nome>`.

### `exemplos_roteiro/`

| Teste | O que cobre | Resultado esperado |
|---|---|---|
| `exemplo1` / `t1` | função com dois parâmetros e dois `retorne` | `20` |
| `exemplo2` / `t2` | variável local lógica e globais | maior entre os dois valores lidos |
| `exemplo3` / `t3` | chamada aninhada `quadrado(quadrado(x))` | `x = 5` → `625` |
| `exemplo4` / `t4` | recursão (fatorial) | `x = 5` → `120` |
| `t5` | laço dentro de função, local, chamadas como argumentos | `96`, `13`, `16`, `24` |
| `t6` | função sem parâmetros | `10` |
| `t7` | parâmetro lógico, duas locais, `ou`, função lógica | `32` e `1` |
| `t8` | função lógica na condição do `enquanto` | `10 9 8 7 6` |
| `t9` | **erro:** argumentos a menos | Número de argumentos diferente do número de parâmetros |
| `t10` | **erro:** argumentos a mais | Número de argumentos maior que o de parâmetros |
| `t11` | **erro:** tipo do argumento | Incompatibilidade de tipo no argumento da chamada |
| `t12` | **erro:** `retorne` no programa principal | Comando RETORNE fora de função |

### `testes/`

Programas **sem função** (do código-base), usados para conferir que o compilador continua gerando o código de antes: `maior`, `mdc`, `repete`, `soma`, `teste`. O `ret.simples` testa o `retorne` fora de função.

---

## Limitações conhecidas

- O `(` da chamada precisa estar **colado** no nome da função.
- O compilador mostra **só o primeiro erro** e encerra, deixando o `.mvs` incompleto.
- `tem_retorno` garante que existe **algum** `retorne`, não que **todos os caminhos** da função retornem (um `se ... entao retorne ... senao ... fimse` sem `retorne` no `senao` é aceito).
- Não há números negativos literais (use `0 - a`) nem comentários.
- Limites fixos: 10 parâmetros por função, 100 posições na pilha semântica e na tabela de símbolos e 50 rótulos na tabela da MVS.
- Não há funções sem retorno (tipo `vazio`) nem passagem por referência.
