# Validación y diagnóstico

Las pruebas parciales en SRCDS se realizaron en Versus. La compilación y la
comparación cubren los escenarios observados y los campos indicados.

| Escenario | Resultado observado |
|---|---|
| Daño de Tank | Cuatro golpes de 24 y una incapacidad con 4 de salud previa produjeron 100 de daño, 5 puñetazos y 1 incapacidad. En una muerte directa, `player_hurt` y `player_death` resolvieron el mismo impacto de forma única. La comparación con la versión anterior se basa en sus señales y política de cantidad. |
| Observación de los hooks | `OnTakeDamageAlive` y `OnTakeDamageAlivePost` añadieron información en golpes ordinarios y muerte directa. En el golpe incapacitante se observaron `OnTakeDamage` y `player_incapacitated_start`. |
| Cierre repetido | Dos `round_end` dieron un solo `PlayerStats_OnRoundEnded`. Las lecturas posteriores del snapshot público coincidieron byte por byte. |
| ReadyUp | `OnRoundIsLive` inició la ronda una vez. La salida del saferoom posterior conservó el estado live. |
| Identidad y sustitución | El retorno de la misma cuenta al bot mantuvo su slot y acumuló disparos. Tras corregir el vínculo duplicado, el humano entrante quedó asociado solo al slot de destino. La repetición de ese caso no verificó contadores de precisión. |
| Restauración de snapshot | Se verificó la aplicación síncrona durante el forward con `Plugin_Continue` y con `Plugin_Handled`. Con veto sin aplicación manual se mantuvo el vínculo de identidad sin restaurar disparos. En la llamada tardía se restauró un disparo y un segundo uso del ID fue rechazado. |
| Integración Player-Skills | Cuatro muertes de Boomer con dos pares `BoomerKill` → `BoomerPop` en el mismo tick pasaron de 6 a 4 créditos tras corregir el duplicado entre streams. Dos `JockeySkeetMelee` sin kill genérico dieron dos créditos. |

## Pendiente en SRCDS

- Lifecycle, gates y cierres con Coop, Scavenge y Survival, y ReadyUp cargado
  tarde con el saferoom despejado. Verificar también arrojables con tracking
  y precisión desactivados.
- Tank con hittables, víctima ya incapacitada, transferencia durante un
  impacto, varios controladores o depuración desactivada.
- Player-Skills con orden inverso, otros tipos, asistencias, reenvíos y
  variaciones de tick. Cierre y lectura posterior con consumidores API y Series.
- Sustitución con slot reutilizado o con otro traspaso antes de aplicar el snapshot.

Para reproducir un caso, registra modo, versiones, ConVars efectivas,
eventos y forwards ordenados por tick. Captura el KeyValues público antes
y después y distingue los casos no ejecutados de los resultados comparables.

Consulta la [cobertura de trazas](trace.md), la [correlación de daño Tank](../architecture/tank-damage.md)
y la [API](../api/README.md).
