# Mexican Spanish Glossary

Locale: `es-MX`.

This glossary supplements `.opencode/agents/translator.md` and
`.opencode/skills/telegram-copy/SKILL.md`.

## Do Not Translate

Preserve these exactly, including casing and punctuation:

- `Quiniela-Bot`, `Telegram`, `OpenCode`, `Python`, `SQLite`, `pytest`, `Ruff`
- Commands, callback data, enum values, config keys, and environment variables
- Team and participant names supplied by users
- Numeric IDs, chat IDs, usernames, file paths, and URLs

## Preferred Terms

| English | Mexican Spanish | Notes |
| --- | --- | --- |
| quiniela | quiniela | Keep as the product term |
| group | grupo | Telegram group |
| team | equipo | |
| participant | participante | |
| group owner | propietario del grupo | |
| administrator | administrador | Never `admin` in user copy |
| registration | registro | Use consistently; avoid mixing with `inscripción` |
| register | registrarse | Button: `Registrarme` |
| assignment | asignación | Also `equipo asignado` when naming the team |
| draw | sorteo | Never `draw` or `sorteo de equipos` when context is clear |
| advance | avanzar | Outcome label: `Avanza` |
| eliminated | eliminado | Outcome label: `Eliminado` |
| winner | ganador | |
| active team | equipo activo | |
| capacity | capacidad | User copy may say `lugares disponibles` |
| open registration | abrir registro | |
| status: DRAFT | borrador | Display label only; keep the enum in code |
| status: OPEN | abierta | |
| status: ACTIVE | activa | |
| status: COMPLETED | completada | |
| status: CANCELLED | cancelada | |
| confirm | confirmar | |
| cancel | cancelar | |
| cancelled quiniela | quiniela cancelada | |
| no withdrawals | no se permiten bajas | No substitutions either |

## Guidance

- Use Mexican Spanish. Prefer `registro`, `computadora`, and `celular` over
  Peninsular equivalents.
- O-008 is unresolved. Prefer impersonal or imperative phrasing until the tone
  is chosen: `Registro abierto`, `Confirma la cancelación`,
  `No se pudo registrar`.
- Keep buttons to one to three words, verb first: `Registrarme`, `Confirmar`,
  `Cancelar`, `Ver estado`.
- Name the quiniela when a group could have more than one relevant message.
- State the result first and the next action second.
- For confirmations, name the teams involved and whether the action is final.
- For rejection, explain the cause without exposing internal identifiers.
- Use `No se permiten bajas ni sustituciones` verbatim for the no-withdrawal
  rule unless the requirement changes.
- Never add emojis or exclamation marks without owner approval.

## Avoid

| Avoid | Use instead |
| --- | --- |
| `admin` | `administrador` |
| `pool` | `quiniela` |
| `bracket` | not applicable; this is not a bracket |
| `fixture` | not applicable; there are no fixtures |
| `score` / `marcador` | not applicable; the bot does not calculate scores |
| `host` | `propietario del grupo` |
| `join` | `Registrarme` |
| `update` as a noun | `actualización` |
| literal `confirmar la acción` | name the action: `Confirmar cancelación` |

## Examples

Synthetic examples only. Keep actual copy consistent with
`docs/user-flows.md`.

- `Registro abierto. Quedan 8 lugares.`
- `Te asignamos: Equipo Azul.`
- `El sorteo terminó. Las asignaciones son definitivas.`
- `Equipo Azul avanza. Equipo Rojo queda eliminado.`
- `No se permiten bajas ni sustituciones.`
- `Solo un administrador puede confirmar esta acción.`
- `La confirmación expiró. Inicia la acción de nuevo.`
- `La quiniela ya está completa.`
