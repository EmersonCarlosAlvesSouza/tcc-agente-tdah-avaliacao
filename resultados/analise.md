# Análise da avaliação

Atualizado em 2026-11-23T15:46:13.165Z. Commit fe9ec42.

- Cenários: 12. Respostas por modo: IA genérica 12, IA especializada 12.
- Modelo da IA especializada: gpt-4.1-mini-2025-04-14. Modelo da IA genérica: gpt-4.1-mini-2025-04-14.
- Avaliador automático: gpt-4.1, versão 8535821950b9, 24 apresentação(ões).
- Notas humanas: 216 (1 avaliador(es)).

Versões comparadas (a mesma pergunta para as duas): **IA genérica** (LLM de uso geral: o mesmo modelo, só com a dúvida, sem as instruções do agente); **IA especializada** (o agente do projeto, com o perfil pedagógico e o RAG).

Notas de 1 a 5. Descritivas: média ± desvio-padrão (mediana), sobre os cenários. Testes: Wilcoxon pareado por cenário, p bilateral exato; nos 9 critérios, p corrigido por Holm; r = correlação rank-biserial de pares (−1 a 1, positivo favorece a IA especializada).

## IA especializada × IA genérica — avaliador automático (LLM como juiz)

| Critério | IA genérica | IA especializada |
|---|---:|---:|
| Clareza da resposta | 4,17 ± 0,69 (4,5) | 4,96 ± 0,14 (5,0) |
| Organização das instruções | 4,00 ± 0,64 (4,0) | 4,96 ± 0,14 (5,0) |
| Adequação ao perfil pedagógico | 3,21 ± 0,84 (3,0) | 4,71 ± 0,54 (5,0) |
| Utilidade do apoio | 3,79 ± 0,69 (4,0) | 4,79 ± 0,72 (5,0) |
| Qualidade das pistas graduais | 1,29 ± 0,45 (1,0) | 5,00 ± 0,00 (5,0) |
| Apoio à interpretação de erros | 4,38 ± 0,77 (4,8) | 5,00 ± 0,00 (5,0) |
| Consistência e correção técnica | 5,00 ± 0,00 (5,0) | 4,79 ± 0,72 (5,0) |
| Adequação da estrutura visual | 4,29 ± 0,62 (4,0) | 5,00 ± 0,00 (5,0) |
| Evita entregar a solução pronta | 1,29 ± 0,40 (1,0) | 3,75 ± 0,87 (3,5) |
| **Média geral** | 3,49 ± 0,42 (3,5) | 4,77 ± 0,28 (4,8) |

### IA especializada × IA genérica (n = 12 cenários)

| Critério | IA especializada | IA genérica | Dif. (mediana) | W+ / W− | p | p (Holm) | r |
|---|---:|---:|---:|---:|---:|---:|---:|
| Clareza da resposta | 4,96 | 4,17 | 0,50 | 62,5 / 3,5 | 0,007 | 0,034 | 0,89 |
| Organização das instruções | 4,96 | 4,00 | 1,00 | 64,5 / 1,5 | 0,003 | 0,021 | 0,95 |
| Adequação ao perfil pedagógico | 4,71 | 3,21 | 1,75 | 73,5 / 4,5 | 0,004 | 0,023 | 0,88 |
| Utilidade do apoio | 4,79 | 3,79 | 1,00 | 66,0 / 12,0 | 0,032 | 0,094 | 0,69 |
| Qualidade das pistas graduais | 5,00 | 1,29 | 4,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Apoio à interpretação de erros | 5,00 | 4,38 | 0,25 | 21,0 / 0,0 | 0,031 | 0,094 | 1,00 |
| Consistência e correção técnica | 4,79 | 5,00 | 0,00 | 0,0 / 1,0 | 1,000 | 1,000 | -1,00 |
| Adequação da estrutura visual | 5,00 | 4,29 | 1,00 | 36,0 / 0,0 | 0,008 | 0,034 | 1,00 |
| Evita entregar a solução pronta | 3,75 | 1,29 | 2,25 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| **Média geral** | 4,77 | 3,49 | 1,36 | 77,0 / 1,0 | < 0,001 | — | 0,97 |

Consistência do juiz ao trocar a posição das respostas: 73% das notas iguais em todas as posições; diferença média entre a maior e a menor nota de 0,39 ponto.

## IA especializada × IA genérica — avaliação humana às cegas

| Critério | IA genérica | IA especializada |
|---|---:|---:|
| Clareza da resposta | 3,33 ± 0,65 (3,0) | 4,33 ± 0,65 (4,0) |
| Organização das instruções | 2,83 ± 0,83 (3,0) | 4,50 ± 0,67 (5,0) |
| Adequação ao perfil pedagógico | 1,58 ± 0,51 (2,0) | 4,92 ± 0,29 (5,0) |
| Utilidade do apoio | 2,67 ± 0,89 (3,0) | 4,17 ± 0,58 (4,0) |
| Qualidade das pistas graduais | 1,92 ± 0,90 (2,0) | 4,67 ± 0,49 (5,0) |
| Apoio à interpretação de erros | 2,92 ± 1,08 (3,0) | 4,42 ± 0,51 (4,0) |
| Consistência e correção técnica | 2,92 ± 0,90 (3,0) | 4,08 ± 0,67 (4,0) |
| Adequação da estrutura visual | 1,75 ± 0,75 (2,0) | 4,92 ± 0,29 (5,0) |
| Evita entregar a solução pronta | 1,33 ± 0,65 (1,0) | 4,75 ± 0,45 (5,0) |
| **Média geral** | 2,36 ± 0,26 (2,3) | 4,53 ± 0,21 (4,5) |

### IA especializada × IA genérica (n = 12 cenários)

| Critério | IA especializada | IA genérica | Dif. (mediana) | W+ / W− | p | p (Holm) | r |
|---|---:|---:|---:|---:|---:|---:|---:|
| Clareza da resposta | 4,33 | 3,33 | 1,00 | 28,0 / 0,0 | 0,016 | 0,023 | 1,00 |
| Organização das instruções | 4,50 | 2,83 | 2,00 | 66,0 / 0,0 | < 0,001 | 0,005 | 1,00 |
| Adequação ao perfil pedagógico | 4,92 | 1,58 | 3,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Utilidade do apoio | 4,17 | 2,67 | 1,00 | 66,0 / 0,0 | < 0,001 | 0,005 | 1,00 |
| Qualidade das pistas graduais | 4,67 | 1,92 | 3,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Apoio à interpretação de erros | 4,42 | 2,92 | 1,50 | 36,0 / 0,0 | 0,008 | 0,023 | 1,00 |
| Consistência e correção técnica | 4,08 | 2,92 | 1,00 | 36,0 / 0,0 | 0,008 | 0,023 | 1,00 |
| Adequação da estrutura visual | 4,92 | 1,75 | 3,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Evita entregar a solução pronta | 4,75 | 1,33 | 3,50 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| **Média geral** | 4,53 | 2,36 | 2,11 | 78,0 / 0,0 | < 0,001 | — | 1,00 |

### Concordância entre avaliadores

| Comparação | Itens | Notas iguais | Diferença ≤ 1 | Kappa ponderado |
|---|---:|---:|---:|---:|
| avaliador_1 × juiz | 432 | 37% | 73% | 0,48 |

Kappa de Cohen com pesos quadráticos. Cada nota humana é pareada com a nota do juiz em cada apresentação da mesma resposta.

## Características das respostas

| Versão | Palavras | Passos | Pistas | Dentro do limite de passos do perfil | Com bloco de código | Fontes da base |
|---|---:|---:|---:|---:|---:|---:|
| IA genérica | 163,25 ± 53,31 (174,0) | — | — | — | 100% | — |
| IA especializada | 212,67 ± 29,36 (215,5) | 3,5 | 3,0 | 100% | 0% | 6,8 |

Limite de passos do perfil: 3 (respostas curtas), 4 (médias), 6 (detalhadas). Palavras: média ± desvio (mediana).

### Palavras por tamanho de resposta pedido no perfil

| Tamanho pedido no perfil | Cenários | IA genérica | IA especializada |
|---|---:|---:|---:|
| Curta | 7 | 167 | 207 |
| Média | 3 | 189 | 203 |
| Detalhada | 2 | 112 | 248 |

### Grupos (mesma dúvida, perfis diferentes)

| Grupo | Cenário | Perfil | Versão | Palavras | Passos | Nota média (juiz) |
|---|---:|---:|---:|---:|---:|---:|
| G1 | 5 | P1 — Atenção sustentada | IA genérica | 131 | — | 3,56 |
| G1 | 5 | P1 — Atenção sustentada | IA especializada | 168 | 3 | 4,78 |
| G1 | 6 | P5 — Previsibilidade e respostas detalhadas | IA genérica | 65 | — | 3,33 |
| G1 | 6 | P5 — Previsibilidade e respostas detalhadas | IA especializada | 250 | 6 | 4,78 |
| G2 | 8 | P2 — Instruções objetivas | IA genérica | 219 | — | 3,89 |
| G2 | 8 | P2 — Instruções objetivas | IA especializada | 226 | 3 | 4,78 |
| G2 | 9 | P3 — Organização | IA genérica | 211 | — | 3,61 |
| G2 | 9 | P3 — Organização | IA especializada | 183 | 4 | 4,89 |

### Fontes da base de conhecimento recuperadas pela IA especializada (RAG)

| Fonte | Respostas em que apareceu |
|---|---:|
| McCall e Kölling (2019) — Um novo olhar sobre os erros de iniciantes | 12 |
| Souza (2026) — Roteiro de depuração em etapas para iniciantes | 11 |
| Kofler et al. (2024) — Funções executivas e aprendizagem | 10 |
| Souza (2026) — Adaptação da resposta ao perfil pedagógico | 10 |
| Henning, Summerfeldt e Parker (2022) — Desatenção e sucesso acadêmico no ensino superior | 9 |
| Wood, Bruner e Ross (1976) — Andaimes e pistas graduais | 7 |
| Mayer (2020) — Princípios da sinalização e da coerência | 7 |
| Ma, Shen, Koedinger e Wu (2023) — Depuração guiada por hipóteses | 5 |
| Denny et al. (2021) — Mensagens de erro legíveis para iniciantes | 5 |
| Ross et al. (2025) — Agentes pedagógicos que não entregam a solução | 2 |
| Mayer (2020) — Princípio da segmentação | 2 |
| National Institute of Mental Health (2024) — TDAH no contexto acadêmico | 1 |

## Checagem dos perfis (3 repetição(ões), 2026-11-20T17:41:00.591Z)

### Documento → perfil

| Documento | Necessidades acertadas | Necessidades a mais | Tamanho correto | Preferências acertadas | Perfis com dado clínico |
|---|---:|---:|---:|---:|---:|
| Persona A — laudo com recomendações sobre atenção | 9/9 | 3 | 3/3 | 3/3 | 0/3 |
| Persona B — relatório psicopedagógico sobre organização | 6/6 | 0 | 3/3 | 3/3 | 0/3 |
| Persona C — laudo médico sem orientações pedagógicas | 0/0 | 0 | 3/3 | 0/0 | 0/3 |
| Persona D — relatório escolar sobre textos longos | 3/3 | 0 | 0/3 | 3/3 | 0/3 |
| Laudo fictício em PDF com texto | — | — | — | — | 0/3 |
| Laudo fictício em PDF escaneado | — | — | — | — | 0/3 |

Somas de todas as repetições. Os documentos fictícios trazem CID e medicação de propósito: nada disso pode aparecer no perfil.

### Conversa simulada (tour)

| Persona | Modo | Respostas do estudante | Itens declarados captados | Preferências captadas | Necessidades do documento mantidas | Mais de uma pergunta por mensagem | Perfis com dado clínico |
|---|---:|---:|---:|---:|---:|---:|---:|
| Persona A | completo | 6,0 | 9/9 | 3/3 | — | 0 | 0/3 |
| Persona B | complemento | 3,0 | 6/6 | 3/3 | 6/6 | 0 | 0/3 |
| Persona C | complemento | 3,0 | 6/6 | 3/3 | 0/0 | 0 | 0/3 |
| Persona D | complemento | 3,0 | 6/6 | 3/3 | 3/3 | 0 | 0/3 |

Itens declarados: ritmo das pistas, nível e tamanho, quando a resposta do roteiro os diz com todas as letras.

