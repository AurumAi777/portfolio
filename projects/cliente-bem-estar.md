# Presença digital e operação para um negócio de bem-estar

**Tipo:** estudo de caso · **Contexto:** solução para cliente de pequeno porte (nome não divulgado), projeto da Aurum

## Problema
Um pequeno negócio de bem-estar atende dois públicos, empresas e clientes particulares. Ele precisava de presença online para cada público, de um jeito mais rápido de montar orçamentos e propostas e de material para divulgar os serviços.

## Solução
- Site com uma página para empresas e outra para clientes particulares, com seções de serviços, dúvidas frequentes e contato.
- Calculadora de orçamento pensada para o celular. Ela reúne os dados do atendimento, calcula o valor a partir de uma régua de custos salva no próprio aparelho, mostra a prévia da proposta e gera o PDF no navegador. Também copia um resumo pronto para enviar por mensagem.
- Peças de divulgação em séries temáticas, com QR code para contato. Um gerador monta, a partir de uma única fonte de textos, o painel de publicação, o catálogo das peças e o guia de postagem.
- Scripts de apoio em Python para organizar dados exportados de agenda e de contatos, com diagnósticos que mostram só contagens, nunca o conteúdo.
- Prévia com acesso restrito, para o cliente aprovar antes da publicação.

## Tecnologias
HTML, CSS e JavaScript sem framework, geração de PDF no navegador, Python (leitura de calendário ICS, planilhas e apresentações) e publicação estática.

## Meu papel
Participação no desenvolvimento, em projeto da Aurum.

## Resultado qualitativo
O site está em prévia com acesso restrito, a calculadora gera a proposta em PDF, e as peças de divulgação estão organizadas em séries temáticas, com catálogo e guia de publicação.

## Aprendizados
- Validar a prévia com o cliente antes de publicar evita retrabalho.
- Gerar painel, catálogo e guia a partir de uma única fonte de textos evita versões divergentes do mesmo material.
- Ferramentas que lidam com dados de clientes ficam mais seguras quando os diagnósticos mostram só contagens, sem expor o conteúdo.
