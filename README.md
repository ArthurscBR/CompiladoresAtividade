# ArthLang

**ArthLang** é uma linguagem de programação interpretada desenvolvida como projeto acadêmico da disciplina de Compiladores. Sua implementação utiliza **Flex** para análise léxica e **Bison** para análise sintática, com execução das instruções por meio de uma Árvore Sintática Abstrata (AST).

## Características

A ArthLang possui os seguintes recursos:

- Declaração de variáveis inteiras, reais e strings.
- Operações aritméticas.
- Entrada de dados pelo teclado.
- Exibição de textos, variáveis e resultados de expressões.
- Operadores relacionais.
- Estruturas condicionais.
- Estruturas de repetição.
- Declaração e manipulação de arrays.
- Comentários de linha.

## Extensão dos arquivos

Os programas escritos em ArthLang utilizam a extensão:

```text
.arl
```

Exemplo:

```text
programa.arl
```

## Sintaxe da linguagem

### 1. Declaração de variáveis

A ArthLang permite declarar variáveis dos tipos inteiro, real e string.

```text
int idade
float altura
string nome
```

Também é possível utilizar a declaração genérica:

```text
var quantidade
```

### 2. Atribuição de valores

```text
idade = 20
altura = 1.75
nome = "Arthur"
```

### 3. Operações aritméticas

Operadores disponíveis:

| Operador | Operação |
|---|---|
| `+` | Adição |
| `-` | Subtração |
| `*` | Multiplicação |
| `/` | Divisão |

Exemplo:

```text
int a
int b

a = 20
b = 4

escreva(a + b)
escreva(a - b)
escreva(a * b)
escreva(a / b)
```

### 4. Entrada de dados

A instrução `leia()` permite receber dados do usuário.

```text
int idade
string nome

leia(idade)
leia(nome)
```

### 5. Saída de dados

A instrução `escreva()` permite exibir textos, variáveis e expressões.

```text
escreva("Ola, mundo!")
escreva(idade)
escreva(10 + 20)
```

### 6. Operadores relacionais

| Operador | Significado |
|---|---|
| `>` | Maior que |
| `<` | Menor que |
| `>=` | Maior ou igual |
| `<=` | Menor ou igual |
| `==` | Igual |
| `!=` | Diferente |

### 7. Estruturas condicionais

A ArthLang utiliza `SE` e `SENAO`.

```text
int idade

idade = 20

SE (idade >= 18) {
    escreva("Maior de idade")
} SENAO {
    escreva("Menor de idade")
}
```

### 8. Estruturas de repetição

A instrução `repete` executa um bloco enquanto a condição for verdadeira.

```text
int contador

contador = 0

repete (contador < 5) {
    escreva(contador)
    contador = contador + 1
}
```

### 9. Arrays

A linguagem permite declarar arrays de inteiros e reais, atribuir valores e acessar seus elementos por índice.

```text
int numeros[5]

numeros[0] = 10
numeros[1] = 20
numeros[2] = 30

escreva(numeros[0])
escreva(numeros[1])
```

O tamanho máximo permitido é de 100 posições. Os elementos são inicializados com zero.

### 10. Comentários

Comentários de linha são iniciados por `//`.

```text
// Este é um comentário
int idade
idade = 20
```

## Tecnologias utilizadas

- **Linguagem C:** implementação do interpretador e da árvore sintática.
- **Flex:** geração do analisador léxico.
- **Bison:** geração do analisador sintático.
- **GCC:** compilação do código-fonte.

## Instalação das dependências

No Arch Linux:

```bash
sudo pacman -S flex bison gcc
```

## Compilação

Na pasta do projeto, execute:

```bash
flex -i lexico.l
bison sintatico.y
gcc sintatico.tab.c -o analisador -lfl -lm
```

## Execução

Execute o interpretador:

```bash
./analisador
```

O programa irá carregar e executar o arquivo `teste.arl`, conforme definido no `main()` do projeto.

## Estrutura do projeto

```text
ArthLang/
├── lexico.l
├── sintatico.y
├── teste.arl
├── analisador
└── README.md
```

O executável `analisador` é gerado durante a compilação e não precisa ser versionado no Git.

## Objetivo acadêmico

O projeto tem como objetivo aplicar conceitos fundamentais de construção de compiladores, incluindo análise léxica, análise sintática, construção de árvores sintáticas e interpretação de instruções.

---

**ArthLang — Projeto acadêmico de Compiladores.**