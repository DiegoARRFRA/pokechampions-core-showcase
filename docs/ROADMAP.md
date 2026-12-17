<p align="right"><strong>Español</strong> · <a href="ROADMAP.en.md">English</a></p>

# Estado y próximos pasos

[← Portada](../README.md) · [Funciones disponibles](FEATURES.md) · [Validación](VALIDATION.md)

**17 de diciembre de 2026.** La [evolución del producto](PROGRESS.md) llega hasta la versión local 1.0.5+59. La disponibilidad para cada dispositivo se consulta en [Google Play](https://play.google.com/store/apps/details?id=com.pokechampionscore.external).

## Integrado y comprobado localmente

- **MegaTeams M-D.** 348 propuestas con variantes A/B, guías, fichas y copias editables. Cobertura editorial en ocho idiomas y comprobaciones dirigidas en Windows.
- **Configuraciones y torneos.** Filtros de Smogon y Showdown por especie, forma y modalidad, archivos M-B y M-C y siete eventos M-D con hojas verificadas.
- **Batalla y Novedades.** Notas reutilizables desde el editor y confirmación de lectura que persiste entre sesiones.

## Límites de la evidencia

Validar una configuración y su explicación no permite predecir una tasa de victorias. En los torneos M-D faltan repartos completos de SP y la cobertura de eventos es parcial. El estudio de [rendimiento](PERFORMANCE.md) incluye Windows Release. Los [casos de noviembre](SCENARIOS.md) y el estado de las comprobaciones anteriores se conservan como referencia histórica.

## Por comprobar o resolver

| Área | Siguiente comprobación concreta |
| --- | --- |
| Android físico | Recorridos de la entrega actual, persistencia/reapertura y audio prolongado con foco externo, llamadas y Bluetooth. |
| Memoria de página | Ejecutar en Android con páginas de 16 KiB; la alineación estática ya fue revisada. |
| Datos históricos | Investigar el almacén anterior incompatible conservado; la actualización de una fixture nueva no resuelve ese caso. |
| Rendimiento | Medir arranque y escrituras en Android físico con un entorno reproducible. |
| Distribución | Ficha pública confirmada el 14/11/2026. Comprobar en Play Console los detalles de futuras entregas y su disponibilidad por dispositivo. |
| Privacidad pública | Actualizar la referencia externa a 1.0.0; la URL ya es pública y accesible. |
| Catálogos y reglas | Validar cada nueva instantánea y resolver lagunas con evidencia de Champions, conservando procedencia y estados desconocidos. |

[Resultados por plataforma](VALIDATION.md) · [Rendimiento por plataforma](PERFORMANCE.md)
