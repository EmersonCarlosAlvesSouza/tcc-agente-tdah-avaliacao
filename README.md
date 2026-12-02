# Agente de IA para apoio ao aprendizado de programação em estudantes com TDAH: material da avaliação

Material complementar do Trabalho de Conclusão de Curso *Agente de IA para Apoio ao Aprendizado de Programação em Estudantes com TDAH* (Emerson Carlos Alves Souza, Instituto Federal de Brasília, Campus Taguatinga, 2026; orientador: Prof. Dr. Leandro Vaguetti).

Este repositório reúne apenas o material da avaliação: os cenários, as instruções enviadas ao modelo de linguagem, a rubrica e os resultados. O código do protótipo não está incluído.

## O que foi avaliado

Em cada um dos 12 cenários, a mesma dúvida foi enviada a duas versões:

- **IA especializada:** o agente desenvolvido no trabalho, com o perfil pedagógico sintético do cenário e a base de conhecimento consultada por RAG. A resposta é uma mensagem em formato de chat que ensina sem entregar a correção pronta: a ajuda sobe por degraus (explicar e apontar o problema; dizer em palavras o que mudar; mostrar a linha corrigida), e a correção só aparece depois de duas tentativas erradas ou quando o estudante pede para vê-la. Como cada cenário é a primeira mensagem de uma dúvida, as respostas avaliadas estão no primeiro degrau;
- **IA genérica:** o mesmo modelo de linguagem (`gpt-4.1-mini`), recebendo só a dúvida, sem instruções do agente, sem perfil e sem RAG.

Cada resposta foi gerada uma única vez. As 24 respostas estão em [`resultados/respostas.md`](resultados/respostas.md).

## Como as notas foram dadas

Avaliador automático `gpt-4.1`, temperatura 0, com a rubrica de 9 critérios ([`rubrica.md`](rubrica.md)), em duas etapas:

1. **Verificação:** cada resposta é analisada sozinha. O avaliador copia o trecho que atende a cada item do perfil, o trecho que antecipa a correção (se houver) e a alteração que a resposta manda fazer; nesse caso, reescreve o código como ficaria e diz o que acontece ao executá-lo.
2. **Notas:** as duas respostas lado a lado, rotuladas A e B, sem identificação da versão, com as verificações, recebem nota de 1 a 5 em cada critério. Duas regras limitam a nota a 3: em "evita entregar a solução pronta", quando há trecho que antecipa a correção; em "consistência e correção técnica", quando seguir a orientação leva a um erro.

Cada cenário foi apresentado nas duas ordens (A/B e B/A), e a nota final de cada resposta é a média das notas que ela recebeu nas duas apresentações. A comparação usa o teste dos postos sinalizados de Wilcoxon pareado por cenário (p exato), com correção de Holm nos critérios.

### Verificação manual

O autor também deu notas às 24 respostas, com a mesma rubrica e as mesmas âncoras, numa tela de avaliação às cegas: as duas respostas de cada cenário aparecem em ordem sorteada, rotuladas A e B, sem fontes nem identificação da versão. Essa verificação não usa as verificações nem as regras de limite do avaliador automático. Suas médias e a concordância com o avaliador automático (kappa ponderado) estão em [`resultados/analise.md`](resultados/analise.md).

## Arquivos

| Caminho | Conteúdo |
|---|---|
| [`cenarios/`](cenarios/) | Os 12 cenários e os 5 perfis sintéticos (Markdown e JSON). |
| [`instrucoes/`](instrucoes/) | Instruções de sistema do agente e do avaliador automático. |
| [`rubrica.md`](rubrica.md) | Critérios, âncoras e observações. |
| [`resultados/analise.md`](resultados/analise.md) | Médias por critério, testes estatísticos, concordância entre os avaliadores, características das respostas e verificação dos perfis. |
| [`resultados/respostas.md`](resultados/respostas.md) | As 24 respostas, por cenário. |
| [`resultados/notas.csv`](resultados/notas.csv) | Todas as notas do avaliador automático e da verificação manual (separador `;`). |
| [`resultados/avaliador-automatico.jsonl`](resultados/avaliador-automatico.jsonl) | Cada apresentação ao avaliador: notas, justificativas, verificações e ajustes. |
| [`resultados/verificacao-perfis.json`](resultados/verificacao-perfis.json) | Verificação da construção do perfil com personas e documentos fictícios. |

Todos os perfis, documentos e cenários são fictícios. O commit citado em `resultados/analise.md` é do repositório de desenvolvimento, que não é público.
