# Arquitetura

## Componentes
- **Canal** — WhatsApp Business / Instagram Direct.
- **Orquestrador do fluxo** — árvore de qualificação + IA generativa só onde há variação real de linguagem.
- **Base de conhecimento** — perguntas frequentes, políticas e catálogo, versionados.
- **CRM/planilha** — registro de lead, origem, classificação e próximo passo.
- **Handoff humano** — transferência com resumo, sem o cliente repetir tudo.

## Guardrails
- Limite de mensagens e de custo por conversa; alerta ao atingir teto.
- Detecção de loop: mesma intenção repetida transfere para humano.
- Respostas fora da base de conhecimento não são inventadas: o bot diz que vai confirmar.
- Logs revisáveis e dados pessoais mínimos (LGPD), com retenção definida.

## Métricas semanais
Tempo de primeira resposta · conversas qualificadas · quentes atendidos no prazo · conversão por origem · custo por lead qualificado.
