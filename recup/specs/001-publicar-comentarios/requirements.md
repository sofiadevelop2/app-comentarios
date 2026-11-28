# requirements.md — App de Comentarios
Autora: Sofía De León · Versión 0.3 · Semanas 3 a 7
Ubicación: specs/001-publicar-comentarios/requirements.md
Modalidad: individual (en la clase no se armaron grupos).

<!-- v0.3 (28/11/2026): documento reconstruido tras perderse la copia local.
     El contenido es el de la v0.2 entregada en la Semana 3, más la decisión de
     conteo por code points que cerró la brecha 6 del plan MCP de la Semana 7.
     Los IDs no se renumeraron: el significado de cada RN es el mismo de la v0.2. -->

## 1. Contexto y objetivos
La App de Comentarios es una aplicación web donde los lectores de un
artículo publican su opinión y responden a opiniones de otros.
La usa cualquier visitante, sin necesidad de registrarse.
Su objetivo es replicar, a escala mínima, el sistema de comentarios
de una publicación digital.

## 2. Glosario
- **Lector:** persona que visita el artículo. Puede leer, comentar y responder.
- **Comentario:** texto que un lector publica directamente sobre el artículo.
- **Respuesta:** texto que un lector publica vinculado a un comentario existente.
- **Autor:** nombre que el lector escribe en el formulario al publicar. No es un usuario registrado.
- **Comentario padre:** el comentario al que pertenece una respuesta.
- **Moderador:** rol que podría borrar comentarios ofensivos. No existe en la v1 (ver sección 6).
- **Carácter:** cada letra, número, signo, espacio interno o salto de línea que el lector ve. Una letra con tilde o una "ñ" cuenta como un carácter. El conteo se hace en code points (unidades Unicode), igual que el motor de la base: un emoji compuesto, por ejemplo una familia, puede contar como varios caracteres aunque el lector lo vea como uno solo.

## 3. Entidades del dominio

### Comentario
- Autor: nombre que escribe el lector (obligatorio, de 2 a 50 caracteres).
- Contenido: texto del comentario (de 3 a 500 caracteres).
- Fecha de creación: fecha y hora en que se publicó.

### Respuesta
- Comentario padre: el comentario al que responde.
- Autor: nombre que escribe el lector (obligatorio, de 2 a 50 caracteres).
- Contenido: texto de la respuesta (de 3 a 500 caracteres).
- Fecha de creación: fecha y hora en que se publicó.

### Relación
- Un Comentario puede tener cero o muchas Respuestas.
- Una Respuesta pertenece a exactamente un Comentario.
- Una Respuesta no puede tener respuestas propias.

## 4. Reglas de negocio

- **RN-001 (límite):** El contenido de un comentario o de una respuesta
  tiene entre 3 y 500 caracteres, ambos incluidos. Fuera de ese rango no se guarda.

<!-- corregido por: revisión propia (trabajo individual, no hubo puesta en común) — el borrador no definía si los espacios de los extremos cuentan ni si 500 entra o no -->
- **RN-002 (conteo):** Los espacios al principio y al final del texto no se
  cuentan y se quitan antes de guardar. Los espacios internos y los saltos de
  línea sí cuentan. El límite de 500 es inclusivo: 500 se acepta, 501 no.
- **RN-003 (validez):** Un comentario o respuesta vacío, o formado solo
  por espacios, nunca se guarda.

<!-- corregido por: revisión propia (trabajo individual, no hubo puesta en común) — el borrador no decía qué pasa si el nombre está vacío; se lo hizo obligatorio y con un rango de 2 a 50 caracteres -->
- **RN-004 (autoría):** Todo comentario y toda respuesta se guarda con
  el nombre de autor que escribió el lector (de 2 a 50 caracteres) y con su
  fecha y hora de creación. Si el nombre está vacío o fuera de ese rango,
  no se guarda.
- **RN-005 (estructura):** Las respuestas tienen un solo nivel: se responde
  a un comentario, nunca a una respuesta.

<!-- corregido por: revisión propia (trabajo individual, no hubo puesta en común) — el borrador no definía el orden de las respuestas ni qué pasa si dos publicaciones tienen la misma fecha y hora -->
- **RN-006 (orden):** Los comentarios se muestran del más nuevo al más
  viejo; las respuestas de cada comentario, de la más vieja a la más nueva.
  Si dos tienen la misma fecha y hora, se ordenan según el orden en que
  llegaron.

## 5. Features

### F-COM-001: Crear un comentario

**Historia:** Como lector, quiero publicar un comentario sobre el artículo,
para compartir mi opinión con otros lectores.

**Criterios de aceptación:**
- **CA-1 (camino feliz).** Dado que el lector escribió un nombre de 2 a 50
  caracteres y un texto de 3 a 500 caracteres, cuando presiona "Publicar",
  entonces el comentario aparece primero en la lista, con el nombre del
  autor y la fecha y hora de publicación, y se muestra el mensaje
  "Tu comentario fue publicado".
- **CA-2 (límite exacto).** Dado que el texto tiene exactamente 500
  caracteres, cuando el lector presiona "Publicar", entonces el comentario
  se guarda y se muestra en la lista.
- **CA-3 (límite superado).** Dado que el texto tiene 501 caracteres o más,
  cuando el lector presiona "Publicar", entonces se muestra el mensaje
  "El comentario no puede superar los 500 caracteres" y no se guarda nada.
- **CA-4 (vacío).** Dado que el texto está vacío o tiene solo espacios,
  cuando el lector presiona "Publicar", entonces se muestra el mensaje
  "El comentario no puede estar vacío" y no se guarda nada.
- **CA-5 (sin autor).** Dado que el campo nombre está vacío, cuando el lector
  presiona "Publicar", entonces se muestra el mensaje "Ingresá tu nombre"
  y no se guarda nada.
- **CA-6 (nombre fuera de rango).** Dado que el nombre tiene 1 carácter o
  más de 50, cuando el lector presiona "Publicar", entonces se muestra el
  mensaje "El nombre debe tener entre 2 y 50 caracteres" y no se guarda nada.

Reglas que aplica: RN-001, RN-002, RN-003, RN-004, RN-006.

**Fuera de alcance de esta feature:** editar o borrar un comentario ya
publicado; adjuntar imágenes o dar formato al texto.

### F-COM-002: Listar comentarios

**Historia:** Como lector, quiero ver los comentarios publicados sobre el
artículo, para enterarme de lo que opinan otros lectores.

**Criterios de aceptación:**
- **CA-1 (camino feliz).** Dado que existen comentarios publicados, cuando
  el lector abre el artículo, entonces ve todos los comentarios ordenados
  del más nuevo al más viejo.
- **CA-2 (datos visibles).** Dado que existe un comentario publicado, cuando
  se muestra en la lista, entonces se ve su contenido, el nombre del autor
  y la fecha y hora de publicación.
- **CA-3 (estado vacío).** Dado que no existe ningún comentario, cuando el
  lector abre el artículo, entonces ve el mensaje "Aún no hay comentarios.
  ¡Sé el primero!".
- **CA-4 (con respuestas).** Dado que un comentario tiene respuestas, cuando
  se muestra en la lista, entonces sus respuestas aparecen debajo de él,
  ordenadas de la más vieja a la más nueva.
- **CA-5 (acceso libre).** Dado que el lector no ingresó ningún dato,
  cuando abre el artículo, entonces puede ver todos los comentarios
  sin que se le pida nombre ni registro.

Reglas que aplica: RN-004, RN-005, RN-006.

**Fuera de alcance de esta feature:** paginación o botón "Ver más",
filtros, búsqueda y cambio de orden por parte del lector.

### F-RES-001: Responder a un comentario

**Historia:** Como lector, quiero responder a un comentario existente,
para aportar o contestar sobre lo que dijo otra persona.

**Criterios de aceptación:**
- **CA-1 (camino feliz).** Dado que existe un comentario publicado y el
  lector escribió un nombre de 2 a 50 caracteres y un texto de 3 a 500
  caracteres, cuando presiona "Responder", entonces la respuesta aparece
  debajo de ese comentario, última entre sus respuestas, con el nombre del
  autor y la fecha y hora, y se muestra el mensaje "Tu respuesta fue publicada".
- **CA-2 (límite superado).** Dado que el texto de la respuesta tiene 501
  caracteres o más, cuando el lector presiona "Responder", entonces se
  muestra el mensaje "La respuesta no puede superar los 500 caracteres"
  y no se guarda nada.
- **CA-3 (vacío).** Dado que el texto está vacío o tiene solo espacios,
  cuando el lector presiona "Responder", entonces se muestra el mensaje
  "La respuesta no puede estar vacía" y no se guarda nada.
- **CA-4 (sin autor).** Dado que el campo nombre está vacío, cuando el
  lector presiona "Responder", entonces se muestra el mensaje
  "Ingresá tu nombre" y no se guarda nada.
- **CA-5 (un solo nivel).** Dado que se muestra una respuesta, cuando el
  lector la mira, entonces no tiene opción de "Responder": solo los
  comentarios pueden recibir respuestas.

<!-- corregido por: decisión tomada durante la implementación (Semana 6) — F-RES-001 no definía qué mensaje devolver con un texto de 1 o 2 caracteres -->
- **CA-6 (mínimo).** Dado que el texto de la respuesta tiene 1 o 2
  caracteres, cuando el lector presiona "Responder", entonces se muestra
  el mensaje "La respuesta debe tener entre 3 y 500 caracteres" y no se
  guarda nada.

Reglas que aplica: RN-001, RN-002, RN-003, RN-004, RN-005, RN-006.

**Fuera de alcance de esta feature:** responder a una respuesta,
mencionar a otro lector (@nombre), notificar al autor del comentario,
editar o borrar respuestas.

## 6. Alcance

### DENTRO del alcance (v1)
- Publicar comentarios con nombre de autor (F-COM-001).
- Listar comentarios con sus respuestas, en el orden definido (F-COM-002).
- Responder a un comentario, con un solo nivel de respuestas (F-RES-001).
- Validar longitud, texto vacío y nombre de autor (RN-001 a RN-004).

### FUERA del alcance (futuras versiones)
- Autenticación de usuarios (registro, login, contraseñas).
- Edición y borrado de comentarios y respuestas.
- Moderación (rol moderador, reportes, filtro de palabras ofensivas).
- Likes, dislikes y reacciones con emojis.
- Paginación, búsqueda y filtros: en la v1 se muestran todos los comentarios.
- Imágenes, enlaces enriquecidos y formato de texto.
- Notificaciones a los autores.

## 7. Pendientes
Decisiones que aparecieron al escribir la spec. Las cerradas quedan anotadas
con su resultado para no volver a discutirlas.

- **Cerrado (Semana 4, D-02):** cómo se guardan los comentarios y las respuestas.
  Se guardan como dos entidades separadas.
- **Cerrado (Semana 7, brecha 6):** cómo se cuentan los emojis. Se cuentan code
  points, igual que la base y que PHP. Ver el glosario y design.md §5.
- **Abierto:** `comments.php` valida con `strlen` (bytes) y no usa
  `validation.php`; sin modo estricto, MySQL corta el texto en silencio
  (brecha 1 del plan MCP).
- **Abierto:** `created_at` acepta NULL y RN-004 exige fecha (brecha 2).
- **Abierto:** la zona horaria está fijada solo en `responses.php` (brecha 3).
- **Abierto:** cómo se evita que un doble clic en "Publicar" guarde el mismo
  comentario dos veces.

## 8. Prueba del colega
Realizada con: <!-- completar -->
Dudas que surgieron: <!-- completar -->
Cómo lo corregí: <!-- completar -->

## 9. Checklist SDD
- [x] 1. Cada feature tiene ID único (F-COM-001, F-COM-002, F-RES-001).
- [x] 2. Cada feature tiene historia completa (Como / quiero / para).
- [x] 3. Cada feature tiene 5 o más criterios Dado/Cuando/Entonces, con camino feliz, límite y vacío.
- [x] 4. Las entidades están definidas (Comentario, Respuesta y su relación).
- [x] 5. Las reglas de negocio están explícitas (RN-001 a RN-006).
- [x] 6. Hay alcance DENTRO y FUERA.
- [ ] 7. Un colega reproduce el comportamiento sin preguntar.
- [x] 8. No hay código, tablas ni tecnologías.
