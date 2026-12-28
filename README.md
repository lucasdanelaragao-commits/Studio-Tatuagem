# Gestão Estúdio Tatuagem

Sistema de gestão para estúdios de tatuagem: agenda, clientes, orçamento, caixa, contas, dívidas, custos e indicadores.

## Estado atual
- Front-end em um único arquivo: `index.html` (sem build, abre direto no navegador).
- Cadastro e login por e-mail e senha (Supabase Auth). Cada estúdio guarda os próprios dados na própria conta.
- Tabela `public.estudio_dados` (1 linha por conta, dados em JSON) com RLS: cada usuário lê e grava só a própria linha.
- Sem conexão com o Supabase, o sistema abre em modo local com dados de exemplo.
- Nenhum dado real no repositório. A chave usada no `index.html` é a publicável (feita para ficar no navegador).
- Visual remodelado seguindo as regras da Lua (ver `docs/DESIGN.md`).

## Próximos passos
1. Publicar online (GitHub Pages ou similar).
2. Dividir os dados em tabelas (clientes, agenda, caixa) em vez de um JSON único.
3. Vários usuários por estúdio (tatuadores convidados).

## Como abrir
Abra `index.html` no navegador.
