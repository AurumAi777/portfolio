# GestorVoz (IA Balance): controle financeiro por voz

**Tipo:** estudo de caso · **Contexto:** projeto próprio · **Status:** protótipo

## Problema
Registrar receitas e despesas no dia a dia dá trabalho, e o controle acaba abandonado. A ideia é reduzir o esforço: falar, fotografar uma nota ou conversar, e deixar o sistema organizar os lançamentos.

## Solução
Aplicativo web instalável (PWA) para:
- registrar receitas e despesas por voz, incluindo corrigir ou apagar lançamentos e criar vários numa só frase;
- ler notas, comprovantes e extratos por foto;
- conversar com um agente de IA que consulta o resumo do mês e pode criar ou apagar lançamentos;
- receber pareceres de três perfis (conservador, otimista e pragmático), com um moderador, nas perguntas de decisão;
- importar movimentos bancários via Open Finance sem duplicar, exportar em CSV e receber um resumo diário pelo Telegram.

O saldo e a projeção do mês são calculados por código, e a IA interpreta e explica. A saída do modelo é validada antes de gravar.

## Tecnologias
Next.js, TypeScript, Prisma, PostgreSQL, OpenAI (Whisper e modelos de linguagem), voz sintetizada, Telegram, Open Finance e Docker.

## Meu papel
Projeto próprio: concepção, definição das regras e desenvolvimento assistido por IA.

## Resultado qualitativo
Protótipo que reúne registro por voz e imagem, agente consultor, importação bancária, resumo diário, exportação, migrações versionadas e um teste ponta a ponta das rotas principais.

## Aprendizados
- Separar o cálculo (determinístico) da linguagem (IA) mantém os números confiáveis.
- Validar a saída do modelo antes de gravar evita lançamentos errados.
- Datas faladas resolvidas por código prevalecem sobre a interpretação do modelo.
