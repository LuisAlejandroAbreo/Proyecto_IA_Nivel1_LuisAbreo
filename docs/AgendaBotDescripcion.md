# AgendaBot — Documentación del flujo n8n

Bot de Telegram que gestiona **citas, tareas, hábitos, listas y recordatorios**
mediante menús numéricos (sin IA/LLM: toda la lógica es determinista, escrita
en JavaScript). Usa **Google Sheets** como base de datos y mantiene el estado
de conversación de cada usuario en una hoja de sesiones.

## Base de datos (Google Sheets `AgendaBot_DB`)
| Hoja | Contenido |
|---|---|
| `SESSIONS` | Estado de la conversación por usuario (pantalla, paso, datos parciales) |
| `USUARIOS` | Usuarios registrados: nombre, rol (`user`/`admin`), permitido (true/false) |
| `CITAS` | Citas agendadas |
| `TAREAS` | Tareas |
| `HABITOS` | Hábitos y recordatorios recurrentes |
| `LISTAS` / `ITEMS_LISTA` | Listas y sus ítems |
| `LOGS` | Historial de cada interacción (para auditoría/reportes) |

## Flujo 1 — Conversación por Telegram

**Disparador:** `Telegram Trigger` (recibe cualquier mensaje).

1. **Deduplicar Update Telegram** (Code): evita procesar dos veces el mismo
   `update_id` de Telegram (usa memoria estática del workflow).
2. **Normalizar Entrada** (Code): extrae `chat_id`, usuario, nombre, texto del
   mensaje y genera un timestamp en horario de Bogotá.
3. **Leer Sesion / Leer Usuarios / Leer Citas / Leer Tareas / Leer Habitos /
   Leer Listas / Leer Items / Leer Logs** (Google Sheets): leen en paralelo
   todas las hojas necesarias, filtrando la sesión por el usuario actual.
   Cada nodo tiene `continueErrorOutput` para no romper el flujo si falla la
   lectura.
4. **Manejar Error Lectura** (Code) → **Enviar Error Telegram**: rama de
   error si alguna lectura falla; avisa al usuario por Telegram.
5. **Sincronizar Lecturas** (Merge, `chooseBranch`): une las 8 ramas de
   lectura en un solo item antes de continuar.
6. **Motor Determinista** (Code) — **el cerebro del bot**. Sin IA: es una
   máquina de estados escrita a mano que:
   - Valida si el usuario tiene acceso (`permitido`).
   - Reconoce comandos globales (`/start`, "menu", "9" = volver al menú).
   - Según la `pantalla_actual` y `paso_actual` guardados en la sesión,
     interpreta el texto del usuario y avanza por los distintos wizards:
     - **Agenda**: crear cita (6 pasos), consultar, reprogramar, cancelar,
       completar (valida fechas futuras, formato de hora y conflictos de
       horario).
     - **Tareas**: crear (título, prioridad, fecha objetivo), consultar,
       cambiar estado, eliminar.
     - **Hábitos**: crear (nombre, frecuencia, hora), consultar, pausar/
       reactivar, eliminar.
     - **Listas**: crear lista, agregar ítems (varios separados por coma),
       ver lista, marcar/eliminar ítem.
     - **Recordatorios**: resumen de citas de hoy/mañana, tareas próximas y
       hábitos activos.
     - **Reportes**: citas próximos 7 días, tareas por estado, hábitos
       activos, y reporte de uso del bot (solo admin, basado en `LOGS`).
     - **Configuración**: ver perfil, cambiar nombre.
     - **Administrador**: ver usuarios, ver últimos 5 logs, activar/
       desactivar acceso de un usuario, asignar rol de administrador.
   - Genera el texto de respuesta, la siguiente pantalla/paso de sesión, y
     si corresponde, las filas a escribir (`write_target` + `write_rows`).
   - Trunca la respuesta a 3900 caracteres (límite de Telegram: 4096).
7. **Guardar Usuario** → **Guardar Sesion** → **Registrar Log** (Google
   Sheets, upsert): persisten el usuario (auto-registro si es nuevo), el
   nuevo estado de sesión y una entrada en `LOGS` con la interacción.
   Cada nodo tiene una rama de error hacia **Manejar Error Guardado
   Determinista** → **Enviar Error Telegram**.
8. **Expandir Filas** (Code): convierte `write_rows` (array) del Motor
   Determinista en items individuales de n8n, listos para escribir.
9. **Enrutar Escritura** (Switch): según `write_target`, enruta cada fila
   hacia la hoja correspondiente:
   - **Escribir Citas / Tareas / Habitos / Listas / Items / Usuarios**
     (Google Sheets, upsert por ID) — o directo a **Preparar Respuesta** si
     no hay nada que escribir (`write_target = none`).
10. **Preparar Respuesta** (Code): arma `{ output, chat_id }` para el envío.
11. **Enviar Respuesta Telegram**: envía el mensaje al usuario. Si falla →
    **Manejar Error Envio Telegram** → **Enviar Error Telegram**.

## Flujo 2 — Resumen diario automático

**Disparador:** `Cron Resumen Diario` (todos los días a las 8:00 a.m., hora
del servidor).

1. **Leer Citas de Hoy / Leer Tareas Pendientes / Leer Usuarios Permitidos**
   (Google Sheets): obtienen las citas del día, tareas pendientes y usuarios
   con acceso activo.
2. **Unir Datos Resumen** (Merge): combina las 3 lecturas.
3. **Limitar A Un Disparo** (Limit): asegura que el resumen se construya
   una sola vez por ejecución.
4. **Construir Mensaje Resumen** (Code): arma el texto del resumen diario.
5. **Enviar Resumen Telegram**: envía el resumen a los usuarios/chat
   configurado.

## Manejo de errores
Prácticamente cada operación de lectura/escritura en Sheets tiene una rama
de error dedicada (`Manejar Error Lectura`, `Manejar Error Guardado
Determinista`, `Manejar Error Envio Telegram`) que converge en
**Enviar Error Telegram**, garantizando que el usuario siempre reciba una
respuesta aunque algo falle internamente.

## Notas de diseño
- No usa IA: toda la interpretación de comandos es un router de estados
  (`pantalla_actual` + `paso_actual`) codificado a mano en el nodo
  **Motor Determinista**.
- La sesión persiste en Sheets, por lo que el bot es *stateless* entre
  mensajes: cada mensaje se reconstruye leyendo la última sesión guardada.
- Control de acceso por roles (`user`/`admin`) y por bandera `permitido`.