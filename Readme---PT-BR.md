# TextLexer
API Analisadora Léxica para Java **(Alpha)**

## O que é um Analisador Léxico

O analisador léxico é responsável por verificar regras (rules) e criar símbolos (tokens) que sejam facilmente manipulados.

## Qual o intuito desta API?

A maioria das aplicações que você irá achar relacionado a análise léxica são aplicações de geração de analisador léxico (Lexer) e analisador sintático (Parser), e geralmente requer que você aprenda a linguagem gramática antes, e algumas vezes podem ser difíceis de manipular em certos casos.

O intuito principal da API é facilitar o processo de análise léxica sem ter grandes limitações (o que ocorre com geradores de código), e tentar remover o máximo de manipulação de texto, porém, sem tirar a possibilidade de fazer a mesma.

## Limitações atuais

**Incompleto**

- Você só pode definir regras para caracteres e não sequencias de texto, para definir para sequencias de texto requer um trabalho um pouco maior, mas nada muito complicado.

## Elementos Principais e suas funções

`ITokenType` - Este elemento é responsável por avaliar as regras e criar o `IToken` correspondente a regra, por mais que ele geralmente seja usado para gerar somente 1 tipo de `IToken`, nada o limita que gere diferentes tipos do mesmo.

`IToken` - Referencia para o simbolo (IToken), eles guardam o texto qual eles são responsáveis, e também permite conversão de valores.

`UnifiedTokenType` - Unificação do `IToken` e `ITokenType` que permite que a mesma classe sirva para definir as regras e a geração do Token, e também seja o próprio Token.

`StructureRule` - **Incompleta** Classe na qual determina as regras para a verificação da estrutura dos Tokens, ela deve ser informada em um dos métodos do `IToken`, esta verificação ocorre após o processamento de todos os Tokens, o que faz com que ela somente gere erros caso haja problemas e não irá impedir que você possa obter todos os Tokens processados, contanto que trate os erros.

**A terminar**