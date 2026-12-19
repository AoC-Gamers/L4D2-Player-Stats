# Uso y comandos

Las estadísticas de supervivientes se calculan por ronda. En Versus y
Scavenge también se ofrecen tablas del equipo infectado y de sesiones Tank.
Al finalizar la ronda, el plugin muestra el resumen MVP/LVP en el chat por defecto y las tablas de estadísticas en consola.

| Comando | Resultado | Modo |
|---|---|---|
| `sm_skeets` o `!skeets` | Informe de la mitad actual. | 1v1 con `sm_stats_1v1 1` |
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

## Daño al ser atrapado

`sm_stats_damage_report` vale `0` por defecto. Para sustituir `l4d2_nosey_parker.smx`, retira su carga y añade `confogl_addcvar sm_stats_damage_report 1` en el perfil. Instala ambos plugins 1.2.0 y las traducciones de Stats. Con el seguimiento y los anuncios habilitados, el superviviente recibe en privado el daño que hizo al Hunter, Jockey, Charger o Smoker que lo atrapó. El Smoker requiere estrangulación o arrastre sostenido. Solo se anuncia daño nuevo, respetando `z_ghost_delay_min`. Si falta la API de Skills, se omite el aviso. Es independiente de `sm_stats_1v1`.

## Informe 1v1

Los modos 1v1 usan el resumen habitual por defecto. Para activar el informe en un perfil de Versus o Scavenge con `survivor_limit 1` y `z_max_player_zombies 1`, añade `confogl_addcvar sm_stats_1v1 1` al CFG individual del perfil. El informe sustituye el anuncio automático de MVP/LVP en el chat. Las tablas de consola y `!mvp` siguen disponibles. Actualiza el SMX y las traducciones juntos y retira la carga de `1v1_skeetstats.smx` para evitar duplicados.

`!skeets` muestra los totales del lado superviviente, incluso si hay un reemplazo. Usa Player Skills 1.1.0 o posterior. Stats usa `properties/hunter_pounce_kill` de `HunterSkeet` o `HunterKill` y el evento `HunterDeadstop` después de descartar duplicados. Si falta la biblioteca Player Skills, se omite la línea de skeets. Cada disparo o golpe puede acertar una vez y los perdigones se estiman por daño.

| ConVar | Inicial | Efecto |
|---|---|---|
| `sm_stats_1v1` | `0` | Activa el seguimiento de skeets, `!skeets` y el informe 1v1 en el chat. |
| `sm_skeetstat_brevity` | `32` | Suma los campos que quieras ocultar. 1 oculta la línea de bajas, 2 comunes, 4 precisión, 8 skeets y deadstops, 32 cuerpo a cuerpo y 64 daño. |
| `sm_skeetstat_counttank` | `0` | Incluye el daño a Tank en el informe. |
| `sm_skeetstat_countwitch` | `0` | Incluye el daño a Witch en el informe. |

Se respetan `sm_stats_tracking` y `sm_stats_accuracy`. La consulta manual funciona con el seguimiento activo aunque esté desactivado el anuncio automático.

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
