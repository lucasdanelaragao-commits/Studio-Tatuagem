# Regras de design (Lua)

Valem para todas as telas deste sistema. Menos é mais.

## Antes de desenhar
- Qual é a UMA tarefa principal da tela? Quem usa, celular ou computador?
- Liste o que a pessoa PRECISA ver para decidir. O resto vai para "ver detalhes", outra aba ou sai.

## Princípios
1. Uma tela, um objetivo. Um botão principal; ações secundárias discretas.
2. No máximo 3 a 5 indicadores no topo. Gráfico só se responde uma pergunta.
3. Hierarquia por tamanho e peso, não por cor.
4. Espaço em branco é design. Agrupe por proximidade antes de usar caixas.
5. Celular primeiro: 1 coluna, alvos de toque de pelo menos 44px.
6. Texto curto e humano: rótulos de 1 a 3 palavras, verbos nos botões.
7. Estados previstos: vazio (com próxima ação), carregando, erro, sucesso.
8. Consistência: mesmos componentes, cores e espaçamentos em tudo.

## Padrão visual deste sistema
- Papel e tinta: fundo bege `#F5F2ED`, texto e botão principal em `#16130F`. Modo escuro segue o tema do aparelho.
- Uma só família de fonte (Inter). Verde, âmbar e vermelho só para status.
- Espaçamento em múltiplos de 8px. Raio de 8px em tudo. Sem sombras.

## Anti-padrões (proibidos)
- Roxo ou índigo e degradês roxo-azul.
- Tudo em cards com sombra; card dentro de card.
- Emojis como ícones; ícone em círculo colorido acima de cada título.
- Hero gigante com frase genérica e 3 cards iguais.
- Excesso de badges, tags, contadores e gráficos não pedidos.
- Glassmorphism, texto com gradiente, animação sem função.
- Cinza claro sobre branco.

## Anti-padrões do Lucas
- Visual futurista, colorido demais ou "robótico".
- Informação demais na mesma tela.

## Referências
- Mobbin, Page Flows, Laws of UX, Refactoring UI.
- Material Design 3, Apple Human Interface Guidelines.
- Design System gov.br e GOV.UK (formulários claros).
- Produtos para olhar: Linear, Notion, Stripe Dashboard, Nubank, Mercado Pago.
- Código: shadcn/ui, Radix UI, Tremor, Lucide, Open Props.

## Fluidez
- Um destaque por tela; o resto em segundo plano.
- Movimento curto (150 a 250 ms) e só com função.
- Resposta imediata em todo clique.
- Primeira vez guiada (onboarding); uso diário compacto.
- Datas relativas, números alinhados, vazio com próxima ação.
