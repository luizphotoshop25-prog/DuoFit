# EvoluFit Duo v1.2.5 — Configuração Supabase

Esta versão adiciona uma sincronização progressiva com Supabase sem quebrar o modo local.

## O que esta etapa salva

- Perfis locais do EvoluFit em `evolufit_profiles`.
- Plano ativo da aba Treinos em `evolufit_saved_plans`.
- O plano é salvo como JSON para preservar a estrutura atual do motor local.

## O que ainda não salva nesta etapa

- Histórico de treino realizado.
- Dieta diária.
- Bioimpedância.
- Fotos.
- Autenticação com conta/e-mail obrigatória.

Esses itens ficam para as próximas etapas.

## Como ativar

1. Rode a migration:

```sql
supabase/migrations/20260612172500_v1_2_5_evolufit_profiles_and_saved_plans.sql
```

2. Crie ou edite o arquivo `.env` na raiz do projeto:

```env
VITE_SUPABASE_URL=https://SEU_PROJETO.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=SUA_CHAVE_PUBLICA
```

3. Instale as dependências e abra o app:

```bash
npm install
npm run dev
```

4. Entre em **Configurações > Supabase e planos salvos**.

5. Clique em:

- **Sincronizar perfis**;
- **Salvar plano ativo**;
- **Carregar plano salvo**, se quiser recuperar do banco.

## Observação de segurança

Esta etapa usa políticas abertas para facilitar o uso pessoal/local e manter compatibilidade com o modo sem login.
Na etapa futura de autenticação real, as policies devem ser endurecidas por usuário autenticado.
