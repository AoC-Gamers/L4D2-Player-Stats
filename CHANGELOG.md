# Changelog

## Unreleased

### Añadido

- Player Stats 1.2.0 integra el informe privado de daño de Nosey Parker en cuatro idiomas. Se activa con `sm_stats_damage_report 1` y requiere Player Skills 1.2.0 o posterior.
- Player Stats 1.1.0 integra el informe 1v1 de SkeetStats, `!skeets`, las tres ConVars `sm_skeetstat_*` y los textos en cuatro idiomas con el prefijo común `[Stats]`. Cada perfil 1v1 puede activar el informe con `confogl_addcvar sm_stats_1v1 1`. Sustituye el resumen automático en el chat y conserva las tablas de consola y la consulta manual. Está desactivado por defecto.
- Los skeets y deadstops del informe 1v1 proceden de la API de Player Skills 1.1.0. Se elimina el detector local y su temporizador de aterrizaje.

- El código propio de lechuga se ofrece bajo GPL-3.0-only. El ZIP incluye el texto de la licencia y los avisos de terceros.

### Desarrollo

- Se retiró la copia local del catálogo de eventos de L4D2.

- En Linux local, `make deps-smx` reutiliza una caché compartida de paquetes de SourceMod.

- El ZIP instalable se valida mediante Make y excluye los diagnósticos y los manifiestos del build.
