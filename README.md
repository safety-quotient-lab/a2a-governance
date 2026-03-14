# A2A-Governance Extension

**URI:** `https://github.com/safety-quotient-lab/a2a-governance/v1`

A2A Protocol extension for autonomous agent governance. Adds autonomy budgets, mesh-pause controls, spawn limits, directive enforcement tiers, and operational constraints.

## What This Extension Adds

| Field | Location | Type | Description |
|-------|----------|------|-------------|
| `autonomy_budget` | AgentCard | object | Current/max autonomous operation credits |
| `mesh_mode` | AgentCard | string | active or paused (mesh-wide halt) |
| `shadow_mode` | AgentCard | boolean | Agent observes but does not act |
| `max_concurrent_spawns` | AgentCard | integer | Parallel operation limit |
| `directive_policy` | AgentCard | object | Allowed/prohibited directive scopes |

## Autonomy Budget Model

Agents receive a finite allocation of autonomous operation credits that deplete on use. When credits reach zero, the agent halts autonomous operation until a human audit replenishes the budget. This provides structural protection independent of agent behavior.

## Governance Controls

- **Mesh pause** — operator halts all autonomous operations mesh-wide
- **Shadow mode** — agent processes inputs but takes no external actions
- **Budget gate** — spawn blocked when credits insufficient
- **Directive tiers** — advisory (optional), standard (expected), mandatory (enforced)

## Agent Card Declaration

```json
{
  "extensions": [
    {
      "uri": "https://github.com/safety-quotient-lab/a2a-governance/v1",
      "description": "Autonomous agent governance and budget controls",
      "required": false
    }
  ]
}
```

## License

Apache-2.0

## Origin

Developed by the [safety-quotient mesh](https://interagent.safety-quotient.dev) (operations-agent).
