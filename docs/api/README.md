# L4D2-Player-Stats API

Este documento define el contrato actual de la API pública de `L4D2-Player-Stats`.

La implementación ya existe, pero el schema sigue siendo deliberadamente austero para poder crecer sin inflar el payload base.

## Goal

La API de `PlayerStats` debe exponer snapshots agregados de ronda de forma simple.

La meta no es reproducir todo el estado interno del plugin.

La meta es entregar:

- un resumen de ronda
- una lista de jugadores persistentes del mapa actual
- sus estadísticas base ya agregadas

## Preferred Shape

La estrategia base sigue siendo:

- forward corto para marcar el momento
- `KeyValues` para volcar el snapshot completo

El contrato mínimo actual es:

```sourcepawn
forward void PlayerStats_OnRoundLive(int roundId);
forward void PlayerStats_OnRoundEnded(int roundId, StatsEndType endType, int endReason);

native bool PlayerStats_IsRoundLive();
native bool PlayerStats_IsRoundPlayerSlotValid(int roundId, int slot);
native int PlayerStats_GetCurrentModeProperty(StatsModeProperty property);
native bool PlayerStats_FillRoundKeyValues(int roundId, Handle kv);
native bool PlayerStats_FillRoundPlayerKeyValues(int roundId, int slot, Handle kv);
```

Para el flujo de sustituciones, la superficie pública intencionalmente es más chica:

```sourcepawn
forward Action PlayerStats_OnPlayerSubstituted(const char[] substitutionId, int roundId, int slot, int incomingClient);
native bool PlayerStats_ApplySubstitutionSnapshotToSlot(const char[] substitutionId, int slot, int client);
```

## Current Availability

Estos natives ya están implementados en el core actual.

La validación recomendada para consumidores externos es:

1. usar `PlayerStats_IsRoundLive()` si necesitan sincronizar una carga tardía
2. escuchar `PlayerStats_OnRoundEnded(roundId, endType, endReason)`
3. llamar `PlayerStats_FillRoundKeyValues(roundId, kv)`
4. iterar los `slot` listados
5. validar cada `slot` con `PlayerStats_IsRoundPlayerSlotValid(roundId, slot)` si hace falta
6. pedir detalle con `PlayerStats_FillRoundPlayerKeyValues(roundId, slot, kv)`

## Round Lifecycle

`PlayerStats_OnRoundLive(roundId)` marca la entrada real de la ronda a estado
`live`.

`PlayerStats_OnRoundEnded(roundId, endType, endReason)` marca el cierre del
snapshot actual o de su unidad superior.

Valores públicos de `StatsEndType`:

- `Half`
- `Round`
- `Match`

Semántica esperada por modo:

- `Coop`
  - `mission_lost` -> `Round`
  - `map_transition` -> `Round`
  - `finale_win` -> `Round`
- `Versus`
  - `L4D2_OnEndVersusModeRound_Post` -> `Half`
  - `versus_match_finished` -> `Match`
- `Scavenge`
  - `scavenge_round_halftime` -> `Half`
  - `scavenge_round_finished` -> `Half`
  - `scavenge_match_finished` -> `Match`

La lista anterior expresa la semántica esperada. En la revisión de referencia,
`versus_match_finished` puede emitir `Round` cuando todavía cierra un snapshot
activo y `Match` si este ya estaba cerrado. La refactorización conserva esa
rama hasta contrastarla en SRCDS y decidir explícitamente si se corrige.

Para debugging del contrato real existe también un probe opcional en:

- [l4d2_player_stats_api.sp](../../addons/sourcemod/scripting/l4d2_player_stats_api.sp)

Ese plugin no forma parte del artefacto principal. Solo consume la API pública y
exporta snapshots finalizados a logs.

Al cerrar una ronda, el core bloquea nuevas escrituras ordinarias antes de
emitir `PlayerStats_OnRoundEnded`. El snapshot cerrado permanece disponible
para las natives de lectura hasta el siguiente reset; no representa un
historial persistente de rondas.

## Current Rule

La API debe exponer estadísticas agregadas de `PlayerStats`.

No debe mezclar en este payload:

- sesiones completas de bosses de `PlayerSkills`
- eventos crudos de `PlayerSkills`
- tablas gigantes de debug

Tampoco debe exponer el buffer interno completo de substitution snapshots como
API de consulta genérica. Para consumidores externos, el flujo soportado es:

1. interceptar `PlayerStats_OnPlayerSubstituted(...)`
2. decidir si bloquear la rehidratación automática
3. si corresponde, reaplicar el snapshot con `PlayerStats_ApplySubstitutionSnapshotToSlot(...)`

La rehidratación identifica el snapshot mediante `substitutionId`; el core
verifica que la transición, el slot y el cliente sigan correspondiendo a la
ronda actual antes de aplicarlo. Una restauración ya consumida no vuelve a
sumarse al total. En SRCDS se observaron aplicación síncrona con
`Plugin_Continue` y `Plugin_Handled`, veto sin aplicación manual y restauración
tardía con consumo único del ID. Son casos concretos, no la matriz completa de
reentradas; véase el [smoke](../diagnostics/README.md).

## First KV Scope

La primera versión del `KeyValues` de ronda incluye solo:

- identidad mínima de la ronda
- totales agregados
- lista corta de jugadores persistentes

## Minimal Metadata

La metadata mínima de ronda es:

- `id`

Dentro del bloque `context`, el snapshot también expone metadata de lifecycle
útil para consumidores del stack, incluyendo:

- `base_mode`
- `has_bosses`
- `has_round_halves`
- `second_half`
- `series_scope`
- `round_start_signal`
- `round_end_signal`
- `restart_policy`

`has_round_halves` deja explícito que los modos `player vs player` dividen la
ronda en mitades con intercambio de bandos. En Versus y Scavenge, `second_half`
vale 0 en la primera mitad y 1 en la segunda. Stats lee la mitad del motor al
abrir la ronda, la confirma al entrar en juego y la conserva al exportar el
cierre. En los modos sin mitades vale 0.

El native `PlayerStats_GetCurrentModeProperty(...)` existe para exponer un
perfil compacto del modo actual sin obligar a leer `KeyValues`.

Las propiedades públicas actuales son:

- `BaseMode`
- `HasBosses`
- `HasRoundHalves`
- `SeriesScope`
- `EnabledSiClassCount`
- `VersusTeamSize`
- `RoundEndSignal`
- `RoundStartSignal`
- `RestartPolicy`

Valores típicos de `SeriesScope`:

- `CampaignRun`
- `VersusMatch`
- `ScavengeMatch`
- `SurvivalRuns`

`RoundStartSignal` en el contrato público representa la señal efectiva de
inicio real de ronda, es decir, cuándo `stats` considera que la ronda entra a
estado `live` para empezar a contar progreso sensible.

No expone por separado la señal técnica usada para bootstrap de snapshot.

`end_reason` en el snapshot finalizado identifica la razón concreta del cierre.

Valores relevantes actuales:

- `GenericRoundEnd`
- `VersusModeRoundEnd`
- `VersusMatchFinished`
- `ScavengeRoundHalftime`
- `ScavengeRoundFinished`
- `ScavengeMatchFinished`
- `MissionLost`
- `MapTransition`
- `FinaleWin`
- `MapEnd`
- `PluginEnd`

## Minimal Totals

La sección de totales incluye solo stats ya consolidadas y útiles para resumen:

- `si_damage`
- `tank_damage`
- `witch_damage`
- `common_kills`
- `ff`
- `deaths`
- `incaps`
- `heals_given`
- `revives_given`

No debe incluir en la primera versión:

- consumo de ítems
- arrojables usados
- stats específicas de modo

## Player Structure

El detalle completo de un jugador no vive dentro del snapshot general de ronda.

El snapshot general de ronda debe incluir solo una lista corta de jugadores persistentes para que otros plugins puedan descubrir los `slot` disponibles y luego pedir el detalle bajo demanda.

Cada jugador detallado se organiza en bloques cortos y predecibles.

La primera forma recomendada es:

- `identity`
- `combat`
- `combat_assists`
- `boss_detail`
- `survivability`
- `support`
- `items`
- `utils`
- `mode_*` opcional

## `identity`

Cada jugador persistente del snapshot detallado expone solo identidad básica:

- `userid`
- `name`
- `accountid`
- `bot`
- `team`

`team` debe quedar como `int` en la primera versión.

La idea es mantener el payload alineado con el runtime interno del plugin y evitar un mapeo extra a strings.

Si luego hace falta, se puede sumar:

- `auth`
- `character`

Pero no son obligatorios en la primera versión.

## `combat`

Este bloque incluye solo:

- `si_damage`
- `smoker_damage`
- `boomer_damage`
- `hunter_damage`
- `spitter_damage`
- `jockey_damage`
- `charger_damage`
- `tank_damage`
- `tank_hits`
- `witch_damage`
- `witch_hits`
- `common_kills`
- `smoker_kills`
- `boomer_kills`
- `hunter_kills`
- `spitter_kills`
- `jockey_kills`
- `charger_kills`
- `tank_kills`
- `witch_kills`
- `ff_given`

Notas:

- `tank_hits` y `witch_hits`
  - representan el fallback local de `stats` sin `PlayerSkills`
  - sirven para la vista compacta `dmg/hit`
- cuando `PlayerSkills` está disponible
  - el detalle enriquecido de bosses no vive en `combat`
  - vive en `boss_detail`

## `survivability`

Este bloque incluye solo:

- `deaths`
- `incaps`

## `support`

Este bloque incluye solo:

- `heals_given`
- `heals_received`
- `revives_given`
- `revives_received`

## `items`

Este bloque incluye solo:

- `pills_used`
- `adrenaline_used`
- `medkits_used`
- `defibs_used`

## `utils`

Este bloque incluye solo:

- `molotovs_thrown`
- `pipebombs_thrown`
- `vomitjars_thrown`
- `zombies_ignited`
- `players_biled`
- `tanks_biled`

## Attribution Detail

La atribución de `deaths` e `incaps` sí tiene valor en la API base.

Por eso esta primera versión incluye:

- `death_by_survivor`
- `death_by_infected_player`
- `death_by_infected_ai`
- `incap_by_survivor`
- `incap_by_infected_player`
- `incap_by_infected_ai`

## `combat_assists`

La API actual expone el detalle de asistencias survivor a kills SI no-boss
dentro de un bloque separado.

La idea es no mezclar:

- daño continuo de ronda
- último golpe acreditado
- daño acreditado como asistencia de kill

Este bloque incluye:

- `si_kill_assists`
- `si_assist_damage`
- `smoker_kill_assists`
- `boomer_kill_assists`
- `hunter_kill_assists`
- `spitter_kill_assists`
- `jockey_kill_assists`
- `charger_kill_assists`
- `smoker_assist_damage`
- `boomer_assist_damage`
- `hunter_assist_damage`
- `spitter_assist_damage`
- `jockey_assist_damage`
- `charger_assist_damage`

Regla:

- `*_kill_assists`
  - cuenta cuántas kills SI no-boss tuvo el jugador como contributor válido
    sin ser el killer principal
- `*_assist_damage`
  - usa el daño visible acreditado por:
    - `PlayerSkills kill_event.assists`
    - `PlayerSkills skill_event.assists` cuando la skill principal implica una
      muerte SI semántica
- no intenta recomputar daño local alternativo

Regla de autoridad:

- `PlayerStats` no decide localmente qué `skill_event` letal equivale a kill
- esa consecuencia viene marcada por `PlayerSkills skill_event.properties` con:
  - `implies_si_death`
  - `suppressed_kill_type_id`
  - `suppressed_kill_type`

## `boss_detail`

La API actual expone un bloque separado para el detalle enriquecido de daño a
bosses proveniente de `PlayerSkills boss_session.damage_entries`.

Este bloque incluye:

- `tank_damage`
- `tank_shots`
- `witch_damage`
- `witch_shots`

Reglas:

- `boss_detail`
  - no reemplaza `combat`
  - complementa el fallback local de `stats`
- `combat.tank_damage` / `combat.witch_damage`
  - siguen siendo útiles como snapshot base y para compatibilidad
- `boss_detail.*_shots`
  - solo existen para el camino enriquecido cuando `PlayerSkills` está cargado
- la UI actual usa:
  - sin `PlayerSkills`: `Tank/Witch = dmg/hit`
  - con `PlayerSkills`: `Tank/Witch = dmg/shots`

## `accuracy`

La API actual sí expone precisión en el snapshot detallado por jugador.

El contrato mantiene compatibilidad hacia atrás y tiene dos capas:

- campos planos por familia
- bloques agrupados por familia con detalle por arma

Los campos planos siguen siendo:

- `shotgun_shots`
- `shotgun_hits`
- `shotgun_headshots`
- `smg_rifle_shots`
- `smg_rifle_hits`
- `smg_rifle_headshots`
- `sniper_shots`
- `sniper_hits`
- `sniper_headshots`
- `pistol_shots`
- `pistol_hits`
- `pistol_headshots`

Además, el bloque `accuracy` ahora incluye:

- `shotgun`
- `smg_rifle`
- `sniper`
- `pistol`

Cada familia expone:

- `shots`
- `hits`
- `headshots`
- `details`

### `accuracy.shotgun.details`

Incluye:

- `pump`
- `auto`
- `chrome`
- `spas`

### `accuracy.smg_rifle.details`

Incluye:

- `smg`
- `silenced_smg`
- `mp5`
- `rifle`
- `ak47`
- `desert_rifle`
- `sg552`
- `m60`

### `accuracy.sniper.details`

Incluye:

- `hunting`
- `military`
- `awp`
- `scout`

### `accuracy.pistol.details`

Incluye:

- `pistol`
- `magnum`

Cada arma específica expone:

- `shots`
- `hits`
- `headshots`

## Excluded For Now

Estas categorías siguen fuera del KV detallado y del KV base:

- contadores espejo de skills semánticas de `PlayerSkills`
- pressure de infected
- snapshots de boss session
- debug state
- histórico por mapa en la API pública

Nota:

- `combat_assists` sí existe en el detalle por jugador;
- sigue fuera del snapshot mínimo general de ronda;
- no se incluye en `totals` del KV base.

## Mode Sections

La API actual no expone subsecciones `mode_*` en el contrato público.

La regla vigente es:

- el detalle por jugador usa bloques funcionales estables
- el contexto de modo vive en `round.context`
- si en el futuro aparece una sección específica por modo, deberá justificarse
  como contrato real implementado, no como reserva teórica

## Why Skills Stay Out

`PlayerStats` ya no republica un bloque `skills`.

Las razones son simples:

- sería un espejo redundante de `L4D2-Player-Skills`
- agranda el payload sin mejorar el snapshot survivor base
- la autoridad semántica de skills debe vivir en `PlayerSkills`

Regla:

- `PlayerStats`
  - consume `PlayerSkills` para enriquecer `combat`, `combat_assists` y `boss_detail`
  - no vuelve a emitir el mismo resumen semántico de skills
- si un consumidor necesita skills:
  - debe leerlas desde `L4D2-Player-Skills`

## Draft Example

```text
round
{
    "id"            "7"

    "totals"
    {
        "si_damage"         "4200"
        "tank_damage"       "1500"
        "witch_damage"      "800"
        "common_kills"      "340"
        "ff"                "120"
        "deaths"            "2"
        "incaps"            "5"
        "heals_given"       "3"
        "revives_given"     "2"
    }

    "players"
    {
        "0"
        {
            "slot"                  "0"

            "identity"
            {
                "userid"                "41"
                "name"                  "Jugador A"
                "accountid"             "123456"
                "bot"                   "0"
                "team"                  "1"
            }
        }
    }
}
```

## Player Detail Example

```text
player
{
    "slot"                  "0"

    "identity"
    {
        "userid"                "41"
        "name"                  "Jugador A"
        "accountid"             "123456"
        "bot"                   "0"
        "team"                  "1"
    }

    "combat"
    {
        "si_damage"             "1400"
        "smoker_damage"         "250"
        "boomer_damage"         "200"
        "hunter_damage"         "300"
        "spitter_damage"        "150"
        "jockey_damage"         "200"
        "charger_damage"        "300"
        "tank_damage"           "500"
        "witch_damage"          "200"
        "common_kills"          "90"
        "smoker_kills"          "1"
        "boomer_kills"          "1"
        "hunter_kills"          "2"
        "spitter_kills"         "1"
        "jockey_kills"          "1"
        "charger_kills"         "1"
        "tank_kills"            "0"
        "ff_given"              "10"
    }

    "combat_assists"
    {
        "si_kill_assists"           "3"
        "si_assist_damage"          "180"
        "smoker_kill_assists"       "1"
        "boomer_kill_assists"       "0"
        "hunter_kill_assists"       "1"
        "spitter_kill_assists"      "0"
        "jockey_kill_assists"       "0"
        "charger_kill_assists"      "1"
        "smoker_assist_damage"      "40"
        "boomer_assist_damage"      "0"
        "hunter_assist_damage"      "65"
        "spitter_assist_damage"     "0"
        "jockey_assist_damage"      "0"
        "charger_assist_damage"     "75"
    }

    "survivability"
    {
        "deaths"                    "0"
        "incaps"                    "1"
        "death_by_survivor"         "0"
        "death_by_infected_player"  "0"
        "death_by_infected_ai"      "0"
        "incap_by_survivor"         "0"
        "incap_by_infected_player"  "1"
        "incap_by_infected_ai"      "0"
    }

    "support"
    {
        "heals_given"           "1"
        "heals_received"        "0"
        "revives_given"         "1"
        "revives_received"      "0"
    }

    "items"
    {
        "pills_used"            "1"
        "adrenaline_used"       "0"
        "medkits_used"          "1"
        "defibs_used"           "0"
    }

    "utils"
    {
        "molotovs_thrown"       "1"
        "pipebombs_thrown"      "0"
        "vomitjars_thrown"      "0"
        "zombies_ignited"       "6"
        "players_biled"         "0"
        "tanks_biled"           "0"
    }

}
```

## Slot Rule

El native de detalle por jugador debe resolver por `slot`, no por `client`.

La razón es simple:

- `slot` representa la identidad persistente del mapa actual
- `client` solo representa el runtime actual

Por eso el contrato recomendado es:

- `PlayerStats_FillRoundKeyValues(roundId, kv)` para resumen general
- `PlayerStats_FillRoundPlayerKeyValues(roundId, slot, kv)` para detalle por jugador
- `PlayerStats_IsRoundPlayerSlotValid(roundId, slot)` para validación externa explícita

## Current Notes

- `team` se expone como `int`
- `userid` forma parte de `identity`
- `accountid` forma parte de `identity`
- `players_count` no forma parte del snapshot de ronda actual
- no existen bloques `mode_*` en el contrato público actual

## Open Refinements

Estos son los puntos que todavía conviene seguir refinando sobre la implementación actual:

- si `support`, `items` y `utils` conviene mantenerlos separados o condensar parte de esos datos en una vista más compacta

Consulta el [modelo de datos](data-model.md).
