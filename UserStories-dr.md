Paquete de Definición de Producto y Desarrollo Ágil: LTI ATS
Fecha: 29 de Noviembre de 2025

Estado: `Ready for Refinement`

Basado en: Documentación LTI-DR v1.0

---

1. Historias de Usuario (High Priority)
Selección de las 3 historias fundamentales que atacan directamente la Propuesta de Valor Única (Colaboración, Automatización, IA).

US-01: Colaboración en Tiempo Real en Perfil de Candidato

Título: Comentar y mencionar usuarios en el timeline del candidato.

Narrativa:

Como Recruiter o Hiring Manager,

Quiero agregar comentarios y mencionar a mis colegas (usando @mención) directamente en el perfil de un candidato,

Para obtener feedback rápido y centralizar la discusión sin depender de correos externos o hilos de chat perdidos.

Criterios de Aceptación (Gherkin):

• Scenario 1: Comentario exitoso con mención

  • Given que estoy visualizando el detalle de una aplicación de un candidato.

  • When escribo un comentario en el área de actividad e incluyo "@Laura".

  • Then el comentario se guarda en el `ACTIVITY_LOG` y aparece instantáneamente en el timeline.

  • And el usuario "Laura" recibe una notificación en el sistema y por email.

• Scenario 2: Actualización en tiempo real

  • Given que dos usuarios están viendo el mismo candidato.

  • When el Usuario A publica un comentario.

  • Then el Usuario B ve aparecer el comentario automáticamente sin recargar la página (WebSocket).

Recursos (Assets):

• UI Reference: Sección 2.1 (Colaboración en tiempo real).

• Architecture: Componente `Notification & Collaboration Service` (Sección 6.1).

Notas Técnicas:

• Frontend: Implementar editor de texto enriquecido ligero. Usar WebSockets para el "Live Mode".

• Backend: Endpoint `POST /api/v1/comments`. Parsear el body para detectar `@user_id`.

• Datos: Insertar en tabla `COMMENT` (ver ERD 5.1). Publicar evento en Message Bus para el servicio de Notificaciones.

---

US-02: Configuración de Reglas de Automatización (No-Code)

Título: Crear regla de automatización basada en cambio de etapa.

Narrativa:

Como Administrador de HR (HR Admin),

Quiero configurar una regla visual que diga "Si el candidato pasa a la etapa 'Oferta', enviar email de bienvenida",

Para eliminar tareas manuales repetitivas y asegurar que ningún candidato se quede sin respuesta.

Criterios de Aceptación (Checklist):

• El usuario puede seleccionar un "Disparador" (Trigger) desde una lista (ej. `stage_changed`).

• El usuario puede definir condiciones (ej. `job_department == 'Engineering'`).

• El usuario puede seleccionar una "Acción" (ej. `send_email`).

• El sistema valida que la plantilla de email exista antes de guardar.

• La regla se guarda con estado `active` por defecto.

Recursos (Assets):

• Flow: Diagrama de casos de uso 4.3.

• Architecture: `Automation Engine` en Diagrama C4 Nivel 2.

Notas Técnicas:

• Modelo de Datos: Guardar la lógica en `AUTOMATION_RULE` usando campos JSON (`trigger_definition`, `actions_definition`).

• Validación: El backend debe validar la estructura del JSON para evitar reglas corruptas que rompan el worker de ejecución.

---

US-03: Visualización de Score de IA en Kanban

Título: Visualizar sugerencia de priorización (Fit Score) en el Pipeline.

Narrativa:

Como Recruiter,

Quiero ver un puntaje de ajuste (0-100%) y una etiqueta de recomendación en las tarjetas del tablero Kanban,

Para identificar rápidamente a los candidatos con mayor potencial antes de abrir sus perfiles detallados.

Criterios de Aceptación:

• Visualización: Cada tarjeta de candidato muestra un badge con el `fit_score`.

• Código de colores: Verde (>80%), Amarillo (50-79%), Rojo (<50%).

• Tooltip: Al pasar el mouse sobre el score, mostrar un breve resumen del "Por qué" (generado por `AI Assistant Service`).

• Ordenamiento: Opción para ordenar la columna del Kanban por "Mayor Score".

Recursos (Assets):

• Concept: Sección 1.2 (Propuesta de valor - Sistema vivo).

• Data: Entidad `APPLICATION`, campo `fit_score`.

Notas Técnicas:

• Performance: El score debe estar pre-calculado (o cacheado) en la entidad `APPLICATION`. No calcular en tiempo real al renderizar el tablero para evitar latencia.

---

2. Product Backlog Priorizado (MoSCoW)
Este backlog asegura que el MVP cumpla con la promesa de "ATS del Futuro" pero manteniendo el alcance viable.

---

3. Desglose Técnico: Motor de Automatización (US-02)
He seleccionado la US-02 (Configuración y Ejecución de Automatizaciones) para el desglose detallado.

Arquitectura de la Solución

El frontend enviará una definición JSON de la regla al API Gateway. El `Automation Engine` guardará la regla. Posteriormente, un Listener en el Backend escuchará eventos del `Message Bus` (ej. Kafka) emitidos por el `ATS Core`. Si el evento coincide con una regla activa, se ejecutará la acción.

Listado de Tickets Técnicos

Frontend (React/TypeScript)

• FE-101: UI Builder de Reglas de Automatización

  • Descripción: Crear un formulario dinámico que permita encadenar condiciones ("If this... Then that"). Debe generar un JSON estructurado.

  • Estimación: 5 Puntos.

• FE-102: Panel de Administración de Reglas

  • Descripción: Listado de reglas existentes con toggle para Activar/Desactivar y opciones de Editar/Borrar.

  • Estimación: 2 Puntos.

Backend (Node.js / Go - Automation Engine Service)

• BE-201: API CRUD para `AUTOMATION_RULE`

  • Descripción: Endpoints para crear, leer, actualizar y borrar reglas en la base de datos. Validar schema del JSON de `trigger` y `action`.

  • Estimación: 3 Puntos.

• BE-202: Implementar Event Listener (Message Bus Consumer)

  • Descripción: Servicio worker que se suscribe a tópicos del Message Bus (ej. `ats.candidate.moved`, `ats.application.created`).

  • Estimación: 5 Puntos.

• BE-203: Motor de Evaluación de Reglas (Core Logic)

  • Descripción: Al recibir un evento, consultar en DB las reglas activas para esa empresa que coincidan con el trigger. Evaluar las condiciones JSON contra el payload del evento.

  • Estimación: 13 Puntos.

• BE-204: Ejecutor de Acciones (Action Dispatcher)

  • Descripción: Si la regla evalúa `true`, ejecutar la acción definida (ej. llamar a `Email Service` o actualizar DB via API interna). Registrar resultado en `AUTOMATION_EXECUTION`.

  • Estimación: 8 Puntos.

Base de Datos & DevOps

• DB-301: Migración de Esquema (Schema Migration)

  • Descripción: Crear tablas `AUTOMATION_RULE` y `AUTOMATION_EXECUTION` con índices optimizados para búsquedas por `company_id` y `trigger_type`.

  • Estimación: 1 Punto.

• OPS-401: Configuración de Colas/Tópicos en Message Bus

  • Descripción: Configurar los tópicos necesarios en Kafka/RabbitMQ y las políticas de retención y Dead Letter Queues (DLQ) para fallos de automatización.

  • Estimación: 3 Puntos.

---

4. Especificación de Interfaz: Automation & Events
Contexto: El `ATS Core` emite eventos de dominio al Message Bus. El `Automation Engine` escucha estos tópicos.

1. Estándar de Mensajería (Event Envelope)

```

{

  "specversion": "1.0",

  "type": "com.lti.ats.domain_entity.event_type",

  "source": "/services/ats-core",

  "id": "a1b2c3d4-e5f6-...",

  "time": "2025-11-29T14:30:00Z",

  "datacontenttype": "application/json",

  "data": { ... }

}

```

2. Definición de Payloads de Eventos (Triggers)

A. Evento: Nuevo Candidato Aplicó (`ats.application.created`)

```

{

  "type": "com.lti.ats.application.created",

  "data": {

    "company_id": "550e8400-...",

    "application_id": "78901234-...",

    "candidate": { "email": "ana.garcia@email.com", ... },

    "job_opening": { "title": "Senior Frontend Engineer", ... }

  }

}

```

B. Evento: Cambio de Etapa en Pipeline (`ats.application.stage_changed`)

```

{

  "type": "com.lti.ats.application.stage_changed",

  "data": {

    "transition": {

      "from_stage": { "name": "Screening" },

      "to_stage": { "name": "Technical Interview" }

    }

  }

}

```

3. Esquema de Configuración de Reglas (JSON Schema)

Objeto JSON almacenado en `trigger_definition` y `actions_definition`:

```

{

  "rule_name": "Enviar Prueba Técnica - Ingeniería",

  "is_active": true,

  "trigger": {

    "event_type": "com.lti.ats.application.stage_changed",

    "conditions": {

      "operator": "AND",

      "clauses": [

        { "field": "data.job_opening.department", "operator": "EQUALS", "value": "Engineering" },

        { "field": "data.transition.to_stage.name", "operator": "EQUALS", "value": "Technical Interview" }

      ]

    }

  },

  "actions": [

    {

      "order": 1,

      "type": "send_email",

      "config": {

        "template_id": "tpl_tech_test_01",

        "recipient": "{{data.candidate.email}}"

      }

    }

  ]

}

```