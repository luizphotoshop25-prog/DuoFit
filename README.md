# EvoluFit Duo v1.2.5

Base visual aprovada com início da integração Supabase progressiva.

## v1.2.5 — Supabase progressivo

Esta versão mantém o modo local funcionando, mas permite sincronizar os perfis e salvar/carregar o plano ativo da aba Treinos no Supabase.

Para ativar, consulte `SUPABASE_SETUP_1_2_5.md`.

Principais pontos:

- Supabase opcional via `.env`;
- perfis locais sincronizados em `evolufit_profiles`;
- plano ativo salvo em `evolufit_saved_plans`;
- ações de sincronização em Configurações;
- ação para aplicar e salvar o plano a partir da aba Plano;
- sem alteração visual global;
- histórico, dieta diária, bioimpedância e fotos ainda não foram migrados.

---

# EvoluFit Duo v1.2.0.6

Nova base visual oficial do EvoluFit Duo.

## v1.2.0.6

Ajuste fino de densidade e acabamento final da base visual oficial. Esta versão mantém a direção minimalista/preta/verde da v1.2.x, mas deixa a interface mais compacta, com menos espaços mortos e melhor leitura em desktop.

Principais ajustes:

- navegação superior mais baixa;
- páginas com largura e respiro mais controlados;
- cabeçalhos menos altos;
- tabelas e formulários mais densos;
- painel inicial com métricas mais bem encaixadas;
- lateral do painel menos pesada;
- fotos, perfil, dieta e configurações com menos vazio visual.

Ainda é uma base visual com dados locais temporários. A integração real com Supabase continua prevista para a linha v1.2.1.

Esta versão usa o projeto visual `duofit-seu-duo-fitness-main` como base estrutural principal, porque ele tem o layout mais limpo, plano, compacto e próximo do resultado desejado.

## Decisão da versão

- O visual novo passa a ser a referência oficial.
- O EvoluFit antigo deixa de ser base visual.
- O EvoluFit antigo será usado apenas como fonte das funcionalidades aprovadas, Supabase, regras, cálculos e dados.

## O que esta versão faz

- Mantém praticamente intacto o layout limpo do ZIP novo.
- Ajusta a identidade para EvoluFit Duo.
- Remove a dependência de fluxo por prompt externo na documentação do projeto.
- Prepara a estrutura para as próximas etapas de integração.
- Mantém os dados locais/mockados apenas como prévia visual.

## O que esta versão ainda não faz

- Ainda não conecta Supabase.
- Ainda não migra autenticação real.
- Ainda não migra planos reais salvos.
- Ainda não migra registros reais de treino.
- Ainda não migra histórico, bioimpedância, dieta ou medidas reais.

## Próxima etapa recomendada

v1.2.1 — Integração inicial com Supabase, autenticação e perfis reais.

## v1.2.0.3

Recomposição visual premium real da nova base: layout mais controlado, navegação e componentes padronizados, painel redistribuído e telas menos espalhadas. Esta versão continua sem integração Supabase e usa dados locais temporários para teste visual.

## v1.2.1 — Motor Inteligente local inicial

Esta versão adiciona a primeira aba do **Plano Inteligente**, ainda em modo local. Ela calcula uma recomendação inicial de dieta e treino a partir dos dados informados, sem gravar no Supabase.

A função serve para validar a experiência antes de transformar a recomendação em dados reais persistidos.

## v1.2.2 — Motor de treino mais inteligente

A v1.2.2 mantém o motor local do Plano Inteligente, mas adiciona uma camada inicial de recomendação de exercícios. O sistema agora considera foco muscular, nível, frequência, tempo por treino, equipamento disponível e limitações simples para montar uma sugestão de treino por dia.

Ainda é uma etapa local de validação: não grava no Supabase e não gera treino editável persistente.

## v1.2.4 — Motor de treino refinado

A v1.2.4 melhora a qualidade do treino gerado pelo Plano Inteligente: distribuição de volume, ordem de exercícios, foco muscular real, menor repetição semanal e resumo do volume gerado. A etapa continua local, sem Supabase.
