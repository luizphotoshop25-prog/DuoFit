# EvoluFit Duo v1.2.3 — Gerar treino editável a partir do Plano Inteligente

## Objetivo
Transformar a aba Plano Inteligente em um motor local mais prático: além de calcular dieta e sugerir divisão, agora ela monta uma prévia editável de treino e permite aplicar a estrutura na aba Treinos.

## Implementado
- Nova seção **Prévia do treino sugerido** na aba Plano.
- Treinos montados por dia com nome, foco, grupos, exercícios, séries, repetições, descanso, método, alternativa e observações.
- Ações locais por exercício:
  - **Substituir** por alternativa compatível do mesmo grupo, respeitando equipamento, nível e limitações.
  - **Editar** nome, séries, repetições, carga sugerida, descanso e observação.
  - **Remover** exercício sem quebrar o restante do treino.
- Botão funcional **Aplicar na aba Treinos**.
- Ao aplicar, os treinos planejados são atualizados no estado local/localStorage.
- A aba Treinos passa a exibir o plano gerado pelo Plano Inteligente.
- Base local de exercícios expandida para melhorar substituições.
- Tratamento educativo de limitações como ombro, joelho, lombar/coluna, cotovelo e punho.
- Textos revisados:
  - “Critérios usados”
  - “Como o treino foi montado”
  - “Por que o sistema sugeriu isso?”
  - “Salvar prévia local · em breve”
- Botões ainda não funcionais na aba Treinos foram marcados como **em breve**.

## Mantido
- Visual escuro aprovado.
- Verde como destaque.
- Layout em duas colunas.
- Cards discretos e densidade visual atual.
- Sem conexão com Supabase.
- Sem alteração estrutural desnecessária nas demais abas.

## Testes executados
- `npm run build`: aprovado.
- `npx tsc --noEmit`: aprovado.
- `npm run lint`: sem erros; restaram apenas avisos antigos de Fast Refresh em componentes UI herdados do projeto.
