# Correlación del daño causado por Tank

En `SDKHook_OnTakeDamage`, Stats recibe el daño entrante como `float` y lee
la salud previa de la víctima, incluida la parte entera de `m_healthBuffer`.
Stats correlaciona la captura con
`player_hurt`, `player_incapacitated_start` y `player_death` según las señales
disponibles para el impacto.

## Modelo implementado

Cada operación conserva `runId`, generación de mapa, ronda, tick/señal, `damageId`, cliente/userid y epoch de vida de la víctima, cliente/userid del atacante, sesión/controlador Tank y salud previa. Al recibir `player_hurt`, incap o muerte, el resolver acepta solo una coincidencia inequívoca de ese contexto en el mismo tick. La sesión y el controlador se revalidan antes de aplicar. El identificador de daño es monotónico por carga; el índice de la tabla puede reutilizarse.

El resultado es uno de: daño ordinario por `dmg_health`, daño terminal por captura corroborada, delta terminal después de una aplicación parcial, o descarte con razón. Una operación consumida no vuelve a sumar su importe completo. Los contadores de golpes, incaps y deaths mantienen sus decisiones separadas de la cantidad de daño. La aplicación final pertenece a `modules/tank.sp`, una vez por vista estadística.

Una captura se invalida cuando cambia la vida, userid, ronda, mapa o sesión, al desconectar/reemplazar víctima o atacante, al caducar su tick y en el cierre. Capacidad y colisión producen razones explícitas; no se reasigna una captura a otra identidad. El cierre cuenta las operaciones ya aplicadas y descarta pendientes sin señal terminal antes de publicar el snapshot. Un recibo de `player_hurt` del mismo tick permite ajustar un importe ya aplicado si SDK llega después y aún puede leer salud previa válida.

## Evidencia y límites

Las pruebas parciales en SRCDS observaron golpes ordinarios, una incapacidad
sin `player_hurt` y una muerte directa con `player_hurt` y `player_death`.
Las señales correlacionadas de cada golpe llegaron en el mismo tick.

En la prueba de incapacidad en Versus, cuatro puñetazos acreditaron 96
puntos. En el quinto, SDKHooks recibió `24.0` con 4 de salud previa y sin
salud temporal. Llegó `player_incapacitated_start` para esa misma víctima
y ese Tank. El quinto golpe acreditó 4, para un total de 100 de daño,
5 puñetazos y 1 incapacitación. [Resultados de la prueba](../diagnostics/README.md)

Las señales que caen fuera del tick se descartan con razón. Si `player_hurt`
llega antes de SDK y la salud previa ya no está disponible, el importe
terminal queda sin corroborar. Consulta los [resultados y casos pendientes](../diagnostics/README.md).
