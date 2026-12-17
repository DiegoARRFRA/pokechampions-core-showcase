<p align="right">
  <strong>Español</strong> · <a href="PERFORMANCE.en.md">English</a>
</p>

# Rendimiento

[← Portada](../README.md) · [Índice de documentación](README.md)

## Windows Release · 1.0.5 local

Medición de la versión instrumentada durante la revisión del parche, antes de los últimos ajustes de composición. La mediana desde el arranque hasta Inicio fue de **1,85 s**. Las aperturas se midieron por separado.

| Operación | Primera apertura | Mediana de reaperturas |
| --- | ---: | ---: |
| Actualizaciones | 26,50 ms | 26,21 ms |
| Selector de builds | 67,96 ms | 26,67 ms |
| Smogon | 26,17 ms | 25,56 ms |
| Showdown | 26,34 ms | 25,74 ms |
| Torneos | 28,16 ms | 26,63 ms |
| Editor de Batalla | 36,73 ms | 27,22 ms |

El proceso alcanzó 245,96 MiB de memoria residente y 1.023,96 MiB de memoria privada. Son métricas distintas. En las tres vueltas medidas no se observó crecimiento sostenido. La muestra es corta y corresponde a Windows.

## MegaTeams · Carga bajo demanda

En la integración inicial se tomaron 256 muestras con Mawile A de Individual y Delphox A de Dobles. Para reabrir la ficha, las medianas de diez repeticiones fueron **21,68 y 22,62 ms**, respectivamente. Al cambiar de español a japonés fueron **67,28 y 68,28 ms**. Hubo 50 lecturas lógicas y cuatro descompresiones. La instrumentación no contaba accesos físicos al disco.

Las dos propuestas se midieron en el mismo proceso, primero Mawile. Las cachés y el orden influyen en las primeras aperturas. En otra comprobación, tras ajustar naturalezas y SP, el regreso al español tardó entre 5,86 y 6,74 ms más en la mediana. Se conservan ambas observaciones con su contexto.

Los datos siguientes corresponden a otra plataforma y otra fecha.

## Caso de arranque Android

**Fecha del estudio: 24 de agosto de 2026**, anterior a 1.0.1. Revisión base: a9930d4c5406642ff5557f8a044155e0d2f6507d. APK profile en emulador Android 16/API 36 x86_64, 1080 × 2400 a 420 dpi/60 Hz, Impeller/OpenGLES; Flutter 3.44.6 y Dart 3.12.2. Renderizado acelerado del emulador con NVIDIA GTX 1070. No es una medición exclusivamente HOST ni evidencia de Android físico.

Las series anterior y primera posterior usaron 10 arranques fríos, 10 calientes y 5 tras force-stop; se excluyó una muestra force-stop inválida de la primera serie posterior. La repetición posterior obtuvo las 25 muestras válidas. Su mediana fría empeoró a **6,121 s** bajo presión de memoria/swap. No se atribuye este benchmark a 1.0.1.

La auditoría encontró inicialización nativa de audio en la ruta crítica aunque no se necesitara reproducir música. Se modificó ese recorrido para alcanzar el primer frame útil antes de iniciar el backend nativo de audio.

Primera serie comparable en emulador; P50 representa la mediana:

| Métrica | Antes P50 | Después P50 | Cambio |
| --- | ---: | ---: | ---: |
| Android en frío, `TotalTime` | 5,118 s | 3,853 s | −24,7 % |
| Arranque caliente, `WaitTime` | 206 ms | 50 ms | −75,7 % |
| Motor → primer frame | 3,692 s | 0,395 s | −89,3 % |
| Motor → árbol útil | 3,722 s | 0,442 s | −88,1 % |
| Motor → primer raster útil | 4,251 s | 1,811 s | −57,4 % |
| Mediana de frames omitidos | 196 | 57 | −70,9 % |

## Limitación importante

Estos números **no declararon resuelto universalmente el arranque Android**. Una repetición en el mismo dispositivo virtual mostró degradación de la plataforma bajo presión de memoria y swap. El arranque extremo a extremo empeoró aunque el tramo Flutter siguió mejorando sustancialmente. Presentación de plataforma y trabajo de la aplicación son métricas distintas.

## Método y cambio acotado

Se combinaron tiempos de lanzamiento Android, marcas de logcat, timeline de Flutter, snapshots de memoria/procesos y repeticiones en frío/caliente. También se comprobó si cargas costosas de catálogos o workers aparecían inesperadamente al arrancar.

```text
Recorrido simplificado del cambio histórico:
Android → Flutter → runApp → Inicio → primer frame
                           ├─ datos / preferencias: asíncronos
                           └─ audio nativo: tras activación explícita
```

Este esquema explica aquel cambio; no sustituye al contrato de arranque de versiones posteriores, incluidas las migraciones de almacenamiento.

## Qué demuestra

El trabajo controlado por la aplicación en la ruta crítica mejoró notablemente en aquella serie. El tiempo total de presentación Android siguió siendo sensible al entorno. Se publican mejora y límite juntos; no se convierte el primer frame en una promesa de arranque completo.

[Validación y QA](VALIDATION.md) · [Arquitectura](ARCHITECTURE.md)
