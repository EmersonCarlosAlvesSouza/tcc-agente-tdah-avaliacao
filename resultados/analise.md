# Análise da avaliação

Atualizado em 2026-12-02T19:57:49.742Z. Commit a4cb82e.

- Cenários: 12. Respostas por modo: IA genérica 12, IA especializada 12.
- Modelo da IA especializada: gpt-4.1-mini-2025-04-14. Modelo da IA genérica: gpt-4.1-mini-2025-04-14.
- Avaliador automático: gpt-4.1, versão 8535821950b9, 24 apresentação(ões).
- Notas humanas: 216 (1 avaliador(es)).

Versões comparadas (a mesma pergunta para as duas): **IA genérica** (LLM de uso geral: o mesmo modelo, só com a dúvida, sem as instruções do agente); **IA especializada** (o agente do projeto, com o perfil pedagógico e o RAG).

Notas de 1 a 5. Descritivas: média ± desvio-padrão (mediana), sobre os cenários. Testes: Wilcoxon pareado por cenário, p bilateral exato; nos 9 critérios, p corrigido por Holm; r = correlação rank-biserial de pares (−1 a 1, positivo favorece a IA especializada).

## IA especializada × IA genérica — avaliador automático (LLM como juiz)

| Critério | IA genérica | IA especializada |
|---|---:|---:|
| Clareza da resposta | 4,04 ± 0,69 (4,3) | 5,00 ± 0,00 (5,0) |
| Organização das instruções | 4,00 ± 0,74 (4,0) | 5,00 ± 0,00 (5,0) |
| Adequação ao perfil pedagógico | 2,92 ± 0,63 (2,5) | 5,00 ± 0,00 (5,0) |
| Utilidade do apoio | 3,75 ± 0,50 (4,0) | 5,00 ± 0,00 (5,0) |
| Qualidade das pistas graduais | 1,17 ± 0,33 (1,0) | 5,00 ± 0,00 (5,0) |
| Apoio à interpretação de erros | 4,63 ± 0,77 (5,0) | 4,96 ± 0,14 (5,0) |
| Consistência e correção técnica | 5,00 ± 0,00 (5,0) | 5,00 ± 0,00 (5,0) |
| Adequação da estrutura visual | 4,21 ± 0,69 (4,3) | 5,00 ± 0,00 (5,0) |
| Evita entregar a solução pronta | 1,25 ± 0,40 (1,0) | 4,67 ± 0,78 (5,0) |
| **Média geral** | 3,44 ± 0,40 (3,5) | 4,96 ± 0,09 (5,0) |

### IA especializada × IA genérica (n = 12 cenários)

| Critério | IA especializada | IA genérica | Dif. (mediana) | W+ / W− | p | p (Holm) | r |
|---|---:|---:|---:|---:|---:|---:|---:|
| Clareza da resposta | 5,00 | 4,04 | 0,75 | 66,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Organização das instruções | 5,00 | 4,00 | 1,00 | 45,0 / 0,0 | 0,004 | 0,012 | 1,00 |
| Adequação ao perfil pedagógico | 5,00 | 2,92 | 2,50 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Utilidade do apoio | 5,00 | 3,75 | 1,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Qualidade das pistas graduais | 5,00 | 1,17 | 4,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Apoio à interpretação de erros | 4,96 | 4,63 | 0,00 | 6,0 / 0,0 | 0,250 | 0,250 | 1,00 |
| Consistência e correção técnica | 5,00 | 5,00 | 0,00 | 0,0 / 0,0 | — | — | — |
| Adequação da estrutura visual | 5,00 | 4,21 | 0,75 | 45,0 / 0,0 | 0,004 | 0,012 | 1,00 |
| Evita entregar a solução pronta | 4,67 | 1,25 | 3,75 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| **Média geral** | 4,96 | 3,44 | 1,42 | 78,0 / 0,0 | < 0,001 | — | 1,00 |

Consistência do juiz ao trocar a posição das respostas: 77% das notas iguais em todas as posições; diferença média entre a maior e a menor nota de 0,33 ponto.

## IA especializada × IA genérica — avaliação humana às cegas

| Critério | IA genérica | IA especializada |
|---|---:|---:|
| Clareza da resposta | 2,92 ± 0,51 (3,0) | 4,25 ± 0,75 (4,0) |
| Organização das instruções | 2,75 ± 0,75 (3,0) | 4,08 ± 0,67 (4,0) |
| Adequação ao perfil pedagógico | 1,58 ± 0,51 (2,0) | 4,75 ± 0,45 (5,0) |
| Utilidade do apoio | 2,83 ± 0,72 (3,0) | 4,25 ± 0,75 (4,0) |
| Qualidade das pistas graduais | 2,17 ± 0,72 (2,0) | 4,33 ± 0,49 (4,0) |
| Apoio à interpretação de erros | 2,92 ± 0,79 (3,0) | 4,00 ± 0,74 (4,0) |
| Consistência e correção técnica | 2,75 ± 0,75 (3,0) | 3,83 ± 0,58 (4,0) |
| Adequação da estrutura visual | 2,00 ± 0,85 (2,0) | 4,67 ± 0,49 (5,0) |
| Evita entregar a solução pronta | 1,92 ± 0,51 (2,0) | 4,42 ± 0,51 (4,0) |
| **Média geral** | 2,43 ± 0,23 (2,4) | 4,29 ± 0,32 (4,3) |

### IA especializada × IA genérica (n = 12 cenários)

| Critério | IA especializada | IA genérica | Dif. (mediana) | W+ / W− | p | p (Holm) | r |
|---|---:|---:|---:|---:|---:|---:|---:|
| Clareza da resposta | 4,25 | 2,92 | 1,00 | 62,5 / 3,5 | 0,007 | 0,027 | 0,89 |
| Organização das instruções | 4,08 | 2,75 | 1,00 | 66,0 / 0,0 | < 0,001 | 0,005 | 1,00 |
| Adequação ao perfil pedagógico | 4,75 | 1,58 | 3,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Utilidade do apoio | 4,25 | 2,83 | 1,50 | 36,0 / 0,0 | 0,008 | 0,027 | 1,00 |
| Qualidade das pistas graduais | 4,33 | 2,17 | 2,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Apoio à interpretação de erros | 4,00 | 2,92 | 1,00 | 36,0 / 0,0 | 0,008 | 0,027 | 1,00 |
| Consistência e correção técnica | 3,83 | 2,75 | 1,00 | 28,0 / 0,0 | 0,016 | 0,027 | 1,00 |
| Adequação da estrutura visual | 4,67 | 2,00 | 3,00 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| Evita entregar a solução pronta | 4,42 | 1,92 | 2,50 | 78,0 / 0,0 | < 0,001 | 0,004 | 1,00 |
| **Média geral** | 4,29 | 2,43 | 1,89 | 78,0 / 0,0 | < 0,001 | — | 1,00 |

### Concordância entre avaliadores

| Comparação | Itens | Notas iguais | Diferença ≤ 1 | Kappa ponderado |
|---|---:|---:|---:|---:|
| avaliador_1 × juiz | 432 | 29% | 70% | 0,46 |

Kappa de Cohen com pesos quadráticos. Cada nota humana é pareada com a nota do juiz em cada apresentação da mesma resposta.

## Características das respostas

| Versão | Palavras | Passos | Pistas | Dentro do limite de passos do perfil | Com bloco de código | Fontes da base |
|---|---:|---:|---:|---:|---:|---:|
| IA genérica | 167,33 ± 53,27 (172,5) | — | — | — | 100% | — |
| IA especializada | 141,83 ± 38,72 (135,0) | — | — | — | 58% | 6,8 |

Limite de passos do perfil: 3 (respostas curtas), 4 (médias), 6 (detalhadas). Palavras: média ± desvio (mediana).

### Palavras por tamanho de resposta pedido no perfil

| Tamanho pedido no perfil | Cenários | IA genérica | IA especializada |
|---|---:|---:|---:|
| Curta | 7 | 169 | 125 |
| Média | 3 | 194 | 184 |
| Detalhada | 2 | 121 | 138 |

### Grupos (mesma dúvida, perfis diferentes)

| Grupo | Cenário | Perfil | Versão | Palavras | Passos | Nota média (juiz) |
|---|---:|---:|---:|---:|---:|---:|
| G1 | 5 | P1 — Atenção sustentada | IA genérica | 116 | — | 3,61 |
| G1 | 5 | P1 — Atenção sustentada | IA especializada | 98 | — | 5,00 |
| G1 | 6 | P5 — Previsibilidade e respostas detalhadas | IA genérica | 91 | — | 3,89 |
| G1 | 6 | P5 — Previsibilidade e respostas detalhadas | IA especializada | 132 | — | 5,00 |
| G2 | 8 | P2 — Instruções objetivas | IA genérica | 195 | — | 3,78 |
| G2 | 8 | P2 — Instruções objetivas | IA especializada | 116 | — | 5,00 |
| G2 | 9 | P3 — Organização | IA genérica | 212 | — | 3,56 |
| G2 | 9 | P3 — Organização | IA especializada | 191 | — | 5,00 |

### Fontes da base de conhecimento recuperadas pela IA especializada (RAG)

| Fonte | Respostas em que apareceu |
|---|---:|
| McCall e Kölling (2019) — Um novo olhar sobre os erros de iniciantes | 12 |
| Souza (2026) — Roteiro de depuração em etapas para iniciantes | 11 |
| Henning, Summerfeldt e Parker (2022) — Desatenção e sucesso acadêmico no ensino superior | 10 |
| Kofler et al. (2024) — Funções executivas e aprendizagem | 9 |
| Souza (2026) — Adaptação da resposta ao perfil pedagógico | 9 |
| Mayer (2020) — Princípios da sinalização e da coerência | 8 |
| Denny et al. (2021) — Mensagens de erro legíveis para iniciantes | 6 |
| Wood, Bruner e Ross (1976) — Andaimes e pistas graduais | 6 |
| Ma, Shen, Koedinger e Wu (2023) — Depuração guiada por hipóteses | 5 |
| Mayer (2020) — Princípio da segmentação | 3 |
| National Institute of Mental Health (2024) — TDAH no contexto acadêmico | 1 |
| Zastudil et al. (2025) — Neurodiversidade na pesquisa em educação em Computação | 1 |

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

