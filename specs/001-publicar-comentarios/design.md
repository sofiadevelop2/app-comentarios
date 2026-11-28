# design.md — App de Comentarios

Autora: Sofía De León · Versión 0.1 · Semana 4
requirements.md de referencia: specs/001-publicar-comentarios/requirements.md (versión 0.2)
Modalidad: individual (en el laboratorio no se armaron grupos).

## 1. Arquitectura general

La app se organiza en tres piezas que se comunican en una sola dirección.
Una **interfaz** en el navegador muestra el formulario y el listado; no toma
decisiones de negocio, solo envía lo que escribe el lector y muestra lo que
le responden. Un **servidor** recibe cada pedido, aplica las reglas de negocio
(RN-001 a RN-006), asigna la fecha de creación y decide si el comentario o la
respuesta se guarda. Un **almacenamiento persistente** guarda comentarios y
respuestas para que cualquier lector, desde cualquier navegador, vea lo mismo.
El servidor es la única pieza que escribe en el almacenamiento y la única
fuente de verdad sobre qué es válido.

## 2. Decisiones técnicas (ADR)

### D-01 — Las reglas se validan en el servidor, no solo en la interfaz
- Contexto: los límites de texto, el conteo de caracteres, el texto vacío y
  el nombre de autor tienen que cumplirse siempre. En la Semana 1 la IA puso
  restricciones solo en el navegador y se podían saltear (likes inflables,
  envíos directos sin pasar por la pantalla).
- Decisión: el servidor aplica RN-001 a RN-004 en cada envío (primero quita
  los espacios de los extremos, después cuenta) y rechaza lo inválido con el
  mensaje exacto del criterio. La interfaz puede avisar antes, pero ese aviso
  es solo una ayuda, no la validación.
- Alternativas consideradas: (a) validar solo en la interfaz; (b) validar
  solo en el servidor, sin aviso previo.
- Justificación: (a) se descarta porque cualquiera que envíe datos sin pasar
  por la interfaz evita la regla. (b) funciona, pero obliga al lector a enviar
  para enterarse del error; se mantiene el aviso previo como comodidad.
- Requisito relacionado: F-COM-001 · CA-3, CA-4, CA-5, CA-6 · F-RES-001 ·
  CA-2, CA-3, CA-4 · RN-001, RN-002, RN-003, RN-004.

### D-02 — Comentario y Respuesta se guardan como dos entidades separadas
- Contexto: el requirements.md dejó pendiente (sección 7) si una respuesta es
  un comentario "con padre" o una entidad propia. RN-005 exige un solo nivel.
- Decisión: se guardan por separado. Una respuesta siempre referencia a un
  comentario; un comentario nunca referencia a nada.
- Alternativas consideradas: una sola entidad con referencia opcional a un
  "padre" (la sugiere la lectura de la Semana 3 para simplificar la v1).
- Justificación: con una sola entidad, nada impide que el padre sea otra
  respuesta, y habría que sumar un control extra para cumplir RN-005. Con dos
  entidades, responder a una respuesta es imposible por construcción: la regla
  se cumple por el diseño y no depende de acordarse de validarla. Se acepta a
  cambio repetir los mismos campos (autor, contenido, fecha) en las dos.
- Requisito relacionado: F-RES-001 · CA-5 · RN-005.

### D-03 — El orden se calcula al consultar, con desempate estable
- Contexto: los comentarios van del más nuevo al más viejo y las respuestas
  al revés. Dos envíos pueden quedar con la misma fecha y hora.
- Decisión: el orden se resuelve cada vez que se pide el listado, por fecha
  de creación; si dos fechas coinciden, desempata el orden de llegada al
  servidor.
- Alternativas consideradas: (a) guardar una posición precalculada;
  (b) dejar que la interfaz ordene lo que recibe.
- Justificación: (a) obliga a recalcular posiciones en cada alta y puede
  quedar inconsistente. (b) haría que cada interfaz pudiera ordenar distinto.
  Calcularlo en la consulta aplica una sola regla (RN-006) igual para todos, y
  el desempate hace que el orden no cambie entre una carga y otra.
- Requisito relacionado: F-COM-002 · CA-1, CA-4 · F-RES-001 · CA-1 · RN-006.

### D-04 — La fecha de creación la asigna el servidor, en una zona horaria única
- Contexto: cada comentario muestra fecha y hora. En la Semana 1 un compañero
  no pudo editar comentarios porque dos partes del sistema usaban zonas
  horarias distintas.
- Decisión: el servidor asigna la fecha en el momento de guardar, siempre en
  la misma zona horaria (la de Argentina); la interfaz no envía fecha.
- Alternativas consideradas: tomar la fecha y hora del navegador del lector.
- Justificación: la fecha del navegador depende de la configuración de cada
  equipo y el lector la puede alterar; eso rompería el orden de D-03. Una
  única fuente de fecha hace confiables a RN-004 y RN-006.
- Requisito relacionado: F-COM-001 · CA-1 · F-COM-002 · CA-2 · RN-004, RN-006.

### D-05 — Cada envío se guarda completo o no se guarda
- Contexto: los criterios de rechazo dicen "no se guarda nada".
- Decisión: un comentario o una respuesta se guarda en un solo paso, después
  de pasar todas las validaciones. Si algo falla, no queda ningún rastro.
- Alternativas consideradas: guardar primero y marcarlo como inválido después.
- Justificación: guardar y corregir después deja datos a medias que podrían
  verse en el listado. Guardar en un solo paso cumple literalmente el "no se
  guarda nada" de los criterios.
- Requisito relacionado: F-COM-001 · CA-3, CA-4, CA-5, CA-6 · F-RES-001 ·
  CA-2, CA-3, CA-4.

### Resumen de trazabilidad

| Decisión | Requisitos que atiende |
|---|---|
| D-01 Validación en servidor | F-COM-001 CA-3/4/5/6 · F-RES-001 CA-2/3/4 · RN-001 a RN-004 |
| D-02 Dos entidades | F-RES-001 CA-5 · RN-005 |
| D-03 Orden en la consulta | F-COM-002 CA-1/4 · F-RES-001 CA-1 · RN-006 |
| D-04 Fecha del servidor | F-COM-001 CA-1 · F-COM-002 CA-2 · RN-004, RN-006 |
| D-05 Guardado completo | F-COM-001 CA-3/4/5/6 · F-RES-001 CA-2/3/4 |

## 3. Estructura de módulos

- Interfaz de lectura y publicación — muestra el listado, el mensaje de estado
  vacío (F-COM-002 · CA-3), el formulario de comentario y, solo en los
  comentarios, la opción de responder (F-RES-001 · CA-5). Muestra los mensajes
  de éxito y de error que le devuelve el servidor, con el texto exacto de los
  criterios.
- Módulo de validación — reúne en un solo lugar RN-001 a RN-004 (límites,
  conteo, vacío y nombre). Lo usan el módulo de comentarios y el de
  respuestas, para que un cambio de límite se haga una sola vez.
- Módulo de comentarios — recibe, valida y persiste: pasa el comentario por
  validación, le asigna la fecha (D-04) y lo guarda en un solo paso (D-05).
- Módulo de respuestas — verifica que el comentario padre exista, pasa la
  respuesta por validación, le asigna la fecha y la guarda en un solo paso.
- Módulo de consulta y orden — arma el listado: comentarios del más nuevo al
  más viejo y, debajo de cada uno, sus respuestas de la más vieja a la más
  nueva, con el desempate de D-03.
- Almacenamiento — guarda comentarios y respuestas por separado (D-02). Solo
  los módulos de comentarios y de respuestas escriben en él.

## 4. Fuera de alcance técnico

- Guardar comentarios en el navegador del lector — se descartó porque otro
  lector u otro navegador no los vería; en la Semana 1 fue un "falso OK".
- Validar solo en la interfaz — se descartó porque se puede evitar enviando
  datos directo al servidor (ver D-01).
- Una sola entidad con "padre" para comentarios y respuestas — se descartó
  porque permitiría respuestas a respuestas y violaría RN-005 (ver D-02).
- Guardar una copia temporal (caché) del listado — se descartó porque habría
  que invalidarla en cada comentario nuevo y la v1 no tiene volumen que lo
  justifique.
- Actualización automática del listado en tiempo real — se descartó porque
  ningún criterio la pide; el listado se actualiza al publicar o al recargar.
- Modificar la estructura del almacenamiento en cada pedido — se descartó; en
  la Semana 1 una IA revisaba y creaba columnas en cada llamada. La estructura
  se prepara una sola vez, al instalar la app.
- Autenticación y roles — se descartó porque está FUERA del alcance del
  requirements.md; el autor es un nombre escrito a mano (RN-004).

## 5. Dudas técnicas pendientes

- ¿Cómo se cuentan los emojis? El glosario define que una tilde o una "ñ" son
  un carácter, pero algunos emojis se guardan internamente como varios. ¿Un
  emoji cuenta como 1 para el límite de 500? En la Semana 2 vi que una función
  de conteo fallaba con tildes, así que esto hay que probarlo, no suponerlo.
- ¿Cómo se evita que un doble clic en "Publicar" guarde el mismo comentario
  dos veces? ¿Alcanza con bloquear el botón en la interfaz o el servidor tiene
  que detectar envíos repetidos del mismo lector en pocos segundos?
- La fecha se guarda en hora de Argentina (D-04), pero ¿se muestra igual a un
  lector de otro país o se adapta a su hora? El requirements.md no lo define.
- Sin paginación en la v1, ¿qué pasa con el tiempo de carga si un artículo
  llega a tener cientos de comentarios? ¿Hace falta un límite técnico aunque
  el requirements.md diga "se muestran todos"?
