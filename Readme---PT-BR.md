# TextLexer
API Analisadora Léxica para Java **(Alpha)**

-- Analisador Sintático em desenvolvimento --

## O que é um Analisador Léxico

O analisador léxico é responsável por verificar regras (rules) e criar símbolos (tokens) que sejam facilmente manipulados.

## Qual o intuito desta API?

A maioria das aplicações que você irá achar relacionado a análise léxica são aplicações de geração de analisador léxico (Lexer) e analisador sintático (Parser), e geralmente requer que você aprenda a linguagem gramática antes, e algumas vezes podem ser difíceis de manipular em certos casos.

O intuito principal da API é facilitar o processo de análise léxica sem ter grandes limitações (o que ocorre com geradores de código), e tentar remover o máximo de manipulação de texto, porém, sem tirar a possibilidade de fazer a mesma.

## Limitações atuais

**Incompleto**

- Análise fraca de estrutura, porém, enquanto não desenvolvemos um eficiente você pode criar o seu próprio usando a interface `StructureAnalyzer` e registrando no `TextLexer`.

- ~~Você só pode definir regras para caracteres e não sequencias de texto, para definir para sequencias de texto requer um trabalho um pouco maior, mas nada muito complicado.~~ Adicionado em [`#faded9`](https://github.com/JonathanxD/TextLexer/commit/faded92bbcc05c3c85b500af07a09da50148e1a0)

## Elementos Principais e suas funções

`ITokenType` - Este elemento é responsável por avaliar as regras e criar o `IToken` correspondente a regra, por mais que ele geralmente seja usado para gerar somente 1 tipo de `IToken`, nada o limita que gere diferentes tipos do mesmo.

`IToken` - Referencia para o simbolo (IToken), eles guardam o texto qual eles são responsáveis, e também permite conversão de valores.

`UnifiedTokenType` - Unificação do `IToken` e `ITokenType` que permite que a mesma classe sirva para definir as regras e a geração do Token, e também seja o próprio Token.

`StructureRule` - ~~**Incompleta** Classe na qual determina as regras para a verificação da estrutura dos Tokens, ela deve ser informada em um dos métodos do `IToken`, esta verificação ocorre após o processamento de todos os Tokens, o que faz com que ela somente gere erros caso haja problemas e não irá impedir que você possa obter todos os Tokens processados, contanto que trate os erros.~~ Substituido pelo **Analisador Semantico**

`SequenceTokenType` - Analisa sequencias de texto, para isto o processador de tokens cria um novo `Iterator` que permite com que a análise de futuro caracteres seja possível sem modificar o `Iterator` atual. Veja a classe para entender melhor seu funcionamento. Adicionado em [`#faded9`](https://github.com/JonathanxD/TextLexer/commit/faded92bbcc05c3c85b500af07a09da50148e1a0)

`Constructor`- Faz parte das **[Extensoes padroes](https://github.com/JonathanxD/TextLexer/wiki/Extensoes-padroes)** do sistema, foi incluído em [`#252f6a`](https://github.com/JonathanxD/TextLexer/commit/252f6a01a46db0fa4cda4bfa8c780ab55c97b45b), esta classe permite reconstruir os dados a partir dos tokens já gerados, dependendo do construtor todos os dados serão incluídos, até os `IToken` "invisíveis".

**A terminar**