## v1.2.5 — Supabase progressivo: perfis e planos salvos

- Adicionada integração progressiva com Supabase sem quebrar o modo local.
- Criado cliente Supabase opcional: se o `.env` não estiver configurado, o app segue funcionando localmente.
- Criadas tabelas novas `evolufit_profiles` e `evolufit_saved_plans` via migration própria da v1.2.5.
- Adicionada sincronização dos perfis locais com Supabase.
- Adicionado salvamento do plano ativo da aba Treinos no Supabase.
- Adicionado carregamento do plano salvo do Supabase para a aba Treinos.
- A aba Configurações agora mostra status do Supabase, ID local do navegador e ações de sincronização.
- A aba Plano ganhou ação para aplicar o plano localmente e salvar no Supabase quando configurado.
- Mantido o visual aprovado da v1.2.4.
- Histórico, dieta diária, bioimpedância e fotos ainda continuam locais nesta etapa.

## v1.2.4 — Refinamento do motor de treino local

- Refinado o motor local de treino criado na v1.2.3.
- Melhorada a distribuição de exercícios por grupo muscular e foco semanal.
- Compostos agora tendem a aparecer antes de acessórios, isoladores e estabilidade.
- Número de exercícios passa a respeitar melhor tempo por sessão, nível e foco.
- Foco muscular ficou mais controlado: aparece em dias compatíveis sem invadir toda a semana.
- Reduzida repetição de padrões e exercícios no plano semanal.
- Adicionado resumo do volume semanal gerado na aba Plano.
- Adicionado resumo do volume ativo na aba Treinos após aplicar o plano.
- Supabase segue fora desta etapa.

## v1.2.1.2 — Acabamento final do Plano Inteligente

- Lapidação final da tela **Plano Inteligente** antes de avançar para motor de treino real.
- Renomeado o bloco **Recomendação prática** para **O que fazer agora**.
- Reforçada a revisão em 7 ou 14 dias conforme o objetivo.
- Card **Resumo do plano** ficou mais enxuto e ganhou resumo rápido de meta, proteína e foco.
- Botões preparados para próxima etapa ficaram menos chamativos e mais claramente marcados como em breve.
- **Critérios usados** virou **Base da recomendação**, com leitura mais profissional.
- Cards semanais receberam ajuste para reduzir cortes visuais de texto.
- Corrigido detalhe de duplicidade no rótulo de objetivo manter peso.
- Mantido motor local, sem Supabase, sem gravação no banco e sem alteração de rotas antigas.

## v1.2.1.1 — Refinamento do Plano Inteligente

- Lapidada a tela **Plano Inteligente** sem conectar Supabase.
- Reorganizado o formulário em grupos: objetivo, dados físicos e treino.
- Adicionado bloco **Recomendação prática** com dieta, treino e revisão.
- Melhorada a leitura dos macros, incluindo média por refeição e explicação para carboidratos altos.
- Compactados os cards da semana sugerida.
- Substituído o rótulo de prévia por **motor local**.
- Botões de salvar/gerar agora deixam claro que são ações preparadas para próxima etapa.
- Adicionado bloco **Critérios usados** com gasto, ajuste calórico, proteína/kg e treino.
- Mantidos dados locais/mockados, layout base e visual da v1.2.0.6.

## v1.2.1 — Motor Inteligente local inicial

- Criada nova tela **Plano Inteligente**.
- Adicionada primeira versão local do motor de recomendação.
- Incluídos cálculos iniciais de calorias, proteína, gordura, carboidratos e água.
- Incluída sugestão inicial de divisão de treino por frequência, nível e foco muscular.
- Incluídas explicações do raciocínio e cuidados de uso.
- Adicionada nova aba no menu superior.
- Mantido visual da v1.2.0.6.
- Não conectado Supabase nesta etapa.

# Changelog

## v1.2.0.6 — Tipografia atlética premium controlada

Base: v1.2.0.4 — Ajuste fino de densidade e acabamento final.

Esta versão corrige a tentativa tipográfica pesada da v1.2.0.5 e volta para a base visual aprovada da v1.2.0.4.

### Alterado

- Adicionada combinação tipográfica `Barlow Semi Condensed` + `Inter`.
- `Barlow Semi Condensed` aplicada de forma controlada em marca, títulos, seções e métricas.
- `Inter` mantida como fonte principal para menu, tabelas, textos, botões, campos e leitura diária.
- `font-mono-tabular` deixou de parecer terminal/planilha e passou a usar Inter com números tabulares.
- Métricas principais usam fonte numérica atlética sem contaminar tabelas e textos comuns.
- Reduzido excesso de `letter-spacing` em labels, cabeçalhos, chips e textos auxiliares.
- Ajustados pesos de títulos, seções, botões, labels e tabelas para aparência mais premium.
- Removida a sensação de título inchado/borrachudo, preservando força visual.

### Mantido

- Layout e densidade da v1.2.0.4.
- Dados locais/mockados da base visual.
- Sem Supabase/back-end real nesta etapa.
- Sem alteração de lógica, rotas, cálculos ou funcionalidades.

## v1.2.0.4 — Ajuste fino de densidade e acabamento final

- Compactou a densidade vertical da interface sem voltar ao visual antigo em blocos.
- Reduziu altura de navegação, cabeçalhos, seções, cards laterais, linhas de tabela, campos, botões e chips.
- Corrigiu o painel inicial para deixar as métricas do topo em uma leitura mais horizontal e menos alta.
- Deixou a lateral do painel mais leve, com painéis por linha em vez de cards empilhados pesados.
- Refinou agenda semanal, treinos planejados, registro pós-treino, fotos, dieta, perfil e configurações.
- Reorganizou Configurações em duas colunas para reduzir vazio e aparência de protótipo.
- Mantém dados locais/mockados; Supabase e backend real ainda não foram migrados.

## v1.2.0.3 — Recomposição visual premium real

- Recompôs o shell visual para reduzir excesso de largura e melhorar a sensação de produto final.
- Padronizou navegação, cabeçalhos, seções, botões, campos, chips, métricas e tabelas.
- Reorganizou o painel inicial em coluna principal e lateral com melhor equilíbrio.
- Ajustou Treinos, Registro, Biblioteca, Perfil, Dieta e Fotos para a nova base visual.
- Manteve a etapa visual, sem Supabase, backend real ou migração funcional.

## v1.2.0 — Nova base visual oficial

- Iniciada a linha v1.2.x usando o ZIP novo como base visual e estrutural principal.
- Mantido o visual limpo, plano e compacto do novo projeto.
- Projeto renomeado para EvoluFit Duo.
- Criado plano de migração para trazer Supabase e funcionalidades reais do EvoluFit antigo em etapas.
- Criado `.env.example` para a futura integração com Supabase.
- Alterada a chave de armazenamento local para evitar conflito com o protótipo original.

## v1.2.2 — Motor de treino mais inteligente

- Evoluiu o Plano Inteligente local para sugerir exercícios reais por dia de treino.
- Adicionou biblioteca interna de exercícios com grupo muscular, equipamento, padrão de movimento, nível, substituições e alertas por limitação.
- Criou filtros por equipamento: academia completa, máquinas + halteres e equipamento limitado.
- Criou filtros simples por limitação informada: ombro, joelho, lombar/coluna, punho e cotovelo.
- Adicionou volume semanal por grupo muscular, com destaque para músculo de foco.
- Incluiu séries, repetições, descanso, método e justificativa para cada exercício sugerido.
- Adicionou a seção “Exercícios sugeridos” na tela Plano Inteligente.
- Mantém o motor local, sem Supabase, salvamento no banco ou geração de treino editável.
