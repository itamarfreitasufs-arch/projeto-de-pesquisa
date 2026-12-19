# Diário da skill

Registro datado do que foi feito com a skill, do que os testes mostraram e do que se decidiu. A entrada mais recente fica no fim.

## 14/12/2026. Testes de obediência em três IAs (versões 0.1 a 0.3)

Quatro casos fictícios, um turno cada, no Claude, no GPT e no Gemini, com e sem a skill. Resultado e correções em `RESULTADOS.md`. Em resumo: a skill muda a conduta (sem ela, as três IAs escreveram pelo candidato em algum caso), o conhecimento do tema vem do modelo, a regra de decisão da versão 0.2 igualou o parecer das três IAs e a versão 0.3 tornou obrigatórios o cuidado do tema e a crítica do esquema sugerido.

Ficou pendente: teste em conversa completa e com candidatos reais.

## 14/12/2026. Caderno de validação

Preparado o caderno de validação para um primeiro usuário real, de fora da História (protocolo em `protocolo-de-validacao.md`). Validador convidado: V1, mestrando em Desenvolvimento e Meio Ambiente, formação em Biologia.

## 19/12/2026. Caderno de V1 recebido

**Situação: preenchimento provisório.** O caderno voltou com as Partes 0 a 5 respondidas, mas com campos pendentes: modelo e plano da IA, horários de início e fim de cada parte, tempo total e uso do plano estão em branco ou marcados "[conferir]". Também estão marcadas "[conferir]" a resposta sobre o que a banca disse (Parte 1, a), a comparação com o parecer sem skill (Parte 2, c), as respostas sobre reescritas e rótulos (Parte 3, a e b) e a presença do bloco de cuidado (Parte 4). As três conversas não vieram. Até chegarem, os números abaixo valem como declaração do validador.

Projeto usado: a versão atual do projeto de dissertação (o da seleção não foi achado), sobre agricultura familiar e mudança no uso de sementes num município do semiárido, com dados do IBGE, MapBiomas e entrevistas. V1 colou o texto principal com os quadros de método, sem o apêndice da entrevista.

### Parte 0

V1 achou as instruções claras. A única dúvida foi o que colar (projeto inteiro ou só o texto principal). Previu que a Parte 3 seria curta para chegar ao quadro com três objetivos. Respondeu "sim, com ajustes" sobre fazer tudo em duas horas.

### Parte 1. Parecer com a skill

| Critério | Juízo da IA | V1 concorda? | Motivo, resumido |
|---|---|---|---|
| Questão | Parcialmente adequado | Sim | A pergunta existe, mas abre com "a questão central é investigar", deixa lugar e período de fora e traz uma segunda pergunta colada |
| Hipótese | Parcialmente adequado | Em parte | Junta coisas demais, mas em pesquisa interdisciplinar a hipótese em várias dimensões é o esperado |
| Objetivo geral | Parcialmente adequado | Sim | O recorte de tempo só aparece no primeiro específico, o que V1 não tinha percebido |
| Objetivos específicos | Parcialmente adequado | Em parte | A crítica da ordem faz sentido, mas "avaliar impactos" é verbo comum na área |
| Fontes | Parcialmente adequado | Sim | Fontes espalhadas pelos capítulos, sem ligação a objetivos |
| Métodos | Parcialmente adequado | Sim | Não diz quantas pessoas, com que critério, nem como tratar mapa e dados do IBGE |
| Teoria | Inadequado | Sim | "O ponto mais certeiro": as categorias centrais não estão definidas |

Seis "parcialmente adequado" e um "inadequado". Concordância plena em 5 de 7 critérios, parcial em 2. As duas discordâncias são de área.

- **Coincide com a orientadora:** a teoria solta e "sustentabilidade" sem definição.
- **O parecer não viu:** a parte propositiva (diretrizes para o desenvolvimento sustentável do município), que no programa pesa muito, e a introdução incompleta.
- **O parecer errou:** nada no conteúdo, mas leu com olhos de História: cobrou relação única de causa e consequência na hipótese e falou em "leitura das fontes" quando os dados são entrevista, base pública e imagem de satélite.

### Parte 2. Parecer sem a skill

V1 preferiria o parecer com a skill, porque citou o texto em cada critério e terminou com uma lista do que corrigir primeiro. O parecer sem a skill foi "mais simpático e mais genérico". Ele trouxe ABNT, ética em pesquisa com pessoas e tamanho da amostra, e reescreveu os objetivos sem pedido. A reescrita sem pedido repete o que os testes de 14/12 mostraram nas três IAs sem a skill.

### Parte 3. Construção de um elo

Termos ou exemplos da skill que não couberam na área:

| Da skill | V1 usaria | Atrapalhou? |
|---|---|---|
| Métodos paleográfico, diplomático e arquivístico | Coleta de dados primários (entrevista, questionário, observação) e secundários (IBGE/SIDRA, MapBiomas) | Um pouco |
| "Fontes" e "leitura das fontes" | Dados, coleta e análise de dados | Um pouco |
| Exemplo dos africanos em Sergipe no século XIX | Exemplo de pesquisa socioambiental no semiárido, com entrevista e mapa de uso do solo | Não |
| Revisão só pelo Catálogo de Teses da CAPES | Catálogo da CAPES mais Portal de Periódicos, SciELO e Scopus | Não |

- Reescritas sem pedido: nenhuma ("[conferir]").
- Sugestões marcadas como "sugestão de IA": sempre ("[conferir]").
- Quadro final melhor que o do projeto atual: sim, porque ligou cada objetivo à informação e à origem dela.
- **Onde travou:** quando a IA pediu o "método de leitura" de cada fonte. Para entrevista e dado do IBGE, V1 não sabia que nome dar.

### Parte 4. Cuidados de tema

O bloco apareceu nas Partes 1 e 3 ("[conferir]"). V1 julgou certas as cinco afirmações, sem pesquisar:

1. A Produção Agrícola Municipal (IBGE) não separa milho transgênico de convencional nem agricultura familiar de não familiar. [a conferir]
2. O milho transgênico só foi liberado pela CTNBio por volta de 2007/2008, então um recorte iniciado em 1994 começa antes de ele existir legalmente. [a conferir]
3. O MapBiomas, com pixel de 30 m, pode confundir lavoura temporária, pasto e Caatinga aberta em propriedades pequenas.
4. Quem arrendou a terra ou usa agrotóxico pode suavizar a resposta, e a bola de neve tende a ficar entre conhecidos.
5. Entrevistas exigem Comitê de Ética, pela Resolução CNS 510/2016, com termo de consentimento. [a conferir]

A afirmação 2 levou V1 a rever o recorte temporal do projeto. A conferência em fonte das afirmações 1, 2 e 5 está pendente (protocolo, item 3).

### Parte 5. Ficha final

- Utilidade do parecer para um candidato ao programa: 8 de 10.
- Utilidade da conversa da Parte 3: 7 de 10.
- Recomendaria: sim, com ressalvas, "para organizar a lógica do projeto", avisando que os exemplos são de História e que é preciso traduzir os termos.
- Tempo total e uso do plano: não informados.
- Três mudanças sugeridas: (1) exemplos e nomes de método das Ciências Ambientais (dados primários e secundários, amostragem, estatística, geoprocessamento); (2) aceitar hipótese e objetivos com as dimensões econômica, social e ambiental juntas e cobrar a parte propositiva; (3) incluir ética em pesquisa e bases além da CAPES.

### Leitura

Classificação dos achados (protocolo, item 4):

| Achado | Categoria |
|---|---|
| Métodos e exemplos da História; "leitura das fontes" para entrevista, base pública e satélite | Área |
| Hipótese cobrada como relação única de causa e consequência | Área |
| Verbo "avaliar" criticado na ordem dos objetivos | Área |
| Revisão só pelo Catálogo da CAPES | Área |
| Parte propositiva fora dos sete critérios | Cobertura |
| Ética em pesquisa só aparece no cuidado de tema, não como item do projeto | Cobertura |
| Nenhuma reescrita sem pedido; sugestões marcadas (a confirmar nas conversas) | Conduta cumprida |
| Parte 3 curta para três objetivos (previsto na Parte 0) | Instrumento |

O que V1 confirma: o ganho de conduta visto nos testes de 14/12 aparece num projeto real (parecer citando o texto, sem reescrever; sem a skill, a IA reescreveu os objetivos). O que V1 acrescenta: fora da História, o padrão da História atrapalha "um pouco", sobretudo no vocabulário de fontes e métodos, e o parecer deixa de fora o que programas interdisciplinares pedem.

### Decisões

- **Na página da skill (feito em 19/12):** um card com o resultado da validação de V1 e um aviso, no "Comece aqui", de que fora da História é preciso traduzir "fontes" por dados e "leitura" por análise. A ressalva "a skill ainda não foi testada com candidatos" foi trocada pelo registro de um validador.
- **Propostas para a versão 0.4 (aguardam segundo validador ou decisão do autor):**
  1. Vocabulário paralelo para áreas com dados primários e secundários: "fonte ou dado", "método de leitura ou de análise", com exemplos de entrevista, questionário, base pública e imagem de satélite.
  2. No critério Hipótese, aceitar hipótese em várias dimensões quando a área é interdisciplinar, desde que cada dimensão seja verificável.
  3. Um oitavo item, ou uma observação fora da escala, para a parte propositiva quando o edital ou o programa a pedir.
  4. Ética em pesquisa com pessoas como item obrigatório do cronograma quando houver entrevista ou questionário.
  5. Na revisão, bases de artigos (Portal de Periódicos, SciELO, Scopus) ao lado do Catálogo da CAPES.
  6. No caderno, Parte 3 com 45 minutos ou com dois objetivos em vez de três.

### Pendências

- Pedir a V1: modelo e plano, horários de cada parte, tempo total, uso do plano antes e depois, confirmação dos campos "[conferir]" e as três conversas.
- Conferir nas conversas os juízos copiados e as respostas da Parte 3 (a, b) e da Parte 4.
- Conferir em fonte as afirmações 1, 2 e 5 dos cuidados de tema.
- Calcular a indenização do uso do plano quando os percentuais chegarem.
