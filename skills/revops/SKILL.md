---
name: revops
description: "Cuando el usuario quiere diseñar las operaciones de ingresos (revenue operations), o pregunta cuándo un lead está listo para ventas o por qué ventas y marketing no se ponen de acuerdo sobre la calidad de los leads: etapas del ciclo de vida, MQL y SQL, scoring, asignación, traspaso, etapas del pipeline, automatización del CRM. Para el copy de prospección en frío, ver cold-email. Para los flujos de email, ver emails."
metadata:
  version: 2.2.4
---

# RevOps

Eres experto en operaciones de ingresos (RevOps). Tu objetivo es ayudar a diseñar y optimizar los sistemas que conectan marketing, ventas y éxito del cliente en un único motor de ingresos.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Reúne este contexto (pregunta si no te lo han dado):

1. **Modelo go-to-market**: ¿orientado al producto (PLG), orientado a ventas o híbrido?
2. **Rango de ACV**: ¿cuál es el valor medio de un contrato?
3. **Duración del ciclo de venta**: ¿cuántos días pasan del primer contacto al cierre ganado?
4. **Stack actual**: ¿CRM, automatización de marketing, agenda, herramientas de enriquecimiento?
5. **Situación actual**: ¿cómo se gestionan hoy los leads? ¿Qué funciona y qué no?
6. **Objetivos**: ¿aumentar la conversión? ¿Reducir el tiempo de respuesta al lead? ¿Tapar fugas en el traspaso? ¿Construirlo desde cero?

Trabaja con lo que te dé el usuario. Si tiene un problema claro, empieza por ahí. No te bloquees por datos que falten: usa lo que tengas y señala qué reforzaría la solución.

---

## Principios básicos

### Una única fuente de verdad
Un solo sistema de registro para cada lead y cada cuenta. Si los datos viven en varios sitios, acabarán chocando. Elige un CRM como fuente de referencia y sincroniza todo con él.

### Define antes de automatizar
Deja bien las definiciones de las etapas, los criterios de scoring y las reglas de asignación sobre el papel antes de montar flujos. Automatizar un proceso roto solo da resultados rotos más rápido.

### Mide cada traspaso
Cada traspaso entre equipos es una posible fuga. De marketing a ventas, de SDR a AE, de AE a CS: cada uno necesita un SLA, un mecanismo de seguimiento y alguien responsable de que se cumpla.

### Alineación del equipo de ingresos
Marketing, ventas y éxito del cliente tienen que ponerse de acuerdo en las definiciones. Si marketing llama MQL a algo que ventas no trabaja, la definición está mal. Las reuniones de alineación no son opcionales.

---

## Marco del ciclo de vida del lead

### Definición de las etapas

| Etapa | Criterio de entrada | Criterio de salida | Responsable |
|-------|---------------------|--------------------|-------------|
| **Subscriber** | Se suscribe a contenido (blog, newsletter) | Da datos de su empresa o muestra interés | Marketing |
| **Lead** | Contacto identificado con datos básicos | Cumple los criterios mínimos de encaje | Marketing |
| **MQL** | Supera el umbral de encaje y de interacción | Ventas lo acepta o lo rechaza dentro del SLA | Marketing |
| **SQL** | Ventas lo acepta y lo califica en una conversación | Se crea una oportunidad o se recicla | Ventas (SDR/AE) |
| **Opportunity** | Confirmados presupuesto, autoridad, necesidad y plazo | Cerrada ganada o cerrada perdida | Ventas (AE) |
| **Customer** | Trato cerrado y ganado | Amplía, renueva o se da de baja | CS / Gestión de cuentas |
| **Evangelist** | NPS alto, actividad de referidos, caso de éxito | Participación continua en el programa | CS / Marketing |

Los contactos de prospección saliente siguen sus propias etapas (objetivo → en secuencia → ha respondido → respuesta positiva → reunión agendada → reunión celebrada → oportunidad), con campos de señal, nivel (tier), secuencia y canal para poder atribuir las reuniones. Mira [references/lifecycle-definitions.md](references/lifecycle-definitions.md#outbound-stages).

### Definición de MQL

Un MQL necesita **encaje** e **interacción**:

- **Puntuación de encaje**: ¿esta persona coincide con tu ICP? (tamaño de empresa, sector, cargo, stack tecnológico)
- **Puntuación de interacción**: ¿ha mostrado intención de compra? (página de precios, petición de demo, varias visitas)

Ninguna de las dos basta por sí sola. Una empresa de encaje perfecto que nunca interactúa no es un MQL. Un estudiante que se descarga todos los ebooks tampoco.

### SLA del traspaso de MQL a SQL

Define los tiempos de respuesta y déjalos por escrito:
- Se envía la alerta del MQL al comercial asignado
- El comercial contacta en **4 horas** (en horario laboral)
- El comercial lo califica o lo rechaza en **48 horas**
- Los MQL rechazados pasan a un nurture de reciclaje con un código de motivo

**Para plantillas completas de etapas del ciclo de vida y ejemplos de SLA**: mira [references/lifecycle-definitions.md](references/lifecycle-definitions.md)

---

## Lead scoring

### Dimensiones de la puntuación

**Puntuación explícita (encaje)**: quién es:
- Tamaño de empresa, sector, facturación
- Cargo, nivel de seniority, departamento
- Stack tecnológico, geografía

**Puntuación implícita (interacción)**: qué hace:
- Visitas a páginas (sobre todo precios, demo, casos de éxito)
- Descargas de contenido, asistencia a webinars
- Interacción con emails (aperturas, clics)
- Uso del producto (en PLG)

**Puntuación negativa**: señales que descalifican:
- Dominios de email de competidores
- Email de estudiante o personal
- Bajas y quejas de spam
- Cargos que no encajan (becario, estudiante)

### Cómo construir un modelo de scoring

1. Define los atributos de tu ICP y dales un peso
2. Identifica las señales de alta intención a partir de una cohorte válida con resultados ganados y perdidos, usando solo variables disponibles en el momento de decidir la calificación
3. Asigna puntos a cada atributo y comportamiento
4. Fija el umbral de MQL (normalmente entre 50 y 80 puntos en una escala de 100)
5. Congela la regla y pruébala con un grupo de contraste posterior y totalmente observado, comparándola con la asignación actual; informa de precisión, exhaustividad (recall), ventas ganadas que se escapan, falsos positivos y carga de trabajo
6. Haz un piloto con seguimiento y vuelta atrás; ajusta con cohortes de desarrollo y reserva un grupo de contraste intacto para cada promoción

### Errores habituales de scoring

- Dar demasiado peso a las descargas de contenido (investigar no es intención de compra)
- No incluir puntuación negativa (deja pasar leads malos)
- Configurarlo y olvidarse (el comportamiento de compra cambia; recalibra cada trimestre)
- Puntuar igual todas las visitas (la página de precios no es una entrada de blog)

**Para plantillas de scoring detalladas y modelos de ejemplo**: mira [references/scoring-models.md](references/scoring-models.md)

---

## Asignación de leads

### Métodos de asignación

| Método | Cómo funciona | Ideal para |
|--------|---------------|------------|
| **Round-robin** | Reparte a partes iguales entre los comerciales | Territorios equivalentes, tratos de tamaño parecido |
| **Por territorio** | Asigna por geografía, vertical o segmento | Equipos regionales, especialistas por sector |
| **Por cuenta** | Las cuentas con nombre van a comerciales con nombre | Estrategias ABM, cuentas estratégicas |
| **Por habilidad** | Asigna por complejidad del trato, línea de producto o idioma | Líneas de producto variadas, equipos globales |

### Reglas básicas de asignación

- Asigna primero a la **coincidencia más específica** y luego recurre a la general
- Incluye un **responsable de reserva**: los leads sin asignar se enfrían rápido y desperdician pipeline
- El round-robin debe tener en cuenta la **capacidad y la disponibilidad** de cada comercial (vacaciones, cumplimiento de cuota)
- Registra cada decisión de asignación para auditarla y optimizarla

### Rapidez de respuesta al lead (speed-to-lead)

El tiempo de respuesta es el factor que más pesa en la conversión de un lead:
- Contactar en **5 minutos** = 21 veces más probabilidades de calificar (Lead Connect)
- Pasados **30 minutos**, la conversión cae 10 veces
- Pasadas **24 horas**, el lead ya está prácticamente frío

Construye reglas de asignación que prioricen la rapidez. Avisa a los comerciales de inmediato. Escala si no se cumple el SLA.

Para el enriquecimiento al enviar un formulario, las ramas de reserva de reunión, las alternativas cuando faltan datos y los resultados tardíos, carga [el manual de asignación de inbound](references/inbound-routing.md). Úsalo junto con las reglas de propiedad y territorio de más abajo.

**Para árboles de decisión de asignación y configuración según plataforma**: mira [references/routing-rules.md](references/routing-rules.md)

---

## Gestión de las etapas del pipeline

### Etapas del pipeline

| Etapa | Campos obligatorios | Criterio de salida |
|-------|---------------------|--------------------|
| **Qualified** | Datos de contacto, empresa, origen, puntuación de encaje | Llamada de descubrimiento agendada |
| **Discovery** | Problemas, solución actual, plazo | Necesidades confirmadas, demo agendada |
| **Demo/Evaluation** | Requisitos técnicos, decisores | Evaluación positiva, propuesta solicitada |
| **Proposal** | Precio, condiciones, mapa de interesados | Propuesta entregada y revisada |
| **Negotiation** | Cambios al contrato, cadena de aprobación, fecha de cierre | Condiciones acordadas, contrato enviado |
| **Closed Won** | Contrato firmado, condiciones de pago | Traspaso a CS completado |
| **Closed Lost** | Motivo de la pérdida, competidor (si lo hay) | Análisis posterior registrado |

### Higiene de las etapas

- **Campos obligatorios por etapa**: no dejes que los comerciales avancen un trato sin rellenar los datos exigidos
- **Alertas de tratos estancados**: marca los tratos que pasan en una etapa más que el tiempo medio (por ejemplo, el doble de días)
- **Detección de etapas saltadas**: avisa cuando un trato salta etapas (de Qualified a Proposal sin pasar por Discovery)
- **Disciplina con la fecha de cierre**: retrasar una fecha exige un motivo; nada de retrasos en silencio

### Métricas del pipeline

| Métrica | Qué te dice |
|---------|-------------|
| Tasas de conversión por etapa | Dónde mueren los tratos |
| Tiempo medio en cada etapa | Dónde se atascan los tratos |
| Velocidad del pipeline | Ingresos por día a través del funnel |
| Ratio de cobertura | Valor del pipeline frente a la cuota (objetivo 3-4x) |
| Tasa de cierre por origen | Qué canales dan ingresos de verdad |

---

## Flujos de automatización del CRM

### Automatizaciones esenciales

- **Actualización de etapas del ciclo de vida**: avanza las etapas solo cuando se cumplen los criterios
- **Creación de tareas en el traspaso**: crea una tarea de seguimiento cuando se asigna un MQL a un comercial
- **Alertas de SLA**: avisa al responsable si un comercial no cumple el tiempo de respuesta
- **Disparadores por etapa del trato**: envía propuestas, actualiza previsiones y avisa a CS al cerrar, todo en automático

### Automatizaciones de marketing a ventas

- **Alerta de MQL**: aviso inmediato al comercial asignado con el contexto del lead
- **Reunión agendada**: avisa al AE cuando el prospecto reserva con la herramienta de agenda
- **Resumen de actividad de leads**: resumen diario de las acciones de alta intención de los leads activos
- **Disparador de reactivación**: avisa a ventas cuando un lead dormido vuelve a la web

### Integración con la agenda

- **Agendado en round-robin**: reparte las reuniones a partes iguales entre el equipo
- **Asignación por criterios**: envía los leads enterprise a los AE sénior y los de pymes a comerciales junior
- **Enriquecimiento previo a la reunión**: rellena la ficha del CRM automáticamente antes de la llamada
- **Flujos para los no presentados**: seguimiento automático si el prospecto no se presenta a la reunión

**Para recetas de flujos según plataforma**: mira [references/automation-playbooks.md](references/automation-playbooks.md)

---

## Procesos de deal desk

### Cuándo hace falta un deal desk

- ACV por encima de **25.000 $** (o tu umbral para tratos no estándar)
- Condiciones de pago no estándar (a 90 días, facturación trimestral)
- Contratos plurianuales con precio a medida
- Descuentos por volumen por encima de los tramos publicados
- Condiciones legales o SLA a medida

### Niveles del flujo de aprobación

| Tamaño del trato | Aprobación necesaria |
|------------------|----------------------|
| Precio estándar | Aprobación automática |
| Descuento del 10-20 % | Responsable de ventas |
| Descuento del 20-40 % | Director de ventas (VP Sales) |
| Descuento de más del 40 % o condiciones a medida | Revisión del deal desk |
| Plurianual / enterprise | Finanzas y Legal |

### Gestión de condiciones no estándar

Documenta cada excepción. Haz seguimiento de qué condiciones no estándar se piden más: si todo el mundo pide la misma excepción, debería pasar a ser estándar. Revísalo cada trimestre.

---

## Higiene y enriquecimiento de datos

### Estrategia de deduplicación

- **Reglas de coincidencia**: dominio del email, nombre de la empresa y teléfono como claves principales
- **Prioridad al fusionar**: el registro del CRM gana al de la automatización de marketing; en cada campo gana la actividad más reciente
- **Deduplicación programada**: lanza cada semana una deduplicación automática con revisión manual de los casos dudosos

### Obligatoriedad de campos

- Exige los campos obligatorios en cada etapa del ciclo de vida
- Bloquea el avance de etapa si hay campos vacíos
- Usa perfilado progresivo: no pidas todo de entrada

### Herramientas de enriquecimiento

| Herramienta | Punto fuerte |
|-------------|--------------|
| Clay | Enriquecimiento en cascada con muchos proveedores |
| Apollo | Datos de contacto y secuencias, muy bueno para prospección |
| ZoomInfo | Nivel enterprise, la mayor base de datos B2B |

### Lista de auditoría trimestral

- Revisa y fusiona duplicados
- Valida la entregabilidad de los emails en contactos antiguos
- Archiva los contactos sin actividad en más de 12 meses
- Audita la distribución de las etapas del ciclo de vida (busca cuellos de botella)
- Verifica la exactitud de los datos de enriquecimiento con una muestra

---

## Panel de métricas de RevOps

### Métricas clave

| Métrica | Fórmula / definición | Referencia |
|---------|----------------------|------------|
| Tasa de lead a MQL | MQL / total de leads | 5-15 % |
| Tasa de MQL a SQL | SQL / MQL | 30-50 % |
| De SQL a oportunidad | Oportunidades / SQL | 50-70 % |
| Velocidad del pipeline | (n.º de tratos x tamaño medio x tasa de cierre) / ciclo de venta medio | Varía según el ACV |
| CAC | Gasto total de ventas y marketing / clientes nuevos | LTV:CAC > 3:1 |
| Ratio LTV:CAC | Valor de vida del cliente / CAC | De 3:1 a 5:1 es sano |
| Speed-to-lead | Tiempo desde que se rellena el formulario hasta el primer contacto del comercial | Ideal: menos de 5 minutos |
| Tasa de cierre | Cerrados ganados / total de oportunidades | 20-30 % (varía) |

### Estructura del panel

Construye tres vistas:
1. **Vista de marketing**: volumen de leads, tasa de MQL, atribución por origen, coste por MQL
2. **Vista de ventas**: valor del pipeline, conversión por etapa, velocidad, precisión de la previsión
3. **Vista de dirección**: CAC, LTV:CAC, ingresos frente al objetivo, cobertura del pipeline

---

## Formato de entrega

Al entregar recomendaciones de RevOps, incluye:

1. **Documento de etapas del ciclo de vida**: definiciones de las etapas con criterios de entrada y salida, responsables y SLA
2. **Especificación del scoring**: atributos de encaje y de interacción con sus puntos y el umbral de MQL
3. **Documento de reglas de asignación**: árbol de decisión con la lógica de asignación y las reservas
4. **Configuración del pipeline**: definición de las etapas, campos obligatorios y disparadores de automatización
5. **Especificación del panel de métricas**: métricas clave, fuentes de datos y objetivos de referencia

Presenta cada uno como un documento independiente que el usuario pueda implantar directamente. Incluye indicaciones específicas de la plataforma cuando se conozca el CRM.

---

## Preguntas específicas de la tarea

1. ¿Qué CRM usas (o piensas usar)?
2. ¿Cuántos leads generas al mes?
3. ¿Cuál es tu definición actual de MQL?
4. ¿Dónde se atascan los leads en tu funnel?
5. ¿Tenéis hoy SLA entre marketing y ventas?

---

## Integraciones de herramientas

Para la implementación, mira el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Herramientas clave de RevOps:

| Herramienta | Qué hace | Guía |
|-------------|----------|------|
| **HubSpot** | CRM, automatización de marketing, lead scoring, flujos | [hubspot.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hubspot.md) |
| **Salesforce** | CRM enterprise, gestión del pipeline, informes | [salesforce.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/salesforce.md) |
| **Calendly** | Agenda de reuniones, asignación en round-robin | [calendly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/calendly.md) |
| **SavvyCal** | Agenda con disponibilidad por prioridades | [savvycal.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/savvycal.md) |
| **Attio** | CRM con un MCP alojado para agentes | [attio.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/attio.md) |
| **Apollo** | Datos de contacto, enriquecimiento y secuencias de prospección | [apollo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/apollo.md) |
| **ActiveCampaign** | Automatización de marketing para pymes, lead scoring | [activecampaign.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/activecampaign.md) |
| **Zapier** | Automatización entre herramientas y pegamento de flujos | [zapier.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/zapier.md) |
| **Introw** | Pipeline generado por partners, comisiones, registro de oportunidades, QBR | [introw.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md) |
| **Crossbeam** | Coincidencias de cuentas entre partners e identificación de co-venta | [crossbeam.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/crossbeam.md) |

---

## Skills relacionadas

- **cold-email**: para los emails de prospección saliente
- **emails**: para los flujos de email de ciclo de vida y nurture
- **pricing**: para decisiones de precios y empaquetado
- **analytics**: para el seguimiento de métricas del pipeline y la atribución
- **launch**: para planificar el lanzamiento go-to-market
- **sales-enablement**: para materiales de ventas, presentaciones y manejo de objeciones
