# Release Notes — EvoluFit Duo v1.2.0.4

## Ajuste fino de densidade e acabamento final

Esta versão trabalha em cima da v1.2.0.3 e faz uma lapidação mais perceptível de densidade, espaçamento e acabamento visual.

## O que mudou

- Shell principal mais compacto.
- Navegação superior reduzida e mais discreta.
- Cabeçalhos com menor altura e hierarquia mais limpa.
- Seções com menos margem vertical.
- Tabelas mais densas, com linhas menos altas.
- Cards laterais do painel mais leves e menos encaixotados.
- Métricas do painel mais horizontais e menos altas.
- Agenda semanal e treinos planejados com melhor aproveitamento vertical.
- Registro pós-treino com formulário superior mais compacto.
- Fotos com grid menor e placeholders menos dominantes.
- Perfil com menor espaçamento entre blocos.
- Configurações reorganizadas em duas colunas.

## O que não mudou

- Não conecta Supabase.
- Não altera autenticação.
- Não altera lógica de treino, dieta, histórico ou bioimpedância.
- Não migra dados reais.

## Validação

- TypeScript validado com `tsc --noEmit`.
- ESLint validado nos arquivos alterados.
- Build Vite não foi concluído no Linux por dependência opcional do Rolldown presente no `node_modules` do ambiente Windows.
