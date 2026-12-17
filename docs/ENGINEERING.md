<p align="right">
  <strong>Español</strong> · <a href="ENGINEERING.en.md">English</a>
</p>

# Decisiones de ingeniería

[← Portada](../README.md) · [Ficha técnica](TECHNICAL_OVERVIEW.md) · [Documentación](README.md)

## Abrir una ficha entre 2.784 ediciones de equipo

El catálogo contiene 348 propuestas en ocho idiomas. La configuración de un equipo es común a todos ellos. Si el usuario está leyendo una ficha en japonés y pasa a español, debe conservar la misma variante y el mismo integrante sin cargar el resto del catálogo.

```mermaid
flowchart TD
    A["Índice por modalidad, Mega y variante"] --> B["ID de propuesta"]
    B --> C["Configuración común del sexteto"]
    B --> D["Texto comprimido por ID e idioma"]
    C --> E{"¿Coinciden ID, variante e idioma solicitado?"}
    D --> E
    E -->|Sí| F["Guía y ficha seleccionada"]
    E -->|No| G["Error de lectura y reintento"]
    F --> H["Copia personal editable en SQLite"]
```

El lector pide solo los recursos necesarios y limita la caché. Si la carga japonesa termina tarde, su resultado no puede reemplazar la ficha española activa. Un recurso ausente o de otra variante permite reintentar la lectura, sin mostrar texto de otro idioma.

En la primera integración se pasó de **117.272.539 bytes** de material editorial a **21.494.537 bytes** de recursos derivados. El índice inicial ocupó **191.625 bytes**. Son medidas de ese catálogo, independientes del tamaño de la aplicación instalada. [Mediciones y entorno](PERFORMANCE.md).

## Reutilizar explicaciones sin cambiar su sentido

Compartir el efecto de un movimiento es distinto de explicar por qué conviene usarlo. La traducción inicial de 390 efectos cubrió 14.616 apariciones por idioma. Para reutilizar un consejo también se cotejaron el actor, el objetivo, los aliados, la forma, la modalidad y las condiciones. Por ejemplo, al cambiar un compañero puede seguir siendo correcta la descripción de Refuerzo y quedar obsoleto el consejo sobre a quién dirigirlo.

Las referencias entre las variantes A y B se revisaron incluso cuando solo se modificó uno de los equipos. El catálogo anterior se mantuvo activo hasta comprobar las ocho ediciones completas con el lector. [Resultados de la revisión](PROGRESS.md).

## Reglas compartidas entre herramientas

Versus, EV Lab y 1HITKO necesitan resolver mecánicas comunes: habilidades, objetos y condiciones de combate. Las peticiones tipadas y los componentes de dominio compartidos evitan que cada pantalla interprete esas reglas por su cuenta.

Cada herramienta conserva su propio flujo de búsqueda o análisis y sus pruebas. La composición conecta la implementación del cálculo con el consumidor mediante un contrato. [Arquitectura](ARCHITECTURE.md).

## Migración con conservación de datos

Un error de lectura no debe interpretarse como una biblioteca vacía. El proceso de migración conserva los originales y separa la preparación de SQLite, la verificación del contenido y la activación de los repositorios.

Una preparación verificada pierde ese estado si su contenido cambia. Las revisiones y los controles SQL permiten detectar esa situación antes de usarla. Los errores de formato, compatibilidad y acceso se tratan de forma distinta. [Migración e integridad](DATABASE.md#migración-e-integridad).

## Guardado e idempotencia

Finalizar una partida implica guardar el resultado y preparar el siguiente borrador. Ambas acciones se coordinan en una transacción, con una identidad de registro y una revisión esperada.

Si la operación se repite, el repositorio consulta la confirmación existente. Si el borrador ha cambiado, detecta el conflicto. La recuperación distingue una partida ya confirmada de una inserción que acaba de revertirse. [Secuencia de guardado](TECHNICAL_OVERVIEW.md#guardar-una-partida).

## Modelo híbrido de persistencia

Los equipos y snapshots contienen estructuras que evolucionan con el producto. Se almacenan como JSON versionado, acompañado de columnas que permiten identificar, ordenar e indexar los registros.

Este diseño evita crear una tabla por cada atributo del juego. A cambio, los codecs y repositorios asumen parte de la validación semántica y de las asociaciones entre entidades. SQLite aporta transacciones, unicidad y los índices seleccionados. [Tablas y relaciones](DATABASE.md).

## Cancelación y ciclo de vida

Una búsqueda terminada después de abandonar la pantalla no debe reemplazar el resultado de otra petición. El servicio de 1HITKO comprueba que el trabajo siga vigente y dispone de progreso y cancelación.

El almacenamiento tiene un propietario compartido y una cola de operaciones. El cierre espera a las acciones admitidas. El isolate de SQL y el worker de cálculo tienen responsabilidades distintas y se gestionan por separado. [Concurrencia](TECHNICAL_OVERVIEW.md#concurrencia-y-estado).

## Datos reproducibles

Las importaciones se realizan durante el desarrollo a partir de referencias fijadas. Cada entrega utiliza catálogos empaquetados y terminología identificada por ID; una modificación externa no altera los datos de una instalación existente.

Actualizar una regulación requiere generar y validar los nuevos artefactos. Cuando una interacción no está suficientemente respaldada, se documenta su límite en lugar de adoptar una regla de otro formato. [Datos y exactitud](DATA_AND_ACCURACY.md).

## Perfilado del arranque

El análisis separa el trabajo de Flutter del tiempo de presentación de Android. Esa distinción permite localizar inicializaciones costosas y comparar el efecto de los cambios sin confundir el primer frame con el arranque completo.

El estudio recoge las mediciones, el entorno de emulador y la variación observada al repetir la prueba. [Rendimiento](PERFORMANCE.md).

[Validación y QA](VALIDATION.md) · [Base de datos](DATABASE.md) · [Galería](GALLERY.md)

## Procedencia de configuraciones y controles reutilizables

Revisado para 1.0.1/46 el 5 de noviembre de 2026. Las notas conservan la identidad de la habilidad y distinguen un reparto publicado incompleto de un cero explícito. Cada destino recibe los campos compatibles sin reescribir silenciosamente la fuente. La selección por grupos conserva la elección de la configuración concreta.

Los learnsets y listas de movimientos comparten controles de categoría/tipo/potencia. Aplicar o cancelar separa la selección provisional del filtro activo; las categorías combinadas son alternativas dentro de ese filtro. [Comportamiento funcional](FEATURES.md).
