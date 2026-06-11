# Propuesta de SaaS: Sistema Digital para Peluquerias Caninas

## Proposito
Desarrollar una plataforma SaaS por suscripcion que permita a los alumnos operar su negocio con un sistema digital integral, con foco en **atencion automatizada en WhatsApp mediante IA**, organizacion, seguimiento y medicion de resultados.

## Resultado esperado para el alumno
Un sistema que:
- Responde consultas en segundos con un agente IA.
- Filtra clientes (zona, tamano, servicio) y precalifica.
- Gestiona agenda y confirma turnos.
- Pide resenas y activa rebooking automatico.
- Mide el rendimiento digital sin planillas manuales.

## Problemas que resuelve
- Respuesta lenta o desordenada en WhatsApp.
- Consultas sin cierre por falta de filtro.
- Falta de seguimiento y rebooking.
- Caos en la gestion de clientes y contenidos.
- Ausencia de medicion real del canal digital.

## Propuesta de valor (resumen)
"Tu peluqueria canina operando con un asistente IA en WhatsApp, que filtra, agenda, confirma y hace seguimiento; mientras el sistema mide resultados y ordena la operacion digital."

---

# Arquitectura del sistema (vision general)

## Modulos core
1. **Agente IA de WhatsApp (core diferenciador)**
   - Responde 24/7 preguntas frecuentes.
   - Filtra por zona, tamano, servicio y urgencia.
   - Cotiza segun tablas configuradas (rangos por tamano/manto).
   - Agenda turnos si hay disponibilidad.
   - Escala a humano si detecta objecion o duda critica.

2. **CRM simple y tablero de clientes**
   - Registro automatico de leads.
   - Estados: Nuevo, Cotizado, Reservado, No cierra, Rebooking.
   - Historial por cliente/mascota.

3. **Agenda inteligente**
   - Bloques por tamano/manto.
   - Confirmaciones automaticas.
   - Recordatorios 24 hs antes.
   - Reprogramaciones guiadas.

4. **Seguimiento y rebooking**
   - Secuencias post-servicio (resena + rebooking).
   - Recordatorios por semanas segun tipo de perro.

5. **Reputacion y prueba social**
   - Envio de links a GBP.
   - Captura de testimonios.
   - Biblioteca de antes/despues ordenada.

6. **Panel de metricas**
   - Consultas por canal.
   - Tasa de reserva.
   - Tiempo de respuesta.
   - Costo por lead (si hay ads).

---

# Experiencia del usuario (alumno)

## Onboarding inicial
- Cargar zona de atencion.
- Definir servicios, precios y rangos.
- Configurar disponibilidad.
- Cargar mensajes base y tono.
- Conectar WhatsApp.

## Operacion diaria
- El agente IA atiende consultas.
- El panel muestra leads nuevos y turnos.
- El alumno solo entra en casos complejos o cierres.
- El sistema envia resenas y rebooking.

---

# Agente IA en WhatsApp (detalle)

## Flujos principales
1. **Consulta inicial**
   - Preguntas clave: zona, tamano, servicio.
   - Filtra si la zona no aplica.
   - Entrega precio desde y tiempos.

2. **Reserva**
   - Muestra disponibilidad.
   - Confirma turno.
   - Pide datos del cliente y mascota.

3. **Post-servicio**
   - Pide resena.
   - Sugiere proximo turno.

4. **Referidos**
   - Ofrece beneficio simple.
   - Registra referido.

## Controles de calidad
- Escalar a humano si:
  - Cliente reclama o esta molesto.
  - Pide servicios no ofrecidos.
  - Sale del guion o hay duda legal.

---

# Integraciones clave

## Obligatorias
- WhatsApp Business API.
- Calendario (Google Calendar o interno).
- Google Business Profile (links y reseñas).

## Opcionales
- Meta Ads (importar costos y consultas).
- Google Ads (importar CPL).
- Zapier/Make para automatizaciones.
- Pasarelas de pago (seña o reserva).

---

# Producto: MVP vs Version 1

## MVP (3-5 semanas)
- Agente IA WhatsApp con flujo de consulta + filtro.
- Registro de leads automatico.
- Tablero simple de clientes.
- Envio de resena post-servicio.

## Version 1 (8-12 semanas)
- Agenda completa + confirmaciones.
- Rebooking automatico.
- Panel de metricas.
- Biblioteca de activos (antes/despues).

---

# Modelo de negocio (suscripcion)

## Plan Basico
- Agente IA con limite de consultas.
- CRM simple.
- Tablero de leads.

## Plan Pro
- Agenda + confirmaciones.
- Rebooking automatico.
- Panel de metricas.

## Plan Elite
- Integraciones ads.
- Reportes avanzados.
- Soporte prioritario.

---

# Diferenciadores clave
- Especializacion vertical (peluquerias caninas).
- IA entrenada con lenguaje del rubro.
- Enfocado en conversion por WhatsApp.
- Sistema completo, no solo chatbot.

---

# Riesgos y mitigaciones
- **Dependencia de WhatsApp API**: proveedor estable + fallback.
- **Errores de IA**: guiones cerrados + reglas de escalado.
- **Baja adopcion**: onboarding guiado y plantillas pre-cargadas.

---

# KPIs del SaaS
- % consultas resueltas por IA.
- Tiempo medio de respuesta.
- Tasa de reserva.
- Rebooking a 4-6 semanas.
- Resenas generadas por mes.

---

# Roadmap sugerido
1. MVP funcional en 4 semanas.
2. Piloto con 5-10 alumnos.
3. Ajustes por feedback.
4. Lanzamiento oficial.

---

# Mensaje de venta para alumnos
"Tu negocio funciona con un asistente IA que atiende, filtra y agenda en WhatsApp. Vos te ocupas del servicio, el sistema se ocupa del resto."

---

# Documento tecnico (arquitectura, APIs y stack)

## Alcance tecnico
Documento tecnico para implementar el SaaS con foco en WhatsApp + IA, multi-tenant, seguro y escalable.

## Principios de diseno
- WhatsApp-first y mobile-first.
- Multi-tenant desde el dia 1.
- IA con reglas + handoff humano.
- Observabilidad y medicion en tiempo real.
- Seguridad por defecto (2FA, roles, logs).

## Arquitectura de alto nivel
```text
WhatsApp API -> Webhook Ingest -> Orquestador -> Motor IA -> Servicios Core
                                              -> Cola de eventos -> Workers
                                              -> Base de datos
                                              -> Storage de activos
Panel Web (Admin/Alumno) <-> API Gateway <-> Servicios Core
```

## Servicios principales
| Servicio | Responsabilidad | Nota tecnica |
|---|---|---|
| Webhook Ingest | Recibe mensajes de WhatsApp | Valida firma y deduplica |
| Orquestador | Controla flujos y estados | Reglas + IA |
| Motor IA | NLU, respuestas, herramientas | Prompt library |
| CRM | Leads, clientes, mascotas | Multi-tenant |
| Agenda | Turnos y disponibilidad | Bloques por tamano |
| Notificaciones | Recordatorios y follow-up | WhatsApp + email |
| Reputacion | Resenas y testimonios | GBP link |
| Analytics | Metricas y reportes | Tablero |
| Auth/RBAC | Accesos y permisos | Roles |
| Assets | Fotos antes/despues | Storage |

## Stack tecnico recomendado
| Capa | Opcion base | Opcion pro |
|---|---|---|
| Frontend | React + Vite | Next.js |
| Backend API | Node.js + Express | Node.js + NestJS |
| IA Orquestacion | Node/Python service | Python + FastAPI |
| Base de datos | PostgreSQL | PostgreSQL + Read replica |
| Cache/Queue | Redis | Redis + BullMQ |
| Storage | S3 compatible | S3 + CDN |
| Observabilidad | Logs + Sentry | Sentry + Grafana |
| Infra | VPS | AWS/GCP |

## Integraciones externas
| Integracion | Uso | Nota |
|---|---|---|
| WhatsApp Business API | Mensajes bidireccionales | Meta Cloud o provider |
| Google Calendar | Agenda y recordatorios | Sincronizacion |
| Google Business Profile | Link de resenas | Captura de pruebas |
| Meta Ads | Costos y consultas | Opcional |
| Google Ads | CPL y busquedas | Opcional |
| Pagos | Senas y reservas | Stripe/Mercado Pago |

## Modelo de datos (minimo viable)
| Entidad | Campos clave |
|---|---|
| Tenant | id, nombre, zona, plan |
| User | id, tenant_id, rol |
| Client | id, nombre, telefono, zona |
| Pet | id, client_id, tamano, manto |
| Lead | id, canal, estado, origen |
| Conversation | id, lead_id, estado |
| Message | id, conversation_id, direction |
| Appointment | id, client_id, fecha, estado |
| Service | id, nombre, duracion |
| PriceRule | id, servicio, rango, precio |
| ReviewRequest | id, client_id, estado |
| Referral | id, from_client, to_client |
| Asset | id, tipo, url, tags |

## Eventos y flujos (event-driven)
- lead.created
- lead.qualified
- appointment.created
- appointment.confirmed
- appointment.reminder_sent
- review.requested
- review.received
- referral.created
- campaign.metrics_ingested

## API interna (REST)
```text
POST   /v1/leads
GET    /v1/leads
POST   /v1/appointments
PATCH  /v1/appointments/:id
POST   /v1/messages/send
POST   /v1/reviews/request
GET    /v1/metrics/summary
POST   /v1/assets
GET    /v1/assets
```

## Webhooks entrantes
```text
POST /webhooks/whatsapp
POST /webhooks/meta-ads
POST /webhooks/google-ads
```

## IA y orquestacion
- Libreria de prompts por flujo: consulta, filtro, reserva, post-servicio.
- Motor de reglas previo a IA para evitar errores.
- Herramientas disponibles para la IA: buscar disponibilidad, crear turno, enviar resena.
- Memoria corta por conversacion y memoria larga por cliente.

## Handoff humano
- Escalado por palabras clave (queja, problema, reclamo).
- Escalado por baja confianza del modelo.
- Registro del motivo de escalado en el CRM.

## Seguridad y compliance
- Encriptacion TLS en transito.
- Encriptacion en reposo en base y storage.
- Logs de auditoria por usuario.
- RBAC por rol y tenant.
- Politica de retencion de mensajes.

## Observabilidad y metricas tecnicas
- Latencia de respuesta del bot.
- % conversaciones resueltas sin humano.
- Errores de webhook.
- Tasa de caida por paso del flujo.

## Escalabilidad
- Workers para envio masivo.
- Colas para picos de mensajes.
- Rate limits por tenant.

## Plan de despliegue
- Entornos: dev, staging, prod.
- CI/CD con tests automatizados.
- Backups diarios de base y assets.

## QA y pruebas
- Tests de flujos de WhatsApp.
- Tests de regresion por prompt.
- Tests de carga para picos.

## Checklist de lanzamiento tecnico
- Webhooks activos y verificados.
- WhatsApp API con numero aprobado.
- Agenda sincronizada.
- Prompts validados con casos reales.
- Tablero de metricas funcionando.
