# EvoluFit Duo v1.2.4 — Refinamento do motor de treino local

Esta versão parte da v1.2.3 aprovada e melhora a qualidade do treino gerado pelo Plano Inteligente, ainda sem Supabase.

## O que mudou

- Melhor distribuição de exercícios por grupo muscular dentro de cada treino.
- Ordem mais coerente: compostos primeiro, acessórios/isoladores depois e estabilidade no final.
- Ajuste do número de exercícios conforme tempo disponível, nível e foco muscular.
- Foco muscular mais real: o músculo priorizado aparece em dias compatíveis, sem contaminar todos os treinos da semana.
- Menos repetição de padrões de movimento e exercícios durante a semana.
- Substituições continuam locais, mas agora respeitam melhor padrão, grupo, equipamento e limitações.
- Nova leitura visual de **Resumo do volume semanal gerado** na aba Plano.
- A aba Treinos agora mostra um resumo do volume ativo quando o plano é aplicado.

## O que não mudou

- Não conecta Supabase.
- Não altera autenticação, banco, rotas globais ou paleta visual.
- Não muda a lógica de dieta.
- Não remove a prévia editável criada na v1.2.3.

## Como testar

1. Abrir a aba Plano.
2. Alterar foco muscular, frequência, nível, tempo e equipamento.
3. Conferir se a prévia muda com exercícios coerentes.
4. Testar foco em Peito, Costas, Pernas, Glúteo, Braços e Geral.
5. Digitar limitações como `ombro`, `joelho`, `lombar` ou `cotovelo`.
6. Substituir, editar e remover exercícios.
7. Clicar em **Aplicar na aba Treinos**.
8. Conferir a agenda e o resumo de volume na aba Treinos.
