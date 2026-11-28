# AETHER: bot de trading algorítmico com validação offline

**Tipo:** estudo de caso · **Contexto:** projeto próprio · **Status:** em desenvolvimento e validação offline; ainda sem operação com capital real

## Problema
Um sistema que opera de forma automática precisa manter o estado das posições coerente com a realidade da conta, mesmo quando ordens falham, são canceladas ou confirmadas com atraso. Erros nesse ponto geram posições registradas que não existem, saldos descasados e decisões tomadas com informação errada.

## Solução
- Serviço assíncrono em Python que roda em ciclo contínuo, com modo simulado por padrão e trava que impede duas instâncias ao mesmo tempo.
- Estado das posições gravado de forma atômica, com backup, e reconciliação entre o estado interno e o saldo da conta.
- Trava de segurança com confirmação em leituras consecutivas, alertas e comandos por Telegram.
- Painel web somente leitura para acompanhar o estado.
- Validação offline com um livro de posições determinístico, alimentado por eventos, com regras explícitas para confirmações que chegam atrasadas: o evento fica pendente de reconciliação, a resolução exige justificativa e responsável, e a liberação é manual. O livro evita duplicidade e reconstrói o estado a partir do histórico de eventos.
- Testes de caracterização e de regressão, e uma verificação antes de qualquer implantação.

## Tecnologias
Python (asyncio, pandas, numpy), Telegram, React e TypeScript no painel, Docker e pytest.

## Meu papel
Projeto próprio: concepção, definição das regras de validação e desenvolvimento assistido por IA.

## Resultado qualitativo
Arquitetura e validação offline documentadas, com bloqueios e critérios explícitos, e mais de cem testes de caracterização do livro de posições, executados em lotes isolados. O projeto ainda não opera com capital real, e não há resultado financeiro a divulgar.

## Aprendizados
- Separar o pedido, a confirmação e o estado evita que uma informação duvidosa altere a posição.
- Recusar uma operação inválida sem alterar nenhum estado simplifica a recuperação.
- Documentar o que ainda não foi demonstrado faz parte da validação.
