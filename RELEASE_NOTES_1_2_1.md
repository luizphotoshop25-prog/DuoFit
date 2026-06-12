# EvoluFit Duo v1.2.1 — Motor Inteligente local inicial

## Objetivo

Criar a primeira versão visível do Motor Inteligente EvoluFit, ainda local, para validar a ideia de recomendações antes da integração com Supabase.

## O que entrou

- Nova rota e aba: **Plano Inteligente**.
- Formulário local com objetivo, velocidade, foco muscular, nível, dados físicos, atividade, frequência, tempo de treino, equipamento, refeições e limitações.
- Cálculo inicial de dieta:
  - metabolismo basal estimado por Mifflin-St Jeor;
  - manutenção calórica por fator de atividade;
  - ajuste calórico por objetivo;
  - proteína por kg;
  - gordura por kg;
  - carboidratos por calorias restantes;
  - meta de água;
  - período sugerido de revisão.
- Sugestão inicial de treino:
  - divisão semanal conforme frequência;
  - estratégia de foco muscular;
  - volume semanal inicial;
  - regra de progressão;
  - regra de deload;
  - semana visual sugerida.
- Explicação do raciocínio da recomendação.
- Cuidados e aviso de uso educativo.

## O que não entrou ainda

- Não conecta Supabase.
- Não grava recomendação no banco.
- Não substitui treinos reais ainda.
- Não gera plano editável salvo.
- Não remove dados mockados/local preview.

## Base visual

A versão parte da v1.2.0.6, mantendo o visual e a tipografia aprovados provisoriamente.
