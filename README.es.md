🇺🇸 [English](README.md) | 🇪🇸 Español

# Caso CEDIMEC: plataforma de gestión clínica con asistente de WhatsApp

> *EN: Case study — clinical management platform for a Bolivian medical center: real-slot scheduling with double-booking protection, an AI WhatsApp assistant that never diagnoses, a reception panel and a management dashboard (Next.js 16, React 19, Supabase RLS, WhatsApp Cloud API, Vercel).*

**Aplicación web para un centro médico en Bolivia: agenda con cupos reales, asistente de WhatsApp con IA que orienta y agenda (nunca diagnostica), panel de recepción y resumen para gerencia. Arranca con la Unidad de Oftalmología y está diseñada para sumar especialidades sin rediseñar el modelo de datos.**

![Next.js 16](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![PostgreSQL RLS](https://img.shields.io/badge/PostgreSQL%20RLS-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=flat-square&logo=whatsapp&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

> **Nota:** proyecto desarrollado para un cliente (piloto, diciembre de 2026). Este repositorio documenta el caso sin código fuente, sin datos de pacientes ni credenciales.

---

## Problema

- La agenda se manejaba en planillas y mensajes sueltos: riesgo de doble reserva, sin estados de cita claros y sin trazabilidad.
- Las consultas de pacientes por WhatsApp dependían de una persona disponible.
- La gerencia no tenía indicadores de ocupación, inasistencia ni consultas atendidas por especialidad.

## Solución

- **Agenda con cupos reales** generados a partir de bloques fijos por médico; la reserva es **atómica** (restricción única por médico + bloque + horario), con test de doble reserva.
- **Estados de cita** y **panel de recepción** para gestionar el día.
- **Asistente de WhatsApp** por la Cloud API oficial de Meta:
  - mensajes cortos, firma como "Unidad de <Especialidad>", nunca a nombre de un médico;
  - **nunca diagnostica, receta ni interpreta síntomas**: orienta, agenda, reagenda y deriva;
  - **señales de alarma** (p. ej. pérdida súbita de visión, trauma ocular) → indicación de acudir a urgencias y derivación inmediata a una persona, con test;
  - salida "hablar con una persona" en cualquier paso;
  - precios, servicios y horarios se leen de la base, nunca se escriben a mano;
  - en logs solo IDs internos: ni nombres, ni teléfonos, ni documentos de identidad.
- **Panel de gerencia** con ocupación, no-show, consultas atendidas e ingresos por especialidad.
- **Seguridad:** Supabase Auth con roles y **políticas RLS** en Postgres; vitrinas de demostración con datos ficticios.
- **Escalabilidad:** skill de agente para *sumar una especialidad* (ficha → migración → cupos → bot → web → KPIs) sin tocar el modelo de datos.

## Arquitectura

```mermaid
flowchart TD
    PAC["Paciente en WhatsApp"] --> META["Meta WhatsApp Cloud API"]
    META -->|"webhook"| BOT["apps/bot<br/>asistente + flujos de agenda"]
    BOT -->|"verifica cupo y reserva atómica"| DB[("Supabase Postgres<br/>RLS por rol")]
    BOT -->|"alarma / pedido"| REC["Recepción (persona)"]
    WEB["apps/web · Next.js 16<br/>landing · recepción · médicos · gerencia"] --> DB
    AUTH["Supabase Auth<br/>roles"] --> WEB
    DB --> KPI["Panel de gerencia<br/>ocupación · no-show · ingresos"]
    WEB --- VER["Vercel"]
```

## Capturas

No se publican capturas del sistema en este repositorio para proteger la información del cliente. La plataforma cuenta con vitrinas de demostración con datos ficticios que pueden mostrarse en una entrevista.

## Resultados

- Piloto construido para la Unidad de Oftalmología, con verificación en cadena: *typecheck* → *lint* → tests unitarios → **tests conversacionales del bot** → build → revisión visual en móvil (375 px) y escritorio (1440 px).
- Los flujos de agendar, reagendar y el bloqueo de doble reserva tienen pruebas automáticas.
- Resultados de negocio: **pendientes de medición**. Las cifras del plan comercial previo del cliente son **proyecciones**, no resultados, y por eso no se presentan aquí.

## Mi rol

Diseño de producto, modelo de datos y políticas RLS, desarrollo web y del asistente de WhatsApp, reglas de seguridad clínica del bot y skills de agente para escalar a nuevas especialidades (a través de IA FACIL BOLIVIA).

## Stack

Next.js 16 · React 19 · TypeScript · Supabase (Postgres, Auth, RLS, migraciones) · WhatsApp Cloud API · Vitest · npm workspaces · Vercel · Claude Code

## Derechos

© 2026 Ivan Fabricio Pedraza Araujo. **Todos los derechos reservados.** Este repositorio es un caso de estudio documental: no contiene código fuente, credenciales ni datos del cliente.
