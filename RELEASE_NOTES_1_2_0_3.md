# EvoluFit Duo v1.2.0.3 — Recomposição visual premium real

Esta versão volta a trabalhar sobre a base visual oficial v1.2.0 e corrige a tentativa anterior de deixar o layout largo demais. O objetivo foi recompor a interface para parecer um produto desktop mais maduro, sem voltar ao modelo antigo cheio de cards.

## O que mudou

- Shell principal com largura útil mais controlada e composição centralizada.
- Navegação superior refeita com pílulas compactas, estado ativo discreto e perfil mais estável.
- Cabeçalhos de página padronizados com acento vertical, melhor hierarquia e menos ruído.
- Sistema visual global criado para `PageHeader`, `Section`, botões, campos, chips, métricas e tabelas.
- Painel inicial redistribuído com coluna principal e lateral mais equilibradas.
- Treino do dia recomposto em linhas compactas com melhor leitura.
- Treinos planejados com agenda semanal mais definida e tabelas menos espalhadas.
- Registro pós-treino com faixa superior mais clara e inputs mais confortáveis.
- Biblioteca com painel de filtros e área de detalhe mais bem delimitada.
- Perfil com métricas superiores padronizadas e resumo lateral em superfície controlada.
- Fotos com grid mais contido, evitando cards visuais exagerados.
- Textos de base temporária ajustados para não parecerem protótipo solto.

## O que não mudou

- Não houve integração Supabase nesta etapa.
- Não foram migradas funcionalidades reais do EvoluFit antigo.
- Os dados continuam locais/mockados para teste visual.
- Nenhuma regra de treino, cálculo real ou backend foi alterado.

## Validação

- TypeScript: `tsc --noEmit` executado com sucesso.
- ESLint nos arquivos alterados: executado sem erros.
- Build Vite não foi concluído no ambiente Linux porque o `node_modules` recebido contém binding opcional do Rolldown para Windows, não para Linux. Esse problema é de dependência opcional/plataforma, não do código alterado.
