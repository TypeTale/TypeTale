# TypeTale · Novedades

[简体中文](../../README.md#更新日志) · [繁體中文](../zh-Hant/CHANGELOG.md) · [English](../en-US/CHANGELOG.md) · [日本語](../ja-JP/CHANGELOG.md) · [한국어](../ko-KR/CHANGELOG.md) · **Español**<br>
[Português](../pt-BR/CHANGELOG.md) · [Tiếng Việt](../vi-VN/CHANGELOG.md) · [Français](../fr-FR/CHANGELOG.md) · [Deutsch](../de-DE/CHANGELOG.md) · [Bahasa Indonesia](../id-ID/CHANGELOG.md) · [Русский](../ru-RU/CHANGELOG.md)

[Volver a TypeTale](./README.md) · [Historial completo en chino simplificado](../../README.md#更新日志)

## v9.1.103

### 1. Modelos y generación

**1.1** HappyWan llega en versión económica, estándar y Prime para clips de 2 a 45 segundos en 480p, 720p y 1080p.

| CNY por segundo en el lanzamiento | 480p | 720p | 1080p |
| --- | ---: | ---: | ---: |
| HappyWan (Con descuento) | 0.15 | 0.30 | 0.60 |
| HappyWan | 0.26 | 0.51 | 1.02 |
| HappyWan Prime | 0.43 | 0.86 | 1.71 |

**1.2** Los modos Rápido y Alta calidad eligen un modelo de imagen disponible y cambian si falla. Se añaden MiniMax H3 y omni-image-2.6 (flare y sunburst).

**1.3** Los modos de lenguaje Alta calidad y Económico simplifican la selección. Se añaden MiniMax-M4 y step-5 sin invalidar elecciones anteriores.

**1.4** Los dos modos de vídeo con referencias admiten instrucciones para los fotogramas inicial y final. Nombres más claros en Jimeng CLI.

**1.5** Transcodificación más compatible, reparación de pantallas negras bajo demanda y extracción más precisa del último fotograma.

**1.6** Los planos ya no aparecen en proceso si la plataforma comunica un fallo.

### 2. De texto a vídeo

**2.1** Los proyectos nuevos usan una sola instrucción por plano con estilo visual e indicación de omitir subtítulos. Los anteriores no cambian.

**2.2** Entre planos de una misma escena se adjunta una captura del entorno anterior en lugar de añadir el vídeo automáticamente.

**2.3** Valora el resultado bajo las versiones del vídeo. Más espacio para vídeos, ideas y extracción en pantallas grandes.

**2.4** La generación de ideas se reanuda al abrir el proyecto. Se elimina el límite total de dos horas por lote.

**2.5** Corregidas las mezclas de recursos entre proyectos simultáneos, los fallos de carga de modelos y estimaciones al consultar precios, la fusión de escenas y el análisis de iluminación.

### 3. TypeTale Agent y creación con IA

**3.1** Arrastra imágenes y vídeos a la pantalla de creación. El agente los identifica y crea el proyecto.

**3.2** Compatibilidad con MiniMax-M4 y step-5. Carga más rápida de las conversaciones.

### 4. Vistas personalizadas y taller de vistas

**4.1** Continúa en un chat nuevo. Los anteriores se archivan en modo lectura. Menos contexto reduce el consumo.

**4.2** Activa o instala con un clic los complementos que necesita una vista. Publica sus dependencias privadas junto con ella.

### 5. Lienzo, Jimeng CLI y Skills

**5.1** Corregidos la generación de imágenes en el lienzo local, la renovación de sesión y el guardado. El envío de tareas admite hasta 3 minutos de espera.

**5.2** Jimeng CLI espera el resultado o la cancelación manual sin agotar el tiempo.

**5.3** Corregidos los saltos de progreso, la reconexión a tareas en curso y los falsos errores de creación.

### 6. Reedición, conversión de guiones y exportación

**6.1** Define la duración máxima por plano. Detección de duración y extracción de fotogramas, subtítulos y audio más fiables.

**6.2** La conversión a guion muestra el progreso y controla los tiempos de espera. Corregidos los separadores de plantillas cifradas, la recuperación del análisis y la reanudación tras reiniciar.

**6.3** Corregidos los subtítulos incrustados en MP4 y las imágenes de referencia. Ya no se abren carpetas vacías sin material exportable.

## v9.1.88

### 1. Vistas personalizadas y mercado

**1.1** Añade vistas a los proyectos, la barra lateral, los ajustes, la biblioteca y la creación de proyectos.

**1.2** Crea y ajusta vistas conversando con la IA del taller, incluso tras instalarlas.

**1.3** Publica, compra, instala, actualiza o desinstala vistas en el mercado.

**1.4** Mantén pulsado para ordenar botones en la barra lateral, el selector de vistas, la biblioteca y los ajustes. Oculta o restaura botones integrados.

### 2. Lienzo

**2.1** El lienzo local se abre y cambia más rápido y permite alojar vistas personalizadas.

### 3. Edición y exportación

**3.1** Exporta MP4 eligiendo resolución, fotogramas por segundo, sonido original, doblaje, música y subtítulos.

**3.2** Transiciones, velocidad, subtítulos, fundidos e importación de archivos locales.

**3.3** Alterna entre Eleven Music v2 y MiniMax Music 2.6 con estimación en tiempo real.

**3.4** Las vistas previas y miniaturas respetan el formato vertical sin recortes.

**3.5** Corregidos los cortes en vídeos largos, la reproducción al salir y los controles de volumen y silencio.

**3.6** Mejora de resolución más rápida al exportar y corrección de selecciones múltiples de columnas.

### 4. Idiomas

**4.1** El total llega a 12 idiomas con chino tradicional, inglés, japonés, coreano, español, portugués, francés, alemán, vietnamita, indonesio y ruso.

**4.2** Exporta plantillas e importa paquetes desde Ajustes. Las actualizaciones conservan los paquetes.

### 5. Modelos y herramientas de vídeo

**5.1** TypeTale añade Seedance 2.5 Flash para vídeo y estos modelos de lenguaje.

- OmniO-6.2-astra / OmniO-6.2-sol
- qwen4-max / qwen3.8-flash / qwen3.8-omni-flash
- GLM 5.2 / 5.3 / 5.3 Flash

**5.2** Continuidad de vídeo, detección y eliminación automática de subtítulos y aumento de resolución en la nube.

### 6. TypeTale Agent

**6.1** Disponible para todos. F1 sustituye al botón de la barra de título para alternar con el espacio de trabajo.

**6.2** Temas claro y oscuro, menciones @, contexto de tarjetas seleccionadas a la derecha, pestañas y autocompletado.

**6.3** Ejecución en segundo plano, coste por turno y avisos de finalización. Por defecto solo se confirman las acciones de pago.

**6.4** Copia un Skill a una IA externa con un clic. Arrastra o pega archivos comprimidos y carpetas para importar.

### 7. De texto a vídeo

**7.1** Elige modelos de imagen y vídeo y duración máxima. Si el nuevo límite es menor, vuelve al anterior o genera solo los clips compatibles.

**7.2** Descarga todas las imágenes y guárdalas automáticamente. Cambia de versión por plano y pausa o reanuda la generación de instrucciones.

**7.3** Usa la imagen base para variantes de un personaje. Los planos sin referencias se omiten con un aviso antes de continuar.

**7.4** Corregidos los silencios al probar voces, el progreso desactualizado al volver y las desconexiones en conversiones largas.

### 8. Creación con Skills

**8.1** Se elimina el control de calidad. Quedan guion, extracción de recursos y planificación de planos. Se mantiene el refinado de instrucciones.

**8.2** Lista oficial reducida a Skills seleccionados y herramientas del asistente.

### 9. Otras mejoras y correcciones

**9.1** Se retiran la página de tratamiento de texto y su atajo.

**9.2** Filtra plantillas por origen oficial, cifrado o categoría del modelo y define categorías propias.

**9.3** Adjunta hasta 9 imágenes o vídeos y consulta los archivos que envía el soporte.

**9.4** Inicio más rápido. Corregidos filtros con la barra plegada, personajes, escenarios y objetos duplicados y errores del resumen de gastos.

**9.5** Se añaden 80 voces predefinidas.

**9.6** Edita la duración bajo el botón de generación.

**9.7** Haz clic derecho sobre una acción de un plano para abrir su diálogo por lotes.

## v9.1.69

### 1. Lienzo

**1.1** El lienzo web integrado usa la misma cuenta y las mismas funciones que el navegador.

**1.2** Se colocan todos los planos al abrir. Haz clic derecho en uno para localizarlo.

**1.3** Crea planos en el lienzo y sincroniza imágenes de personajes, escenarios y objetos en ambos sentidos.

### 2. Modelos de vídeo

**2.1** MiniMax H3 Express cuesta 0,01 CNY por segundo. Generación rápida y económica con calidad básica en 480p o 608p desde texto o referencias visuales, sin referencias de audio.

**2.2** MiniMax H3 Pro admite 480p, 768p, 1080p y 2K. La opción 768p ya no vuelve a 480p.

**2.3** La oferta temporal exige al menos 3 segundos y deja de admitir fotogramas inicial y final y sincronización labial. Los ajustes se adaptan solos.

**2.4** Resolución, formato y duración se sincronizan entre proyectos abiertos con el mismo modelo.

### 3. Personajes, escenarios y objetos

**3.1** Borrado por lotes y envío de imágenes a la papelera.

**3.2** Importación y exportación JSON para trasladar recursos entre equipos.

**3.3** Al reabrir un proyecto no se vuelven a enviar las imágenes en proceso.

### 4. De texto a vídeo

**4.1** Estilos agrupados en imagen real, 3D y 2D. Se conservan los retirados en proyectos existentes.

**4.2** El desglose respeta el formato elegido. Sin duración explícita se estima por diálogo en vez de unir planos en bloques de 5 segundos.

**4.3** Los reintentos, desconexiones y esperas no duplican la generación ni el cobro de planos enviados o terminados.

**4.4** Usar el vídeo previo mantiene las referencias de imagen.

**4.5** Los vídeos terminados permanecen visibles al volver. Se puede reanudar el trabajo interrumpido.

**4.6** Los botones se desactivan durante la tarea anterior sin avisos repetidos.

**4.7** El proceso se detiene y explica si faltan referencias, saldo o clave.

### 5. Creación con Skills

**5.1** Primero se escribe el guion, se extraen recursos y se planifican los planos. Después se crea el proyecto.

**5.2** El texto repartido entre los planos reproduce el guion. El primer Skill define el formato.

**5.3** Cancelar detiene el cobro de inmediato. El trabajo pendiente se puede reanudar.

### 6. Asistente de IA

**6.1** Compara textos e instrucciones y deshaz cambios individuales.

**6.2** El turno acaba al poner la tarea en cola. El resultado vuelve al chat cuando está listo.

**6.3** Búsqueda en Internet.

### 7. Inferencia, generación y cuentas

**7.1** Los planos anterior y siguiente vuelven a incluir sus instrucciones.

**7.2** No se guardan instrucciones truncadas. Los resultados recibidos se conservan aunque se desconecte la ventana.

**7.3** Las descargas que no son vídeo se marcan como fallidas. Puedes volver a descargar vídeos dañados.

**7.4** Se muestra el saldo de la clave de TypeTale. Las recargas seguidas ya no exigen iniciar sesión repetidamente.

**7.5** El progreso de inicio cuenta los planos con vídeo generado.

[Historial completo en chino simplificado](../../README.md#更新日志) · [Volver a TypeTale](./README.md)
