# AGENTS.md — App de Comentarios

Reglas que valen para **cualquier** tarea del proyecto. Las reglas que solo
aplican a una tarea puntual viven en skills (ver Semana 8), y las que solo
aplican al backend están en `api/AGENTS.md`.

## Reglas

- Antes de proponer o escribir algo, leé `specs/001-publicar-comentarios/requirements.md` y `design.md`; si algo no está en la spec, no lo implementes. (origen: requirements.md §6, Alcance)
- Citá los IDs de la spec (RN-00x, D-0x, F-XXX-00x) y los mensajes de error **copiándolos desde `specs/001-publicar-comentarios/anclas.md`**; nunca de memoria. Un ID significa siempre lo mismo y no se reasigna. (origen: devolución Semanas 9 y 10)
- Validá en el servidor las reglas RN-001 a RN-004 en cada envío; la interfaz solo avisa, nunca es la validación. (origen: D-01)
- Quitá los espacios de los extremos antes de contar; 3 y 500 caracteres se aceptan, 2 y 501 no. (origen: RN-002)
- Guardá comentarios y respuestas como dos entidades separadas; una respuesta pertenece a un comentario y nunca a otra respuesta. (origen: D-02, RN-005)
- La fecha de creación la asigna el servidor en zona horaria de Argentina; la interfaz no envía fecha. (origen: D-04)
- Resolvé el orden al consultar: comentarios del más nuevo al más viejo, respuestas al revés, y si coincide la fecha, por orden de llegada. (origen: D-03, RN-006)
- Guardá cada envío en un solo paso después de validar; si algo falla, no debe quedar rastro. (origen: D-05)
- Guardá todo en la base de datos a través de la API; nunca en el navegador. (origen: design.md §4)
- No cambies la estructura de la base en cada pedido; se define una sola vez en `sql/schema.sql`. (origen: design.md §4)
- Usá los textos de error exactos de los criterios de aceptación. (origen: D-01)
- Para consultar la base usá solo el servidor MCP con el usuario `comentarios_lectura`; nunca te conectes como root ni ejecutes `mysql.exe` directamente. (origen: plan de conexión MCP, Semana 7 — permiso mínimo)
- Ante una contradicción entre la memoria del agente y la spec, **manda la spec**. La memoria recuerda decisiones; no las reemplaza. (origen: Semana 10)

## Lo que NO tenés que hacer

- No agregues login, roles, edición, borrado, likes, reacciones, paginación, búsqueda ni notificaciones: están fuera del alcance de la v1 (requirements.md §6).
- No agregues librerías, frameworks ni bundlers: HTML, CSS y JavaScript sin librerías, PHP y MySQL.
- No crees archivos fuera de `index.html`, `config.php`, `api/`, `css/`, `js/` y `sql/` sin pedirme permiso.
- No borres ni reescribas funcionalidad existente que no te pedí tocar.
- Si algo de la spec es ambiguo, preguntame antes de decidir.
