# Plano de migração EvoluFit Duo v1.2.x

## Regra principal

O ZIP novo é a base visual oficial. O EvoluFit antigo entra apenas como fonte funcional.

## v1.2.0 — Base visual oficial

- Usar o ZIP novo como base do projeto.
- Manter visual, layout, CSS e componentes principais.
- Ajustar identidade para EvoluFit Duo.
- Preparar documentação e pontos de integração.

## v1.2.1 — Supabase e perfis

- Trazer cliente Supabase.
- Trazer variáveis de ambiente.
- Trazer autenticação.
- Trazer perfis reais.
- Substituir seleção local de usuários por dados reais.

## v1.2.2 — Treinos planejados reais

- Migrar planos salvos.
- Migrar geração de plano sugerido.
- Migrar substituição de exercícios.
- Migrar regras de treino aprovadas.

## v1.2.3 — Registro pós-treino real

- Migrar registro de treino realizado.
- Migrar séries, cargas, repetições, dificuldade e observações.
- Salvar no Supabase.

## v1.2.4 — Histórico e evolução

- Migrar histórico real.
- Migrar evolução de carga.
- Migrar resumo semanal e dados agregados.

## v1.2.5 — Corpo, dieta e bioimpedância

- Migrar peso e medidas.
- Migrar bioimpedância.
- Migrar dieta, água e acompanhamento físico.

## Observação

Não migrar tudo de uma vez. Cada etapa deve ser testada antes da próxima.


## Ajuste de rota — v1.2.1

Com a aprovação provisória do visual da v1.2.0.6, a linha v1.2 passa a iniciar o **Motor Inteligente EvoluFit** em modo local antes da conexão completa com Supabase.

Ordem sugerida:

1. v1.2.1 — Motor Inteligente local inicial.
2. v1.2.2 — Refinar fórmulas e regras de recomendação.
3. v1.2.3 — Banco de conhecimento/Supabase para fórmulas, exercícios e templates.
4. v1.2.4 — Transformar recomendação em plano salvo/editável.
5. v1.2.5 — Integrar registro e histórico real.
