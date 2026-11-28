# Anclas de la App de Comentarios — tabla canónica

Autora: Sofía De León · v1.0 · 2026-11-28
Fuentes: `specs/001-publicar-comentarios/requirements.md` (v0.2), `design.md` (v0.1),
`api/responses.php` y `api/comments.php` (Semana 6), esquema verificado por MCP (Semana 7).

> Para qué sirve: cada vez que un documento (plan, contrato, skill, memoria) cite un ID
> o un mensaje, se copia **desde acá**, no de memoria. Un ID significa siempre lo mismo.

---

## 1. Reglas de negocio (requirements.md §4)

| ID | Nombre | Qué dice |
|---|---|---|
| RN-001 | límite | El contenido de un comentario o de una respuesta tiene entre 3 y 500 caracteres, ambos incluidos. Fuera de ese rango no se guarda. |
| RN-002 | conteo | Los espacios al principio y al final no se cuentan y se quitan antes de guardar. Los espacios internos y los saltos de línea sí cuentan. El límite de 500 es inclusivo: 500 se acepta, 501 no. |
| RN-003 | validez | Un comentario o respuesta vacío, o formado solo por espacios, nunca se guarda. |
| RN-004 | autoría | Todo comentario y toda respuesta se guarda con el nombre de autor (de 2 a 50 caracteres) y con su fecha y hora de creación. Si el nombre está vacío o fuera de ese rango, no se guarda. |
| RN-005 | estructura | Las respuestas tienen un solo nivel: se responde a un comentario, nunca a una respuesta. |
| RN-006 | orden | Los comentarios se muestran del más nuevo al más viejo; las respuestas de cada comentario, de la más vieja a la más nueva. Si dos tienen la misma fecha y hora, se ordenan por orden de llegada. |

**No existen RN-007 ni posteriores.** El conteo por code points es una decisión cerrada en
design.md §5, no una regla nueva.

## 2. Decisiones de diseño (design.md §2)

| ID | Qué decide |
|---|---|
| D-01 | Las reglas se validan en el servidor, no solo en la interfaz. Incluye usar el **texto exacto** del criterio al rechazar. |
| D-02 | Comentario y Respuesta son dos entidades separadas. |
| D-03 | El orden se calcula al consultar, con desempate estable. |
| D-04 | La fecha de creación la asigna el servidor, en hora de Argentina. |
| D-05 | Cada envío se guarda completo o no se guarda nada. |

**Errores frecuentes al citar:** "mensaje de error exacto" es **D-01**, no una RN.
"No se guarda nada si falla" es **D-05**, no una RN.

## 3. Features y criterios (requirements.md §5)

- **F-COM-001** Crear un comentario — CA-1 a CA-6
- **F-COM-002** Listar comentarios — CA-1 a CA-5
- **F-RES-001** Responder a un comentario — CA-1 a CA-5

## 4. Mensajes exactos

Se copian tal cual. No se parafrasean.

### Comentarios (F-COM-001)
| Caso | Texto |
|---|---|
| Éxito | `Tu comentario fue publicado` |
| Más de 500 caracteres | `El comentario no puede superar los 500 caracteres` |
| Vacío o solo espacios | `El comentario no puede estar vacío` |
| Nombre vacío | `Ingresá tu nombre` |
| Nombre fuera de 2–50 | `El nombre debe tener entre 2 y 50 caracteres` |

### Respuestas (F-RES-001)
| Caso | Texto |
|---|---|
| Éxito | `Tu respuesta fue publicada` |
| Más de 500 caracteres | `La respuesta no puede superar los 500 caracteres` |
| Vacío o solo espacios | `La respuesta no puede estar vacía` |
| Menos de 3 caracteres | `La respuesta debe tener entre 3 y 500 caracteres` |
| Nombre vacío | `Ingresá tu nombre` |
| Nombre fuera de 2–50 | `El nombre debe tener entre 2 y 50 caracteres` |
| Comentario padre inexistente | `Comentario no encontrado` |
| ID no numérico | `ID inválido` |

### Listado (F-COM-002)
| Caso | Texto |
|---|---|
| Sin comentarios | `Aún no hay comentarios. ¡Sé el primero!` |

**Estado real:** los textos de F-COM-001 están en la spec pero el POST de `api/comments.php`
todavía devuelve mensajes genéricos (`Comentario publicado correctamente`,
`Por favor completá todos los campos`, `Datos exceden el límite permitido`).
Es la brecha 1 del plan MCP de la Semana 7, sin cerrar. Los textos de F-RES-001 sí están
implementados y verificados.

## 5. Contrato de la API (tal como está implementado)

### POST `api/responses.php`
`Content-Type: application/json`

Request:
```json
{ "comment_id": 5, "author": "Sofía", "content": "Muy buen punto, coincido." }
```

Éxito — **HTTP 200**:
```json
{ "success": true, "message": "Tu respuesta fue publicada", "id": "12" }
```

Error de validación — **HTTP 400**:
```json
{ "success": false, "error": "La respuesta no puede superar los 500 caracteres" }
```

Método distinto de POST — **HTTP 405**: `{ "success": false, "error": "Método no permitido" }`

### GET `api/comments.php`
**No hay un GET en `responses.php`.** Las respuestas vienen anidadas dentro de cada
comentario, decisión tomada en la Semana 6 (se descartó el endpoint separado):

```json
{
  "success": true,
  "comments": [
    { "id": 4, "author": "…", "content": "…", "created_at": "2026-10-17 10:43:47",
      "responses": [ { "id": 1, "comment_id": 4, "author": "…", "content": "…", "created_at": "…" } ] }
  ]
}
```

Orden (D-03, RN-006): comentarios `created_at DESC, id DESC`; respuestas
`created_at ASC, id ASC`.

### Reglas del contrato
- Campos en **inglés** y snake_case: `comment_id`, `author`, `content`, `created_at`.
- Todo endpoint responde JSON con el campo `success` (api/AGENTS.md).
- Conteo por code points: `mb_strlen` en PHP, `[...texto].length` en JS, `CHAR_LENGTH` en
  MySQL. Los tres coinciden. Un emoji de familia cuenta como 5.
- La fecha la asigna el servidor, la interfaz no la envía (D-04).

## 6. Esquema real (verificado por MCP, Semana 7)

Tablas: **`comments`** y **`responses`** (en inglés, no `comentarios`/`respuestas`).

```
comments:  id INT PK AI · author VARCHAR(50) NOT NULL · content VARCHAR(500) NOT NULL
           · created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP
responses: id INT PK AI · comment_id INT NOT NULL (FK → comments.id, ON DELETE RESTRICT)
           · author VARCHAR(50) NOT NULL · content VARCHAR(500) NOT NULL
           · created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP
           · KEY idx_responses_comment_id
```
Charset `utf8mb4`. `@@sql_mode = IGNORE_SPACE` (sin modo estricto). `@@time_zone = SYSTEM`.

## 7. Brechas abiertas (plan MCP, Semana 7)

| # | Qué falta | Estado |
|---|---|---|
| 1 | `comments.php` valida con `strlen` (bytes) y no usa `validation.php`; sin modo estricto, MySQL trunca en silencio | Bloquea |
| 2 | `created_at` acepta NULL y RN-004 exige fecha | Requiere ajuste |
| 3 | `@@time_zone = SYSTEM`; solo `responses.php` fija −03:00 | Requiere ajuste |
| 4 | Mínimos (3 y 2) solo en PHP, sin CHECK en la base | Requiere ajuste |
| 5 | `comments.php` conserva el borrado, que está fuera de alcance en la v1 | No bloquea |
| 6 | Conteo de emojis — **cerrada**: se cuentan code points | Resuelta |

## 8. Cómo citar

- ✅ "RN-004 — el nombre tiene entre 2 y 50 caracteres."
- ✅ "D-05 — si falla la validación, no se guarda nada."
- ❌ "RN-001 (nombre 2–50)" → RN-001 es el límite del **contenido**.
- ❌ "RN-003 (mensaje exacto)" → eso es **D-01**.
- ❌ Inventar un mensaje que no esté en la sección 4 de este documento.
