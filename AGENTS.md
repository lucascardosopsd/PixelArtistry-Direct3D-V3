# Instruções para agentes

## Modelo dos subagentes Codex (regra inviolável do autor, 2026-12-05)

- Todo subagente Codex sobe com o modelo `gpt-6-luna` no esforço `max`. Passe sempre o modelo e o esforço na chamada: `codex exec -m gpt-6-luna -c model_reasoning_effort="max" ...`.
- Nunca dependa do modelo padrão do `~/.codex/config.toml`.
- Use outro modelo só quando o autor pedir de forma explícita naquela tarefa.
