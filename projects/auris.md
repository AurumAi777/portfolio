# Auris: atendimento com IA para pequenos negócios

**Tipo:** estudo de caso · **Área:** atendimento e automação · **Contexto:** projeto da Aurum ·
**Status:** consulte o [portfólio](https://aurumaisolutions.vercel.app/)

## Problema

Pequenos negócios recebem mensagens por vários canais e a qualquer hora, mas costumam ter pouca
gente para responder. Mensagem fora do horário, atendente de férias, cliente que diz "vou pensar" e
ninguém retoma, conversas acumuladas sem saber quais ficaram sem resposta: em todos esses casos o
cliente pode ir embora sem que o negócio perceba.

## Solução

Um atendente de IA que trabalha nos canais de mensagem do negócio e cobre o ciclo inicial do
atendimento:

- **Resposta imediata** em WhatsApp e outros canais, a qualquer hora.
- **Agendamento:** consulta a disponibilidade no Google Calendar, oferece horários e confirma na
  própria conversa.
- **Follow-up:** retoma conversas que pararam sem decisão.
- **Funil visual:** as conversas ficam em um quadro Kanban, para a equipe acompanhar cada etapa.
- **Passagem para uma pessoa:** a equipe é avisada quando a conversa precisa de atendimento humano.
- **Configuração por nicho:** cada segmento recebe um prompt e uma base de conhecimento próprios.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Integração com WhatsApp | Node.js |
| Modelos de linguagem | OpenAI, com Groq como alternativa |
| Voz | ElevenLabs (texto para fala) |
| Agenda | Google Calendar API |
| Orquestração de fluxos | n8n |
| Atendimento e funil | Chatwoot |

## Meu papel

Participação no desenvolvimento da solução, em projeto da Aurum.

## Resultado qualitativo

Uma solução que reúne, em um mesmo fluxo, a resposta, o agendamento, o follow-up e a passagem para
atendimento humano, e que pode ser configurada para nichos diferentes.

## Aprendizados

- **Base de conhecimento gerada vale mais que copiada.** Quando o sistema do próprio cliente já
  tem as regras do negócio, importar essas regras automaticamente evita que a cópia escrita à mão
  fique desatualizada sem ninguém perceber.
- **Um prompt de nicho não sabe quando uma decisão do cliente muda.** Ele precisa de revisão
  periódica junto com o cliente, não só no momento da criação.
- **Testar antes de publicar.** Um agente novo fica em modo de teste até ser validado em conversa
  real pelo responsável.
