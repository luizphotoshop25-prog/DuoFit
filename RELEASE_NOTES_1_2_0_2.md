# EvoluFit Duo v1.2.0.2 — Reestruturação visual real da base nova

Esta versão corrige a etapa anterior, que havia ficado visualmente sutil demais. A v1.2.0.2 faz uma intervenção perceptível na casca visual da nova base, mantendo a proposta plana, escura e sem blocos pesados.

## O que mudou

- A largura útil do sistema foi ampliada para reduzir o excesso de vazio lateral em telas grandes.
- O topo foi refinado com navegação em pílulas discretas e estado ativo mais claro.
- Os cabeçalhos de página ganharam marca lateral fina em acento, melhorando hierarquia sem criar cards.
- Componentes compartilhados foram reajustados: botões, inputs, selects, chips, seções e PageHeader.
- O painel principal foi redistribuído para aproveitar melhor a tela.
- A tela de treinos ganhou agenda semanal com superfície sutil e leitura mais clara.
- A biblioteca ganhou área de filtro mais organizada e detalhe lateral mais maduro.
- O registro pós-treino ganhou área superior e barra de ação mais definida.
- O CSS global recebeu ajustes reais de densidade, contraste, tabelas, foco, fundo e letter-spacing.

## O que não mudou

- Não houve integração com Supabase nesta etapa.
- Não houve migração de backend real.
- Não foram alteradas regras de treino, cálculos ou modelo funcional.
- Os dados seguem locais/temporários, como na v1.2.0.

## Validação

- `npm run build` executado com sucesso.
- `npm run lint` executado: sem erros; restam apenas avisos herdados dos componentes shadcn sobre Fast Refresh.
