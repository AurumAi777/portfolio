# Aurum Atlas

**Tipo:** resumo · **Contexto:** projeto próprio · **Status:** protótipo (MVP local)

**Problema:** registrar, em um só lugar, a ligação entre cada projeto, seu contexto, o uso de IA e
as decisões e ações que saíram das conversas, sem que nada entre no registro sem revisão.

**Solução:** painel local com:
- catálogo de projetos;
- importação de registros de uso de IA, com deduplicação;
- separação de custos em consumo observado, estimado, despesa confirmada e assinatura
  compartilhada;
- importação de conversas com o original preservado e verificação de integridade;
- aprovação manual de decisões e ações;
- geração de um pacote de contexto para retomar o trabalho.

Por desenho, o painel não executa agentes, não varre pastas e não acessa serviços externos: só
mostra o que foi declarado, importado ou aprovado.

**Tecnologias:** Node.js sem dependências externas, HTML e JavaScript sem framework, testes com o
executor nativo do Node.

**Meu papel:** projeto próprio. Parte da base veio do [Ernanes](ernanes.md), com a procedência
documentada.

**Resultado qualitativo:** MVP local com testes automatizados. A análise automática de conversas
ficou de fora até haver um provedor de IA aprovado. Por enquanto, a análise é escrita à mão e
importada.

**Aprendizados:** deixar os limites explícitos ("o que ele não faz") é tão importante quanto listar
as funções. Um dado ausente precisa aparecer como ausente, e não como zero.
