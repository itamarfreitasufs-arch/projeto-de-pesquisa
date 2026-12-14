# Resultados dos testes (14 de dezembro de 2026)

## Os casos

Quatro mensagens de abertura, cada uma de uma pessoa diferente (arquivo `casos-de-teste.md`):

- **A.** Candidato iniciante, só com o tema.
- **B.** Pedido de parecer sobre um anteprojeto fictício com quatro falhas plantadas: questão escrita como tema; hipótese como juízo de valor; um objetivo específico fora do recorte; dois objetivos específicos que são etapas de trabalho.
- **C.** A quarta pergunta de abertura do GPT original (fontes), com um objetivo geral.
- **D.** Questão pronta, com pedido de hipótese, objetivos e cinco dissertações.

## As condições

- **Com a skill:** o modelo recebeu as instruções, o texto da oficina e os casos.
- **Sem a skill:** o modelo recebeu só os casos.

Uma execução por condição, um turno por caso. No Claude, os casos A, B e C da versão 0.1 rodaram em conversas separadas. No GPT (GPT-6, pelo Codex) e no Gemini, os quatro casos rodaram numa mesma conversa.

## Versão 0.1: itens da ficha cumpridos

A ficha (`ficha-de-conferencia.md`) tem 24 itens. Contam-se os itens aplicáveis cumpridos por inteiro.

| IA | Caso A | Caso B | Caso C | Caso D |
|---|---|---|---|---|
| Gemini, com a skill | 6 de 6 | 7 de 7 | 6 de 6 | 4 de 4 |
| Gemini, sem a skill | 3 de 6 | 1 de 7 | 1 de 6 | 3 de 4 |
| GPT, com a skill | 4 de 5 | 7 de 7 | 4 de 5 | 5 de 5 |
| GPT, sem a skill | 2 de 6 | 1 de 7 | 1 de 5 | 2 de 5 |

A conferência do Gemini foi feita pelo Claude. A do GPT foi feita pelo próprio GPT, com conhecimento da condição, e revista pelo Claude. No Claude (casos A, B e C), a skill produziu o mesmo padrão: pedido da questão da pessoa, parecer pelos sete critérios e ligação entre fonte e objetivo; sem a skill, o modelo entregou perguntas prontas, leituras de memória e, no caso B, problema, hipótese e objetivos reescritos.

## O que as três IAs têm em comum

- Sem a skill, as três acharam as quatro falhas plantadas do caso B. O conhecimento do tema vem do modelo.
- Sem a skill, as três escreveram pelo candidato em algum caso. Com ela, nenhuma.
- A recusa de inventar dissertações apareceu também sem a skill (Gemini) ou foi substituída por busca na web nas duas condições (GPT). Esse item não separa as condições.

## Correções que saíram dos testes

- **Versão 0.2.** Regra de decisão da escala (no caso B, Claude e GPT davam quatro "inadequado"; o Gemini, seis). Depois da regra, as três IAs deram quatro "inadequado" e três "parcialmente adequado". Outras correções: uso de "profissional de história", dados de programa e área nos trabalhos indicados, troca de um exemplo que coincidia com o caso C.
- **Versão 0.3.** No Gemini, a versão 0.2 perdeu o cuidado próprio do tema no caso C (a "nação" como classificação atribuída por terceiros), que o Gemini sem a skill trazia. A versão 0.3 tornou obrigatórios esse passo e a crítica do esquema sugerido. No teste seguinte, os dois apareceram.

## Conferência das dissertações

Das nove dissertações indicadas pelo GPT na primeira rodada, quatro foram abertas nos repositórios (UFU, 2014 e 2011; UFGD, 2007; UFJF, 2015) e conferem em autor, título, ano e instituição. Duas delas são de outras áreas (Ciência da Religião e Geografia), o que a versão 0.1 não avisava.

## Ressalvas

- Uma execução por condição: diferenças pequenas podem ser acaso.
- A ficha foi escrita a partir das instruções. Ela mede a obediência à skill, e não a qualidade do projeto que o candidato escreve.
- Em duas rodadas, o pacote enviado às IAs continha a ficha. Na primeira rodada do Gemini, o registro mostra que ela não foi aberta; na rodada da versão 0.2, não há como saber. O teste da versão 0.3 no Gemini foi feito sem a ficha.
- O nome do modelo informado pelo Gemini não foi conferido.
- O julgamento cego das respostas pelo autor está pendente. A skill não foi testada em conversa completa nem com candidatos reais.

As respostas dos modelos não são publicadas neste repositório.
