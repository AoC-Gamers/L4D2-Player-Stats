# L4D2-Player-Stats Architecture

Este documento describe las reglas técnicas estables del core de `L4D2-Player-Stats`.

Su foco es:

- lifecycle
- identidad
- persistencia
- fuentes de tracking
- integración con otros plugins

## Organización interna del core

El artefacto sigue siendo un único `l4d2_player_stats.smx`. `l4d2_player_stats.sp` define los callbacks propios que reciben llamadas externas y delega a entradas internas sin cambiar sus firmas públicas.

| Directorio o archivo | Responsabilidad |
|---|---|
| `inputs/` | Lee eventos, forwards, comandos y natives; transforma payloads externos en datos locales. El adaptador de Player-Skills libera sus `KeyValues` antes de llamar al módulo. |
| `types/` | Define observaciones, resultados y razones de descarte para rutas tipadas. |
| `damage/` | Resuelve la autoridad y la base numérica de Witch y daño ordinario migrado. |
| `modules/` | Escribe métricas de combate, precisión, infectados, survivability/soporte, utilidad, Scavenge, sesiones Tank y consecuencias de Skills. |
| `runtime/` | Mantiene contexto de modo, bindings, sustituciones y ciclo de vida de ronda. |
| `queries.sp` | Calcula filtros, rankings y colecciones de lectura usados por API y presentación. |
| `trace.sp` | Conserva `Stats_Debug` y agrega contexto local para las rutas cubiertas en [traza](../diagnostics/trace.md). |
| `api/` y `presentation/announce.sp` | Serializan el contrato público, emiten forwards y presentan resultados. La presentación conserva junto su formato de chat y consola porque ambos comparten helpers. |

La sesión Tank atacante y su correlación terminal están integradas; el cierre de ronda liquida o descarta operaciones pendientes antes de congelar el snapshot. El smoke local verificó una parte de los casos Tank, el cierre duplicado de `round_end` y rutas de sustitución síncrona y tardía. Esto no cubre toda la matriz ni establece equivalencia operativa completa. El detalle vigente de implementación, evidencia y casos pendientes está en el [plan](../diagnostics/README.md), la [traza](../diagnostics/trace.md) y el [registro de smoke](../diagnostics/README.md).

## Round Model

El core distingue dos estados:

- `round active`
- `round live`

Durante la finalización existe además una fase interna `closing`: corta nuevas
escrituras ordinarias antes de emitir `PlayerStats_OnRoundEnded` y mostrar el
resultado. Una reentrada que cambie o reinicie el snapshot impide que el
presentador anuncie datos de la ronda nueva como si fueran los de la cerrada.
Antes de congelar el snapshot, el cierre llama al finalizador de
operaciones Tank de esa ronda y generación de mapa. Este finalizador conserva
las operaciones ya aplicadas y descarta con razón las que no tienen evidencia
terminal suficiente o contexto vigente; no infiere ni añade daño. El orden y
las rutas de reentrada se describen en el [ciclo de cierre](round-close.md).

### round active

La ronda existe a nivel técnico y el core puede:

- resetear estructuras
- inicializar snapshot
- refrescar contexto de modo

Todavía no implica contar estadísticas.

### round live

La ronda ya empezó de verdad para efectos de stats.

Desde este punto el core puede contar:

- daño
- kills
- FF
- soporte
- consumibles
- arrojables
- pressure infected

## Live Signals

La entrada efectiva a `live` se determina así:

1. `OnRoundIsLive()` cuando la biblioteca `readyup` está presente.
2. `L4D_OnFirstSurvivorLeftSafeArea_Post` como autoridad cuando `readyup` no está presente.

Con `readyup` presente, una consulta que encuentre el saferoom despejado no
sustituye su señal. La ruta de carga tardía y el caso de inicialización con el
saferoom ya despejado aún requieren smoke específico; véase el [registro
operativo](../diagnostics/README.md).

La regla es única:

- antes de live, no contar
- después de live, contar

## Lifecycle Scope By Mode

El scope de serie natural depende del modo:

- `Coop` -> ronda o intento del capítulo
- `Survival` -> run
- `Versus` -> mitad survivor
- `Scavenge` -> mitad survivor

En competitivo no se mezclan ambos lados en un mismo snapshot histórico survivor.

## Identity Model

La identidad persistente se resuelve así:

### Humanos

- `accountId` como clave principal
- `auth` como respaldo

### Bots survivor

Los bots survivor se modelan por continuidad del slot o personaje, no como cuenta.

### Bots infected

Los bots infected no se sostienen como columnas persistentes individuales.

Cuando hace falta mostrarlos:

- se agregan en una sola columna `IA`

## Replace Model

Eventos base:

- `player_bot_replace`
- `bot_player_replace`

La política actual es:

- si vuelve el mismo jugador persistente, el flujo continúa
- si entra otro jugador distinto, se snapshottea al saliente y el slot live se limpia
- el snapshot del saliente queda disponible de forma transitoria para rehidratación

Notas de implementación:

- buffer circular de `16`
- clave `accountid:timestamp`
- un hook público para interceptar la sustitución
- una vía pública para reaplicar manualmente el snapshot al slot

Si un consumidor bloquea la rehidratación automática:

- el slot queda limpio hasta que otro plugin decida reaplicarlo

## Tracking Sources

Cada contador tiene una regla para identificar el hecho, atribuirlo a sus
participantes y elegir el valor que se acumula. Las fuentes se complementan
cuando describen etapas distintas o cuando una de ellas aporta un campo que
falta en las demás. Varias señales del mismo golpe pueden corroborarlo y dar
lugar a un único crédito en ese contador.

| Estadística | Señal que escribe el contador | Información complementaria |
|---|---|---|
| Agarre de Smoker, pounce de Hunter y monta de Jockey | `tongue_grab`, `lunge_pounce` y `jockey_ride` confirman el contacto. | Se resuelven los userids y se comprueba la clase del atacante. Un `*_Post` del método también puede ocurrir cuando el motor rechaza el intento. |
| Víctimas de vómito directo del Boomer | `L4D_OnVomitedUpon_Post` aporta víctima, atacante y si fue explosión. | La clase del atacante y el indicador de explosión delimitan este contador. `player_now_it.by_boomer` distingue la bilis del Boomer de la de un frasco en el contador de recursos. |
| Incapacitación del superviviente | `L4D_OnIncapacitated_Post` aporta víctima y atacante para la ficha del superviviente. | `player_incapacitated_start` aporta el nombre del arma a la sesión del Tank en competitivo. Contabiliza la acción del controlador en esa sesión. |
| Daño y precisión | `player_hurt` e `infected_hurt` aportan la cantidad observada y el tipo de daño. | `weapon_fire` resuelve el arma en las condiciones indicadas abajo. |
| Habilidades importadas | Los forwards públicos de Player Skills incorporan la jugada clasificada. | Un pounce que califica como habilidad sigue aportando un solo contacto a la estadística básica del Hunter. |

Los eventos de muerte, curación, rescate y consumibles alimentan sus respectivos contadores. El ciclo de ronda combina señales de modo y los forwards de Left4DHooks descritos en la [guía de lifecycle](../lifecycle/README.md).

### Qué daño se contabiliza

| Caso | Importe que usa Stats | Qué aportan las otras fuentes |
|---|---|---|
| Daño ordinario a un jugador | `player_hurt.dmg_health`, entero declarado por el evento. | El arma y la máscara de daño permiten clasificar el impacto. Una traza de SDKHooks puede mostrar el importe de la llamada antes de que el motor emita el evento. |
| Daño a la Witch | `infected_hurt.amount`, tras comprobar que la entidad víctima es una Witch. | El userid identifica al atacante y `type` aporta la máscara de daño para decidir si el impacto entra también en precisión. |
| Golpe terminal de un Tank en competitivo | La sesión usa la salud previa de la víctima cuando una captura de SDKHooks y la señal terminal identifican inequívocamente el golpe. | En `SDKHook_OnTakeDamage`, Stats lee el daño entrante y toma una muestra de salud. `player_hurt`, `player_incapacitated_start` o `player_death` permiten resolver la operación. Una señal posterior del mismo golpe solo puede completar el importe pendiente. |

En una traza local de Versus, un disparo de pistola llegó a
`SDKHook_OnTakeDamage` con `138.87`. La sonda registró `138.00` en
`OnTakeDamageAlive`, y el evento `player_hurt` declaró `dmg_health=138`.
La salud pasó de 250 a 112. Para esa estadística corresponden los 138 del
evento. El decimal de la primera llamada permite estudiar el procesamiento
del disparo. Otros impactos, como el que incapacita con 4 de salud, requieren
una regla distinta. [Correlación del daño del Tank](tank-damage.md) · [Diagnóstico y trazas](../diagnostics/README.md)

**SDKHooks y SDKTools cumplen funciones distintas.** SDKHooks instala los
callbacks de daño. El parámetro `damage` es un `float` de la llamada y la
pérdida efectiva de salud requiere comparar estados compatibles. SDKTools
ofrece consultas de trazas y reglas del juego. Por ejemplo, Stats usa
`GameRules_GetProp` para leer la ronda y la meta de objetos de Scavenge.
Estos datos describen el contexto de la partida y carecen de un importe de
daño que se pueda acumular. [Entrada de SDKHooks](../../addons/sourcemod/scripting/l4d2_player_stats/inputs/sdkhooks.sp) · [Contexto de ronda](../../addons/sourcemod/scripting/l4d2_player_stats/runtime/rounds.sp) · [GameRules_GetProp](https://sm.alliedmods.net/new-api/sdktools_gamerules/GameRules_GetProp)

### Atribución de precisión

`player_hurt` aporta el daño de salud, el tipo de daño y el nombre del arma.
`infected_hurt` identifica a la Witch por índice de entidad y al atacante
por userid. Su cantidad es `amount` y su máscara de daño es `type`. Estos
campos se contrastaron con `resource/modevents.res` del build de Steam
26770911. [Emisión de daño a la Witch](https://github.com/3kh0/left-4-dead-2/blob/8def7b6f1a3c237c2d22f905ab73b24dc34b4b47/game/server/terror/zombiebot/witch/witchbody.cpp#L84-L111)

Para acreditar un impacto de precisión se requiere daño de bala o perdigón.
Cuando falta el nombre del arma, se utiliza el disparo registrado por
`weapon_fire` para ese cliente en el mismo tick. Un arma identificada pero
ajena a las familias de precisión queda fuera de sus contadores. El daño de
combate se acumula también cuando el impacto procede de fuego, melee o una
explosión. [Orden de disparo](https://github.com/3kh0/left-4-dead-2/blob/8def7b6f1a3c237c2d22f905ab73b24dc34b4b47/game/shared/terror/weapons/terrorgun.cpp#L836-L857) · [Tipos de munición](https://github.com/3kh0/left-4-dead-2/blob/8def7b6f1a3c237c2d22f905ab73b24dc34b4b47/game/shared/terror/terrorammodef.cpp#L59-L75)

## Kill Semantics

La regla oficial del core es:

- `kill` = último golpe válido
- `damage` = contribución total

`PlayerStats` no redefine una kill por mérito de daño acumulado.

La semántica especial de skills vive fuera de este plugin.

## Integration Rule

La regla del stack queda así:

- `PlayerStats` acumula hechos genéricos y continuos
- `PlayerSkills` detecta skills y sesiones semánticas complejas

`PlayerStats` ya consume skills agregables, pero no intenta replicar trackers complejos de bosses o detecciones especiales de alto nivel.

## Reduced-Team Versus Context

En `Versus`, el core detecta contexto reducido cuando:

- `survivor_limit == z_max_player_zombies`
- ambos son mayores que `0`
- existe al menos una clase SI habilitada por límites

El contexto expuesto representa solo la topología del enfrentamiento:

- `Versus1v1`
- `Versus2v2`
- `Versus3v3`
- `Versus4v4`
- `CustomTeamVersus`

Las reglas del pool SI quedan separadas en:

- `siPoolMask`
- `enabledSiClassCount`

Eso permite que un modo competitivo defina su propia semántica sin convertirla en categorías cerradas del core.

## Referencias

- [Cierre de rondas](round-close.md)
- [Sustitución](substitution.md)
- [Correlación de daño Tank](tank-damage.md)
