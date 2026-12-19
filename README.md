# Elaborar e avaliar o projeto de pesquisa

Skill para modelos de linguagem que conduz a elaboração do projeto de pesquisa para a seleção de mestrado e doutorado, da questão ao edital, e emite parecer sobre projetos prontos por sete critérios. Feita para a História e áreas próximas.

**Autoria:** Itamar Freitas (Universidade Federal de Sergipe, ORCID [0000-0002-0605-7214](https://orcid.org/0000-0002-0605-7214)). Versão 0.3, de 14/12/2026. Protótipo em teste.
**Licença:** [CC BY 4.0](LICENSE). Pode usar, copiar e adaptar, inclusive para outros fins, desde que cite o autor, indique a licença e diga o que foi alterado.
**Página da skill:** https://iaeduca.online/projeto/ (parte do [IAEduca](https://iaeduca.online/), tarefa "Projetar").

## O que a skill faz

A skill reconstrói o GPT "Projetos de Pesquisa", do mesmo autor, que deixou de estar disponível. O método é o da oficina "Produzindo projetos de pesquisa histórica com Inteligência Artificial" (Irecê, BA, maio de 2023).

O projeto é tratado como uma cadeia lógica em que cada elo deriva do anterior:

questão → hipótese → objetivo geral → objetivos específicos → informação necessária → fontes → métodos → conceito central → revisão da literatura → cronograma → redação conforme o edital.

Ela trabalha em três modos:

1. **Explicar.** Responde o que é um projeto e o que é cada elemento, com exemplo.
2. **Construir.** Conduz a pessoa pelos três momentos da oficina: da questão aos objetivos específicos; das fontes ao quadro teórico; da revisão da literatura à redação final.
3. **Avaliar.** Emite parecer por sete critérios (questão, hipótese, objetivo geral, objetivos específicos, fontes, métodos, teoria), com o trecho do projeto citado em cada juízo, na escala adequado, parcialmente adequado, inadequado.

Quatro regras sustentam a conduta:

1. **A pergunta é de quem assina.** A IA pede a questão da pessoa antes de sugerir qualquer uma, e marca o que propõe como "sugestão de IA".
2. **Fonte ligada a objetivo.** Toda fonte anunciada se liga à informação que um objetivo específico exige.
3. **Nada de títulos de memória.** A IA não indica teses, dissertações, artigos ou livros de memória como se existissem. Se tem busca na web, busca e informa onde achou, com programa e área. Se não tem, ajuda a definir descritores para o Catálogo de Teses e Dissertações da CAPES.
4. **Dois passos obrigatórios.** Em toda resposta sobre fontes, métodos, conceito ou hipótese, a IA acrescenta um cuidado próprio do tema, marcado "[a conferir]" quando vem de memória, e critica o esquema que ela mesma sugeriu.

## Arquivos

- [`projeto-de-pesquisa/SKILL.md`](projeto-de-pesquisa/SKILL.md): as instruções.
- [`projeto-de-pesquisa/references/`](projeto-de-pesquisa/references/): `metodo.md` (elementos do projeto), `modelos.md` (quadros e modelos de parágrafo), `avaliacao.md` (critérios e regra de decisão) e `oficina-2023.txt` (o texto integral da oficina).
- [`skill-arquivo-unico.md`](skill-arquivo-unico.md): tudo num arquivo só, para colar em qualquer IA.
- [`testes/`](testes/): os casos, a ficha de conferência e os resultados; o protocolo de validação com usuários (`protocolo-de-validacao.md`) e o diário da skill (`diario.md`).
- [`docs/nota-de-metodo.md`](docs/nota-de-metodo.md): de onde vem a skill e o que não foi recuperado.

## Como usar

**No Claude (claude.ai ou Claude Code).** Baixe a pasta `projeto-de-pesquisa` e adicione-a como skill (em claude.ai: Configurações > Capacidades > Skills; no Claude Code: copie a pasta para `~/.claude/skills/`). Depois peça, por exemplo: "Quero montar o meu projeto de pesquisa para a seleção de mestrado em História. Meu tema é…" ou "Avalie este projeto pelos sete critérios."

**Em outros modelos (GPT, Gemini e outros).** Cole o conteúdo de `skill-arquivo-unico.md` no início da conversa, ou nas instruções de um projeto, GPT ou Gem. Se quiser os exemplos completos, anexe também `oficina-2023.txt`.

Tenha o edital do programa à mão. Quem define os itens, a ordem e o número de páginas do projeto é o programa, e é ele quem decide sobre o uso de IA na seleção.

**Confira o que a IA indicar.** Leituras, acervos e marcos legais marcados "[a conferir]" vêm da memória do modelo.

## Resultados dos testes

Quatro casos (candidato iniciante com tema; parecer sobre anteprojeto fictício com quatro falhas plantadas; seleção de fontes; questão pronta com pedido de cinco dissertações), no Claude, no GPT e no Gemini, com e sem a skill, em 14/12/2026.

- A skill foi seguida nas três IAs, com comportamento parecido.
- O ganho é de conduta. Sem a skill, as três IAs escreveram pelo candidato em algum caso (pergunta pronta, hipótese e objetivos refeitos, questão trocada). Com ela, pediram a questão da pessoa e marcaram as sugestões. O conhecimento do tema vem do modelo.
- Com a regra de decisão da versão 0.2, as três IAs deram o mesmo parecer ao anteprojeto fictício: quatro elementos inadequados e três parcialmente adequados.
- O ganho foi maior no Gemini, que sem a skill cumpriu menos da metade dos itens conferidos.

**Ressalvas.** Uma execução por condição. A ficha de conferência foi escrita a partir das instruções e mede a obediência à skill, e não a qualidade do projeto que o candidato escreve. O julgamento cego das respostas pelo autor está pendente. Detalhes em [`testes/RESULTADOS.md`](testes/RESULTADOS.md).

### Validação com usuários

Em dezembro de 2026, um primeiro validador (V1, mestrando em Desenvolvimento e Meio Ambiente, formação em Biologia) usou a skill no próprio projeto, pelo [protocolo de validação](testes/protocolo-de-validacao.md). O caderno ainda está em preenchimento provisório (faltam horários, uso do plano e as conversas).

- O parecer deu seis "parcialmente adequado" e um "inadequado" (teoria). V1 concordou por inteiro em cinco critérios e em parte em dois, ambos por diferença de área. Deu nota 8 ao parecer e 7 à conversa de construção, e recomendaria a skill com ressalvas.
- V1 preferiu o parecer com a skill ao parecer sem ela, que foi mais genérico e reescreveu os objetivos sem pedido.
- Fora da História, os termos da skill atrapalharam um pouco: métodos paleográfico e diplomático, "leitura das fontes" para entrevista, base pública e imagem de satélite, revisão só pelo Catálogo da CAPES. O parecer também não olha a parte propositiva que programas interdisciplinares pedem.

Achados, classificação e propostas para a versão 0.4 no [diário](testes/diario.md).

## Limites

- As instruções internas do GPT original não foram recuperadas. Os sete critérios do parecer vêm de uma resposta do GPT de abril de 2025 e podem divergir do documento "Avaliando projetos de pesquisa acadêmica", que não foi localizado.
- A skill não escreve o projeto no lugar da pessoa nem garante aprovação. O parecer aponta coerência interna e adequação ao edital.
- Os exemplos vêm da pesquisa histórica. Em outras áreas, os nomes dos métodos e os tipos de fonte precisam de adaptação: na primeira validação, nas Ciências Ambientais, "fontes" precisou ser lido como dados e "leitura" como coleta e análise.

## Como citar

FREITAS, Itamar. *Elaborar e avaliar o projeto de pesquisa*: skill para conduzir a elaboração e a avaliação de projetos de pesquisa na seleção de mestrado e doutorado. Versão 0.3. Universidade Federal de Sergipe, 14 dez. 2026. Licença CC BY 4.0. Disponível em: https://github.com/itamarfreitasufs-arch/projeto-de-pesquisa.

O arquivo [`CITATION.cff`](CITATION.cff) traz os mesmos dados.

## Aviso

A skill organiza a conversa sobre o projeto. A pergunta de pesquisa, as escolhas e o texto final são de quem assina, e a decisão sobre o projeto é da banca.
