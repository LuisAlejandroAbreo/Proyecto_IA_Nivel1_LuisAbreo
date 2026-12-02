# 🤖 AgendaBot — Bot de Gestión Personal & Empresarial

## _EXAMEN NUEVA FUNCIONALIDAD_

```NOTA: SE DEBE CONSULTAR EN REPORTES LA NUEVA FUNCIONALIDAD QUE PERTENECE A LA OPCION 5```


**_SHEET DEL FLUJO_**: https://docs.google.com/spreadsheets/d/1q4Eg3QBT7f5YLG6gPrtvUWijrvAp8YBctVHkewdZ2Ck/edit?gid=691281315#gid=691281315

> **Sistema de automatización conversacional e intuitivo mediante menús numéricos dirigidos.**  
> Integra Telegram como interfaz de usuario, n8n Community Edition como motor de lógica/orquestación y Google Sheets como base de datos ligera y persistente.

---

## 📋 Índice
- [Visión General](#-visión-general)
- [Principios de Diseño UX/UI](#-principios-de-diseño-uxui)
- [Arquitectura de la Solución](#-arquitectura-de-la-solución)
- [Modelo de Datos (Google Sheets)](#-modelo-de-datos-google-sheets)
- [Flujos y Menús Conversacionales](#-flujos-y-menús-conversacionales)
- [Automatizaciones Obligatorias](#-automatizaciones-obligatorias)
- [Reglas de Validación y Seguridad](#-reglas-de-validación-y-seguridad)
- [Matriz de Pruebas y Evaluación](#-matriz-de-pruebas-y-evaluación)
- [Instalación y Despliegue](#-instalación-y-despliegue)

---

## 🎯 Visión General

**AgendaBot** es un bot conversacional diseñado para eliminar la ambigüedad en la interacción con usuarios. A través de un enfoque basado estrictamente en **menús numéricos y guiados por pasos (Wizard Pattern)**, garantiza una navegación fluida, robusta y libre de errores de interpretación por PLN (Procesamiento de Lenguaje Natural).

```
┌─────────────────┐       ┌────────────────────────┐       ┌──────────────────────┐
│ Telegram Client │ <---> │ n8n Community Edition  │ <---> │  Google Sheets DB    │
│ (User Interface)│       │ (Orchestration & Logic)│       │  (Data Persistence)  │
└─────────────────┘       └────────────────────────┘       └──────────────────────┘
```

---

## ✨ Principios de Diseño UX/UI

Para asegurar la máxima accesibilidad y predictibilidad, cada interacción del bot cumple con 5 pilares fundamentales:

1. 🔢 **Navegación Numérica Estricta:** El usuario siempre interactúa seleccionando opciones numeradas (ej. `1`, `2`, `9`).
2. 💡 **Transparencia Contextual:** El bot siempre explica la pantalla actual, las opciones disponibles y la ruta de navegación.
3. 🎯 **Sugerencia Proactiva:** Cada menú incluye un *tip* u opción recomendada para acelerar el uso.
4. 🚫 **Cero Mapeo Implícito:** El bot **nunca asume la intención** del usuario ni adivina respuestas ambiguas.
5. 🚪 **Salida Universal:** En cualquier punto del flujo se ofrece una opción clara para **Cancelar** o **Volver al Menú Principal**.

---

## 🗄️ Modelo de Datos (Google Sheets)

El almacenamiento se realiza en una hoja de cálculo estructurada con 8 pestañas específicas:

### 1. `CITAS`
| Campo | Descripción |
| :--- | :--- |
| `id_cita` | Identificador único (ej. `CITA-014`) |
| `fecha` | Fecha programada |
| `hora` | Hora de la cita |
| `nombre` | Nombre completo del cliente o usuario |
| `motivo` | Detalle o asunto de la cita |
| `canal` | Opciones de atención: `Presencial`, `Virtual`, `Llamada` |
| `estado` | Estado de la cita: `Pendiente`, `Completada`, `Cancelada`, `Reprogramada` |
| `creado_por` | ID o Username de Telegram del creador |
| `timestamp_creacion` | Marca de tiempo de registro |

### 2. `TAREAS`
| Campo | Descripción |
| :--- | :--- |
| `id_tarea` | Código identificador de la tarea |
| `titulo` | Nombre o descripción corta |
| `prioridad` | Nivel de prioridad: `Alta`, `Media`, `Baja` |
| `estado` | Estado de progreso: `Pendiente`, `En Proceso`, `Completada` |
| `fecha_objetivo` | Fecha límite para completar |
| `creado_por` | Username o ID de Telegram |

### 3. `HABITOS`
| Campo | Descripción |
| :--- | :--- |
| `id_habito` | Identificador del hábito |
| `nombre` | Descripción del hábito |
| `frecuencia` | Frecuencia de ejecución: `Diaria`, `Semanal`, `Días laborables` |
| `hora_recordatorio` | Hora configurada para notificación automática |
| `estado` | Estado de seguimiento: `Activo`, `Pausado` |

### 4. `LISTAS` & `ITEMS_LISTA`

#### **`LISTAS`**
| Campo | Descripción |
| :--- | :--- |
| `id_lista` | Identificador único de la lista |
| `nombre_lista` | Nombre asignado a la lista |
| `tipo` | Categoría o tipo de lista |
| `creado_por` | Username o ID de Telegram |

#### **`ITEMS_LISTA`**
| Campo | Descripción |
| :--- | :--- |
| `id_item` | Identificador del ítem |
| `id_lista` | Identificador de la lista a la que pertenece |
| `item` | Nombre o detalle del elemento |
| `estado` | Estado del ítem: `Pendiente`, `Completado` |

### 5. `USUARIOS`
| Campo | Descripción |
| :--- | :--- |
| `telegram_user` | ID único del usuario en Telegram |
| `nombre` | Nombre de perfil |
| `rol` | Nivel de permisos: `Admin`, `Usuario`, `Invitado` |
| `permitido` | Estado de autorización |

### 6. `LOGS`
* `timestamp`: Fecha y hora exacta del evento.
* `telegram_user`: Usuario que ejecuta la acción.
* `pantalla`: Módulo/Pantalla activa en ese instante.
* `opcion_elegida`: Valor ingresado por el usuario.
* `resultado`: `Éxito`, `Error de Validación`, `Acceso Denegado`, etc.

### 7. `SESSIONS`
* `telegram_user` (PK) | `pantalla_actual` | `paso_actual` | `datos_parciales` (JSON) | `timestamp_ultima_interaccion`

---

## 📱 Flujos y Menús Conversacionales

### Estructura Standard de Mensaje
1. Saludo cercano.
2. Explicación contextual del menú o paso.
3. Listado de opciones numeradas.
4. Recomendación o tip rápido.
5. Instrucción para continuar o cancelar/salir.

---

### 1️⃣ Menú Principal

```text
Hola, soy AgendaBot 👋

Estoy aquí para ayudarte a organizar tus citas, tareas y recordatorios
de forma sencilla y sin complicaciones.

Puedes escribirme en cualquier momento.
Para avanzar, solo tienes que escribir el número de la opción que quieras usar.

Menú principal:
0. Ayuda
1. Agenda (citas)
2. Tareas
3. Recordatorios
4. Hábitos
5. Listas
6. Reportes
7. Configuración
8. Administrador

💡 Tip rápido: escribe solo el número (por ejemplo: 1) y presiona enviar.
👉 Si quieres empezar rápido, te recomiendo la opción 1 (Agenda).
```

---

### 2️⃣ Flujo Guía: Agendamiento de Citas (Paso a Paso)

#### Submenú Agenda
```text
Perfecto, vamos con tu agenda.

¿Qué deseas hacer?

1. Agendar una nueva cita
2. Consultar tu agenda
3. Reprogramar una cita
4. Cancelar una cita
5. Marcar una cita como completada
9. Volver al menú principal
```

#### Paso 1 de 6 — Fecha
```text
Empecemos a crear tu cita.

Paso 1 de 6
¿Cuál es la fecha de la cita?

Formato: YYYY-MM-DD
Ejemplo: 2025-12-20

9. Cancelar
```

#### Paso 2 de 6 — Hora
```text
Paso 2 de 6
¿A qué hora será la cita?

Formato 24 horas (HH:MM)
Ejemplo: 14:30

9. Cancelar
```

#### Paso 3 de 6 — Nombre
```text
Paso 3 de 6
¿A nombre de quién es la cita?

Escribe el nombre completo.

9. Cancelar
```

#### Paso 4 de 6 — Motivo
```text
Paso 4 de 6
Cuéntame brevemente el motivo de la cita.

Ejemplo: Asesoría técnica

9. Cancelar
```

#### Paso 5 de 6 — Canal
```text
Paso 5 de 6
¿Cómo será la atención?

1. Presencial
2. Virtual
3. Llamada
9. Cancelar
```

#### Paso 6 de 6 — Confirmación Final
```text
Revisa la información de tu cita:

📅 Fecha: 2025-12-20
⏰ Hora: 14:30
👤 Cliente: Pedro Gómez
📝 Motivo: Asesoría técnica
💻 Canal: Virtual

¿Qué deseas hacer?
1. Confirmar y guardar
2. Editar información
3. Cancelar
```

#### Mensaje de Confirmación
```text
¡Listo! Tu cita quedó agendada correctamente. 🎉

ID de la cita: CITA-014

¿Qué deseas hacer ahora?
1. Volver a Agenda
2. Ir al menú principal
```

---

### ❌ Manejo de Error (Opción Inválida)
```text
Ups, esa opción no existe en este menú. 😅

Por favor escribe uno de los números que ves en pantalla.

Estás en: Menú principal
Opciones disponibles: 0 al 8
```

---

## ⚙️ Automatizaciones Obligatorias

El backend en **n8n** implementa 5 nodos/sub-flujos indispensables:

1. **Router Principal de Estado:** Evalúa la pantalla y el paso almacenados en `SESSIONS` para dirigir el mensaje recibido a la rama adecuada.
2. **Flujo Guiado Wizard (Agendamiento):** Mantiene el estado persistente paso a paso y empaqueta el objeto JSON parcial hasta su confirmación.
3. **Flujo de Gestión de Tareas:** Permite transicionar tareas de `Pendiente` a `Completada` con actualización directa en Google Sheets.
4. **Resumen Diario Automatizado (Cron Trigger):** Ejecución programada (ej. 08:00 AM) que consulta `CITAS` y `TAREAS` del día y envía un reporte matutino por Telegram.
5. **Auditoría & Logging Centralizado:** Registrar automáticamente en la pestaña `LOGS` cada interacción, error o cambio de estado.

---

## 🔒 Reglas de Validación y Seguridad

- **Teclado / Selección Estricta:** Validación de rango numérico permitido en cada pantalla.
- **Validación Sintáctica:** Formatos estricto para fechas (`YYYY-MM-DD`) y horas (`HH:MM`).
- **No Citas en el Pasado:** Compara `fecha + hora` ingresada contra el `timestamp` actual.
- **Prevención de Overbooking:** Chequea conflictos de horario antes de permitir confirmación (`Paso 6`).
- **Confirmación Obligatoria:** Ninguna escritura permanente ocurre sin paso explícito de confirmación.
- **Control de Acceso (RBAC):** Verificación previa en la tabla `USUARIOS`. Si `permitido == FALSE`, el bot restringe el acceso.

---

## 🧪 Matriz de Pruebas y Evaluación

Para dar por concluida la implementación, el sistema debe pasar el siguiente plan de calidad:

| Categoria de Prueba | Cantidad | Criterio de Éxito |
| :--- | :---: | :--- |
| **Navegación de Menús** | 30 | Respuesta correcta en todas las rutas numéricas válidas |
| **Agendamientos Completos** | 10 | Registro exitoso en Google Sheets con ID correlativo generado |
| **Errores Controlados** | 10 | Manejo elegante de opciones fuera de rango e insumos con mal formato |
| **Recordatorios / Resumen** | 10 | Envío correcto de notificaciones automáticas vía Telegram Trigger |
| **Control de Permisos** | 10 | Bloqueo o habilitación precisa según rol/columna `permitido` |
| **Evidencia Integrada** | 100% | Capturas de pantalla + Registros en la pestaña `LOGS` |

---

## 🚀 Instalación y Despliegue

### 1. Preparar Google Sheets
1. Crea un nuevo libro en Google Drive.
2. Crea las 8 pestañas obligatorias: `CITAS`, `TAREAS`, `HABITOS`, `LISTAS`, `ITEMS_LISTA`, `USUARIOS`, `LOGS`, `SESSIONS`.
3. Configura las cabeceras exactas en la Fila 1 de cada hoja.

### 2. Configurar Bot en Telegram
1. Habla con [@BotFather](https://t.me/BotFather) en Telegram.
2. Crea un nuevo bot con `/newbot`.
3. Guarda el `TELEGRAM_BOT_TOKEN`.

### 3. Importar Flujos en n8n
1. Abre tu instancia de **n8n Community Edition**.
2. Configura las credenciales de **Telegram API** y **Google Sheets API / OAuth2**.
3. Importa el archivo `workflow.json` disponible en este repositorio.
4. Activa los Webhooks y Triggers programados.
