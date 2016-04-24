# Extensões padrões

As extensões padrões ficam no pacote `textlexer.ext`, elas são extensões do sistema do TextLexer, mas não tem ligação direta com a análise léxica.

Estas extensões não são necessárias para o TextLexer funcionar (e seu pacote pode ser apagado sem problema algum), porém, elas são altamente recomendadas.

- Constructor: Reconstroi os dados a partir dos tokens.

- Parser: Analisador Sintatico & Semantico (o semantico sera migrado futuramente)

- Visitor: Visita os tokens por meio de anotações (top-level), futuramente a visita aos tokens poderá ser feita por meio de uma API low-level (mais facil de fazer manutenção). Tambem estarei analisando a possibilidade de gerar classes abstratas de visita para os Tokens.

- Refactory (Refatoração): Nem tudo é perfeito, e o `Refactory` tem o intuito de ajudar na organização dos tokens que as vezes podem ser analisados de forma inesperada. Mas também pode lhe ajudar na manipulação dos tokens após a analise léxica. (Refactory está em desenvolvimento).

**Incompleto**