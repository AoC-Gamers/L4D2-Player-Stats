# Uso y comandos

Las estadísticas de supervivientes se calculan por ronda. En Versus y
Scavenge también se ofrecen tablas del equipo infectado y de sesiones Tank.
Al finalizar la ronda, el plugin imprime los totales de supervivientes y el
resumen MVP/LVP en consola.

| Comando | Resultado | Modo |
|---|---|---|
| `sm_stats_mvp` o `sm_mvp` | Resumen MVP/LVP en chat y tabla de la ronda en consola. | Todos |
| `sm_stats_rank` | Posición del jugador en daño a SI, bajas de CI y FF, con tabla global en consola. | Todos |
| `sm_stats_acc` | Tabla de precisión de la ronda actual. | Todos |
| `sm_stats_utils` | Estadísticas de arrojables. | Todos |
| `sm_stats_items` | Uso de consumibles. | Todos |
| `sm_stats_support` | Estadísticas de soporte. | Todos |
| `sm_stats_scav` | Estadísticas específicas de Scavenge. | Scavenge |
| `sm_stats_infect` | Capturas y soporte del equipo infectado. La columna `IA` agrupa bots infectados. | Versus y Scavenge |
| `sm_stats_tank` | Sesiones Tank, desglosadas por controlador. | Versus y Scavenge |
| `sm_stats_help` | Lista de comandos en consola. | Todos |

El [acompañante de Series](../series/README.md) agrega snapshots de varias
rondas por misión o mapa. Se compila por separado.

## Integración

La [API](../api/README.md) expone snapshots KeyValues, forwards y natives.
PlayerStats importa resultados agregables de PlayerSkills, que aporta la
detección y semántica de las jugadas. El contexto Versus de equipos reducidos se
expone como metadata y conserva las mismas tablas de ronda.

## Diagnóstico

`sm_stats_debug` acepta una máscara de categorías. `1` activa Core, `2` Event,
`4` Detect, `8` API y `16` Announce. Usa `31` para todas las categorías.
Consulta la [cobertura de trazas](../diagnostics/trace.md) y el
[probe de API](../../addons/sourcemod/scripting/l4d2_player_stats_api.sp) para
revisar los payloads finalizados de ronda y jugador.
