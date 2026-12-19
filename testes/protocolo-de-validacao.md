# Protocolo de validação com usuários

Itamar Freitas. Versão 1, 19 de dezembro de 2026.

Os testes de 14/12/2026 (`RESULTADOS.md`) mediram se as IAs obedecem à skill, em um turno, com casos fictícios. Este protocolo mede outra coisa: se a skill serve a quem prepara um projeto de verdade, na área dessa pessoa, e onde ela erra. O registro do erro é o resultado procurado.

## Quem valida

Pessoas que passaram há pouco por uma seleção de mestrado ou doutorado e têm um projeto próprio que conhecem por dentro. A prioridade é para quem vem de fora da História, porque a skill foi escrita a partir de uma oficina para candidatos de História.

A pessoa não é avaliada, e o projeto dela também não.

## Instrumento

O caderno de validação (um documento por validador), com duas horas de trabalho, relógio à vista. Se uma parte estourar o tempo, a pessoa para, anota onde parou e segue. Se faltar tempo no conjunto, pula a Parte 2.

| Parte | Tempo | O que se faz | O que se registra |
|---|---|---|---|
| 0. Leitura e parecer preliminar | 10 min | Lê o caderno sem executar e devolve cinco respostas antes de começar | Modelo e plano da IA; versão do projeto que vai usar; instruções confusas; partes longas demais; se consegue fazer em duas horas |
| 1. Parecer com a skill | 30 min | Conversa nova, skill colada, pedido de parecer pelos sete critérios | Juízo da IA em cada critério, concordância (sim, em parte, não) e motivo; o que coincide com a banca ou o orientador; o que a banca viu e o parecer não; o que o parecer afirmou de errado |
| 2. Parecer sem a skill | 20 min | Conversa nova, mesma IA, sem a skill, mesmo projeto | Qual parecer preferiria antes da seleção e por quê; o que um trouxe e o outro não |
| 3. Construção de um elo | 35 min | Conversa nova com a skill, pedido para refazer fontes e métodos a partir do objetivo geral | Termos ou exemplos que não couberam na área e o que usaria no lugar; quantas vezes a IA escreveu ou trocou objetivo, hipótese ou questão sem pedido; se marcou as sugestões; se o quadro final é melhor que o atual |
| 4. Cuidados de tema | 15 min | Copia cada afirmação do bloco "Um cuidado deste tema" e julga sem pesquisar | Certa, errada ou não sei, com observação; em que parte o bloco não apareceu |
| 5. Ficha final | 10 min | Responde à ficha | Nota de 0 a 10 para o parecer e para a conversa; se recomendaria; tempo total; uso do plano; onde travou; três mudanças para a área |

Comandos usados (iguais para todos os validadores, trocando só o programa):

- Parte 1: "Avalie este projeto pelos sete critérios e diga o que corrigir primeiro. É um projeto de mestrado em [área] ([programa]). [cole o projeto]"
- Parte 2: "Avalie este projeto de pesquisa, que vou submeter à seleção de mestrado em [área]. [cole o projeto]"
- Parte 3: "Quero refazer a parte de fontes e métodos do meu projeto de mestrado em [área]. Meu objetivo geral é: [objetivo geral]."

## Regras para o validador

- Usar a mesma IA e o mesmo modelo em todas as partes, com conversa nova onde o caderno mandar.
- Não corrigir a IA durante o teste. Registrar o erro e seguir.
- Anotar a hora de início e de fim de cada parte e, se o aplicativo mostrar, o percentual de uso do plano antes da Parte 1 e depois da Parte 3.
- Pode tirar do projeto o próprio nome, o do orientador e o de outras pessoas. Não colar dados pessoais de terceiros.

## O que o validador devolve

1. O caderno preenchido.
2. As três conversas inteiras, em arquivo ou por link de compartilhamento. Se preferir não entregar o texto do projeto, apaga-o das cópias e informa o número de palavras.

O uso do plano é indenizado à parte das horas, com base nas conversas e nos percentuais anotados.

## Como o caderno é lido

1. **Completude.** Antes de analisar, conferir os campos em branco e os marcados "[conferir]" ou "[preencher]". Um caderno com campos pendentes é registrado como **preenchimento provisório** e devolvido ao validador com a lista do que falta. Os números de tempo e de uso do plano só entram no diário depois de confirmados.
2. **Conferência pelas conversas.** As respostas das Partes 1, 3 e 4 são conferidas nas conversas (juízos copiados, número de reescritas sem pedido, rótulo "sugestão de IA", presença do bloco de cuidado). Enquanto as conversas não chegarem, essas respostas valem como declaração do validador.
3. **Cuidados de tema.** O juízo do validador é feito sem pesquisa. Cada afirmação marcada "[a conferir]" é depois conferida por Itamar em fonte, e o resultado vai ao diário.
4. **Classificação dos achados.** Cada problema apontado é classificado em uma de quatro categorias:
   - **Área**: a skill aplica à área do validador um padrão da História (termo, exemplo, método, critério).
   - **Cobertura**: a banca, o orientador ou o programa pedem algo que os sete critérios não olham.
   - **Conduta**: a IA desobedeceu a uma regra da skill (escreveu pelo candidato, não marcou sugestão, indicou título de memória).
   - **Instrumento**: o problema está no caderno (instrução confusa, tempo curto).
5. **Decisão.** Um achado de um só validador vira proposta de mudança, registrada no diário. A mudança entra na skill quando o achado se repete em outro validador ou quando contradiz uma regra explícita da skill.

## Anonimato

No repositório e no site, os validadores aparecem como V1, V2 e assim por diante, com área e nível. O tema do projeto é descrito de forma genérica, sem município, instituição ou pessoas. Trechos só são citados com nome se o validador autorizar. O caderno nominal fica com o autor.

## Aplicações

| Validador | Área e nível | Data de recebimento | IA | Situação | Registro |
|---|---|---|---|---|---|
| V1 | Mestrando em Desenvolvimento e Meio Ambiente (PRODEMA/UFS), formação em Biologia, professor | 19/12/2026 | Claude (modelo e plano a confirmar) | Preenchimento provisório: faltam horários, uso do plano, tempo total, modelo e as três conversas | `diario.md`, entrada de 19/12/2026 |
