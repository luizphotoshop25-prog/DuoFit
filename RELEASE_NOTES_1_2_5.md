# EvoluFit Duo v1.2.5 — Supabase progressivo

Esta versão inicia a persistência real da nova base v1.2.x, sem abandonar a segurança do modo local.

## Entregue

- Cliente Supabase opcional em `src/integrations/supabase/client.ts`.
- Sincronização local/remota em `src/lib/duofit/supabase-sync.ts`.
- Migration própria da v1.2.5 para `evolufit_profiles` e `evolufit_saved_plans`.
- Nova seção **Supabase e planos salvos** em Configurações.
- Botões para sincronizar perfis, salvar plano ativo e carregar plano salvo.
- Ação na aba Plano para aplicar a prévia e salvar no Supabase quando configurado.
- Documentação de configuração em `SUPABASE_SETUP_1_2_5.md`.

## Mantido

- Visual aprovado da v1.2.4.
- Motor local do Plano Inteligente.
- Aplicação do plano na aba Treinos via estado/localStorage.
- Uso normal sem Supabase configurado.

## Ainda não incluído

- Login obrigatório por e-mail.
- Salvamento remoto do histórico de treinos realizados.
- Salvamento remoto de dieta diária, bioimpedância, medidas ou fotos.

## Testes feitos

- `npx tsc --noEmit` aprovado.
- `npm run build` aprovado.
- `npm run lint` sem erros, mantendo apenas os 6 avisos herdados dos componentes UI.
