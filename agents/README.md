# Agentes

Cada agente fica em `agents/<slug>/agent.json`, com:

- `name`, `job` e `instructions`
- `autonomy`: padrão `act` (pede aprovação em ações sensíveis)
- `suggestedPrompts`: sugestões de primeira mensagem

Os agentes desta pasta são escritos do zero ou adaptados de projetos MIT. Os adaptados estão listados em `NOTICE.md`, com o aviso de copyright exigido pela licença.

Cada agente pode ter `skills`: habilidades extras que ele traz junto.
