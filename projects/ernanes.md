# Ernanes: painel local de projetos com agente de IA supervisionado

**Tipo:** estudo de caso · **Contexto:** projeto próprio · **Status:** protótipo funcional

## Problema

Com vários projetos correndo em paralelo, cada um com suas pendências, tarefas e histórico de uso
de IA, faltava uma visão única do que estava pendente, bloqueado ou concluído. Também faltava um
jeito de trabalhar com um agente de IA dentro de um projeto mantendo controle sobre cada ação.

## Solução

Um painel que roda inteiro na máquina, sem login, nuvem ou banco de dados:

- **Quadro e projetos:** lê arquivos de tarefas já existentes em cada projeto, seguindo uma
  convenção simples, e mostra o status de cada um com o último commit.
- **Consumo:** mostra quanto de conversa (tokens) cada projeto consumiu nas sessões de IA.
- **Agenda:** integração com o Google Agenda.
- **Aba Agente:** conversa com um agente de IA que trabalha dentro do projeto escolhido. Cada
  leitura, busca ou comando aparece na tela, e toda ação que altera arquivo pede aprovação,
  mostrando o antes e o depois. Modelo, esforço e permissão podem ser trocados no meio da conversa.
  O modo que dispensa qualquer aprovação foi deixado de fora de propósito.
- **Gravação e anotação de reuniões.**
- **Execução da conversa em outro modelo de linguagem**, além do padrão.

## Tecnologias

Node.js, Express, React, Vite, Tailwind CSS, Claude Agent SDK, integração com Google Agenda,
testes com jsdom e lint com oxlint.

## Meu papel

Projeto próprio: concepção, definição das regras de segurança e desenvolvimento assistido por IA.

## Resultado qualitativo

Um protótipo funcional que reúne em uma tela o estado de vários projetos e permite trabalhar com um
agente de IA mantendo a revisão humana de cada alteração.

## Aprendizados

- **Ler em vez de duplicar:** o painel não tem dados próprios. Ele lê o que já existe nos projetos,
  então nunca fica desatualizado em relação a eles.
- **Limitar o escopo é uma decisão de segurança:** o agente só abre projetos dentro da pasta
  permitida, e o painel recusa qualquer outro caminho.
- **Limitações documentadas:** o painel funciona só no Windows e a agenda depende de internet, e o
  próprio README diz isso em vez de esconder.
