# Instruções enviadas ao modelo de linguagem

Instruções de sistema (*prompts*) na versão usada na avaliação.

| Arquivo | Onde é usado |
|---|---|
| `1-tutor-interpretacao.md` | Agente: identifica o tipo de apoio e formula as duas consultas à base de conhecimento. |
| `2-tutor-geracao.md` | Agente: gera a resposta estruturada. Recebe também as diretrizes do perfil, os trechos recuperados da base, o histórico recente e a dúvida. |
| `3-perfil-documento.md` | Extração do perfil pedagógico a partir do documento de referência (laudo, relatório). |
| `4-perfil-conversa.md` | Conversa inicial que constrói ou complementa o perfil. |
| `5-avaliador-verificacao.md` | Avaliador automático, etapa 1: verificação de cada resposta isoladamente. |
| `6-avaliador-notas.md` | Avaliador automático, etapa 2: notas das duas respostas lado a lado. A marcação `{{RUBRICA}}` é substituída pelos nove critérios de [`../rubrica.md`](../rubrica.md), com âncoras e observações. |

A **IA genérica** não recebe instrução de sistema: apenas a dúvida, com o tópico, a linguagem, o código e a mensagem de erro, no mesmo modelo (`gpt-4.1-mini`) e com a mesma temperatura (0,3) usada na geração da resposta do agente.
