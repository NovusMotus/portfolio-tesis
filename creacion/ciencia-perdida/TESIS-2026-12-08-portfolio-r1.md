# Ciencia perdida: mecánicas de personaje y recuperación de conocimiento

**Edición preparada el 8 de diciembre de 2026.** [Cambios y atribuciones](VERSION-2026-12-08-portfolio-r1.json) · [Edición anterior](https://github.com/NovusMotus/portfolio-tesis/blob/a7531c50e14b1073581dfb111c2a9c123f0f90d9/creacion/ciencia-perdida/TESIS-2026-11-07-editorial-r1.md). La cabecera de noviembre y el cuerpo histórico describen sus propias ediciones.

**Edición editorial:** 2026-11-07-editorial-r1. **Elaborada en UTC:** 2026-11-07T19:50:09.616232Z.

**Estado histórico declarado del contenido:** concepto narrativo y demo local en desarrollo; borrador del portfolio para revisión de Javier. Nombre provisional. Proyecto independiente de LidIA. **Versión histórica:** 2026-10-14-v7. **Fecha de redacción histórica declarada:** 2026-10-14. La fuente histórica estaba disponible públicamente en el commit consultado; su publicación no valida el contenido.

**Alcance de esta edición:** corrección administrativa del estado documental. El desarrollo y las atribuciones que siguen se reproducen de la [versión histórica](https://github.com/NovusMotus/portfolio-tesis/blob/2cd2acbd44ae01f98481e383af2368bce2973b43/creacion/ciencia-perdida/TESIS.md); sus expresiones «esta versión» se refieren a aquella edición. Se conservan las fechas declaradas, los límites y las propuestas, sin añadir logros ni reconstruir el inicio de la idea. La disponibilidad de esta edición se comprueba en el repositorio y en la PR que la incorpore.

**Aporte editorial:** Codex desktop / OpenAI / gpt-6.1-sol; transformación con Python 3.12.14. [Registro de esta versión](https://github.com/NovusMotus/portfolio-tesis/blob/a7531c50e14b1073581dfb111c2a9c123f0f90d9/creacion/ciencia-perdida/VERSION-2026-11-07-editorial-r1.json) · [Revisión editorial fechada](https://github.com/NovusMotus/portfolio-tesis/blob/a7531c50e14b1073581dfb111c2a9c123f0f90d9/REVISION_EDITORIAL_2026-11-07-r1.json).

## TL;DR

![Representación conceptual de Ciencia perdida: mecánicas de personaje y recuperación de conocimiento.](proyecto.png)

*Ilustración conceptual generada con IA; no es una captura ni prueba de uso.*

- **Propósito:** Explorar recuperación de conocimiento científico mediante ficción y mecánicas de personaje.
- **Aportación y enfoque:** Javier aporta universo y preferencias; una prueba con Playground no satisfizo su valoración y el desarrollo posterior se describe como local desde cero.
- **Trabajo y evidencia:** README, registro y prompt vigente documentan iteraciones y comprobaciones del proyecto. El registro recoge además dos evaluaciones de herramientas para producir recursos visuales y mantiene Unity como base.
- **Resultados y límites:** La exportación de Playground no se recibió y esta preparación no repitió la demo. Falta contrastar experiencia de juego; no se acredita publicación ni recepción de jugadores.

## Evaluación de herramientas para la animación

El proyecto buscaba una manera de producir animaciones completas con un acabado coherente para los personajes del prototipo. Javier aportó dos referencias. El 26 de noviembre, el registro documentó la evaluación de OpenGame como posible fuente de ideas para pasar de una imagen a una secuencia y a un atlas de sprites. La documentación revisada describía un flujo web. Trasladar esa idea a Unity requeriría comprobar continuidad visual, consistencia entre orientaciones y calidad del ciclo en un personaje propio.

El 1 de diciembre, el registro recogió la revisión documental de Summer Engine y Summer Studio. La posibilidad que interesaba al proyecto era generar recursos por separado y evaluar si se podían importar al prototipo de Unity. La siguiente prueba propuesta consistía en comparar reposo, marcha y una acción del mismo personaje, con el mismo acabado y en el contexto del juego.

Las dos evaluaciones dejaron Unity como base del prototipo. Se documentaron posibilidades y criterios de prueba. El registro aún no acredita instalación de estas herramientas, recursos generados con ellas, importación comprobada, cambio de motor ni resultados de una prueba de animación.

## Origen y propósito

La documentación del proyecto atribuye a Javier un universo de ficción en el que una protagonista científica, nacida en el futuro, participa en la recuperación de conocimiento. Aparecen un maestro que expresa pensamiento científico mediante vocabulario místico, dispositivos, materiales, una IA con salvaguardas y una estructura de autoridad. Es un punto de partida creativo: la ficha no necesita convertirlo en un problema real ni interpretar su ficción como una postura de Javier sobre una religión o colectivo.

El registro de desarrollo comienza el 13 de octubre de 2026 y conserva decisiones de los días 13 y 14. Esa fecha acredita un antecedente documental consultado, no el primer momento en que Javier concibió el universo. Los diarios anteriores forman parte del historial citado por el proyecto, pero esta edición no reconstruye su cronología completa. Se mantiene la separación respecto de LidIA: compartir interés por tecnología o decisiones no convierte las dos obras en el mismo juego.

Javier plantea que cada personaje tenga una mecánica propia. La protagonista emplearía mecanografía; para el guerrero se documentan estamina y QTE ofensivo. La defensa no incorpora QTE de forma general. La intención es vincular la actividad del jugador a la identidad de cada personaje, en lugar de aplicar una misma interacción a todo el grupo. El techo deseado de unas diez horas expresa una preocupación por repetición y carga de escritura; no es una duración medida de campaña.

## Interpretación y decisiones de Javier

El conocimiento científico, su transmisión y las salvaguardas de una IA sirven como materiales narrativos. El antagonista final se describe como un antiguo héroe, creador disidente y custodio. Las alternativas de longevidad mediante genética o continuidad cibernética permanecen abiertas. La IA, los acólitos robóticos y ese personaje con voluntad propia tienen funciones diferentes. La ficha conserva esas diferencias sin resolver por su cuenta la explicación definitiva del mundo.

Las referencias expresadas por Javier abarcan encuadre, presentación del combate, gestos e interacción. Se documentan FFIX para el encuadre, Golden Sun para la puesta en escena, referencias dramáticas de Yu-Gi-Oh! y un posible bocadillo relacionado con Ace Attorney. Otras referencias orientan la estética y los ataques. Son inspiraciones atribuidas en el registro local; esta ficha no compara exhaustivamente esos juegos ni reproduce sus gráficos, voces, música o personajes.

La dirección de cámara cambió durante el desarrollo. El historial menciona inicialmente una interpretación isométrica, después cámara fija con perspectiva y finalmente ángulo fijo con seguimiento del grupo sobre una imagen más amplia que la ventana. La decisión vigente conserva sprites 2D y busca profundidad aparente. Explicar la corrección permite mostrar cómo Javier concreta una referencia y modifica una implementación que no recoge todavía su intención. Las versiones anteriores siguen como antecedentes.

## Del concepto a una prueba local

El proyecto recoge una prueba de Javier con Playground que, según su valoración, no satisfacía aspecto, combate o fidelidad. La exportación de aquella prueba no se recibió. El desarrollo posterior se describe como una implementación local de Codex desde cero; no como reparación de un código de Playground que no se haya inspeccionado. La distinción identifica qué material existe y evita atribuir comprobaciones a un resultado externo ausente.

La documentación actual describe exploración, tres encuentros, comandos, recursos, guardado y controles. Son contenidos de una demo acotada. El alcance propuesto de campaña y los elementos narrativos del jefe final no se confunden con escenarios ya realizados. Los diálogos de ensayo, cifras de balance, nombres de comandos y conexiones explicativas añadidas por Codex se atribuyen a ese asistente. No se convierten en canon de Javier por aparecer dentro de una versión ejecutable.

El seguimiento de cámara, las colisiones y las rutas alrededor de obstáculos permiten ensayar la navegación. La profundidad se aproxima mediante escala y orden de dibujo. El fondo conserva su resolución original y se recorre con un encuadre más cercano; no se afirma que exista un mundo tridimensional mayor. La marcha actual utiliza piezas 2D articuladas y cuatro orientaciones por personaje. Esto no equivale a disponer de un modelo 3D completo o de todos los fotogramas de animación de producción.

## Desarrollo documentado y límites de sus pruebas

El README y el registro declaran comprobaciones de recorrido, recursos, pausa, apertura sin red, guardado, colisiones y movimiento. También describen fallos corregidos y pruebas conservadas de iteraciones anteriores. Esta preparación del portfolio ha leído esas fuentes y el prompt vigente. No ha ejecutado la demo, repetido la partida, visionado todas sus capturas o revalidado cada resultado. Las comprobaciones se presentan como registros del proyecto, con su alcance, en lugar de como nuevas pruebas realizadas aquí.

Las revisiones independientes con gpt-6-astra que menciona el registro pertenecen a iteraciones concretas de documentación o implementación. La revisión de esta ficha es otra intervención. Un cierre sobre código y evidencias de una demo no determina diversión, equilibrio, duración humana, calidad artística ni fidelidad a la intención de Javier. Una prueba histórica de derrota tampoco se considera repetida en una edición posterior que conserva aquellas reglas.

ImageGen figura como herramienta de creación de fondos, poses y piezas gráficas, con prompts y procedencia guardados en el proyecto. Se conservan intentos descartados de marcha que no alternaban las piernas de la forma buscada. La documentación distingue esos intentos de los recursos utilizados. El nombre de la herramienta no identifica por sí solo su modelo exacto de generación. Esta ficha no atribuye un modelo histórico no acreditado ni convierte los recursos generados en una autorización de redistribución revisada.

## Cómo continuar el contraste

La propuesta editorial de esta ficha es separar tres preguntas: qué historia quiere contar Javier, qué acciones realiza el jugador y qué puede demostrar la demo actual. Un cambio de cámara afecta al recorrido; un cambio de coste modifica las decisiones de combate; un cambio de gesto afecta a la interpretación visual. Registrarlos por separado permitiría evaluar qué modificación resuelve la intención descrita y cuál introduce una pregunta nueva. Es una propuesta del asistente, pendiente de la valoración de Javier.

Para estudiar la mecanografía se propone observar errores, cancelaciones y repetición con personas que conozcan las instrucciones. Habría que distinguir desconocer un comando, cometer un error al escribirlo y comprender una regla que aún resulta poco clara. No se fijan resultados ni umbrales de éxito en esta ficha. La interacción del guerrero se evaluaría por separado, para comprobar si su mecánica propia conserva una función reconocible sin generalizar los QTE a todos los personajes.

Para la representación visual se propone revisar una secuencia real de movimiento y combate, además de imágenes estáticas. Importan el seguimiento de cámara, la lectura de obstáculos, las juntas de las piezas, el giro entre orientaciones y la diferencia entre desplazamiento efectivo y deslizamiento aparente. La documentación reconoce límites en brazos y calidad de animación. Antes de ampliar una campaña, Javier tendría que decidir qué aspectos de esta muestra representan su intención y cuáles requieren otra iteración.

## Fechas, autoría y herramientas

Revisión y correcciones de esta versión (2026-10-14): Codex/OpenAI gpt-6-astra, identificado en los metadatos del turno; revisión independiente por otro agente con gpt-6-astra. Se conservan las atribuciones históricas siguientes.

Imagen conceptual vigente, añadida el 2026-10-14: preparación e incorporación con Codex/OpenAI gpt-6.1-sol (metadatos del turno); generación y correcciones con image_gen de OpenAI, cuyo modelo exacto no consta. Sustituye el esquema anterior, conservado en el historial. Revisión independiente: gpt-6-astra.

Apoyo visual añadido el 2026-10-14: esquema original elaborado con Codex/OpenAI gpt-6.1-sol (metadatos del turno), Python 3.12.14 y ReportLab 4.4.9, exportado como SVG. Explica la idea del TL;DR; no representa una prueba o resultado nuevo. Revisión independiente de esta edición: gpt-6-astra; alcance documentado por separado. Compatibilidad tipográfica del SVG corregida en esta edición.

Antecedente documental consultado: registro iniciado el 13 de octubre de 2026, con decisiones posteriores del día 14. Inicio creativo exacto y cronología completa de los diarios no reconstruidos. Esta primera ficha se redacta el 14 de octubre de 2026, Europe/Madrid. Las fechas de los registros y de esta edición tienen funciones distintas.

Las decisiones creativas se atribuyen a Javier según las fuentes locales. Codex aparece como asistente de documentación e implementación; Playground como herramienta probada por Javier e ImageGen como generador de recursos. Sus modelos exactos históricos no se deducen de esta lectura. Los gráficos y el código originales no se incluyen en la ficha pública; su incorporación futura requiere revisar contenido y procedencia.

Esta edición del portfolio se redactó con Codex, OpenAI, modelo gpt-6.1-sol verificado en los metadatos del turno. Se emplearon Python 3.12.14, lectura local, functions.exec, exec_command y apply_patch para preparar texto, hashes y registro. La revisión independiente de la ficha se solicita a un subagente Codex con gpt-6-astra. La composición del PDF se registra aparte con las versiones reales de sus herramientas. No se atribuyen estas herramientas a la creación histórica del juego.

Primera redacción: versión 2026-10-14-v1. Primera incorporación al portfolio tras detectar el proyecto en la actualización del inventario. Fuentes: README, registro de desarrollo y prompt vigente del proyecto, conservados como evidencias privadas. Pendientes: valoración de Javier, modelos históricos no documentados, cronología completa, exportación ausente, estado actual de la demo, derechos de recursos y alcance de campaña. Esta ficha no autoriza publicación ni demuestra un juego terminado.

*Procedencia de esta actualización. REF-355bf250-d36a-4e41-8036-4c368a8f3dc3 · fuente restringida; no verificable desde esta vista.*
