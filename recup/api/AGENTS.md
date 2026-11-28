# Reglas para api/

Valen solo para los archivos de esta carpeta. Se suman a las del `AGENTS.md`
de la raíz, no las reemplazan.

- Toda consulta usa sentencias preparadas con parámetros; nunca concatenes datos del usuario en el SQL. (origen: D-01, AGENTS.md raíz)
- La conexión a la base sale de `config.php`; no repitas credenciales en otros archivos. (origen: convención de api/comments.php)
- Todo endpoint responde JSON con un campo `success`. (origen: convención de api/comments.php)
- La fecha de creación la asigna el servidor; nunca la aceptes del cliente. (origen: D-04)
- El contrato de los endpoints (campos, códigos HTTP y mensajes) se copia desde `specs/001-publicar-comentarios/anclas.md` §5. No inventes campos ni variantes nuevas. (origen: devolución Semana 9)
