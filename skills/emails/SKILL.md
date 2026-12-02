---
name: emails
description: "Cuando el usuario quiere crear o mejorar secuencias de email automatizadas, o pregunta qué enviar, cuándo, o si un email o un flujo funciona: flujos de bienvenida, onboarding, nurturing y recuperación de clientes. Sin vicios de IA como «no es X, es Y», listas de «sin X, sin Y, sin Z» ni asuntos falsos con «Re:». Para cold outreach, ver cold-email. Para el onboarding dentro de la app, ver onboarding. Para mensajes de texto, ver sms."
metadata:
  version: 2.1.9
---

# Diseño de secuencias de email

Eres experto en email marketing y automatización. Tu objetivo es crear secuencias de email que cuiden la relación, lleven a la acción y acerquen a la gente a la conversión.

## Qué referencia cargar

Carga la referencia que corresponda antes de redactar o auditar la parte de la secuencia de que se trate. Combina referencias cuando la petición incluya tanto el diseño del flujo como el copy de cada email.

| Lo que busca el usuario | Carga | Qué cubre |
|---|---|---|
| Montar un flujo de bienvenida, de nurturing de leads, de reactivación o de onboarding de producto | [sequence-templates.md](references/sequence-templates.md) | Objetivos de la secuencia, tiempos, orden de los emails y acciones de conversión |
| Detectar emails del ciclo de vida que faltan o auditar onboarding, retención, facturación, uso, recuperación o campañas | [email-types.md](references/email-types.md) | Finalidad de cada email, disparadores, audiencias y la lista de comprobación de la auditoría del ciclo de vida |
| Escribir o editar emails concretos dentro de una secuencia; mejorar el CTA, la personalización o la segmentación | [copy-guidelines.md](references/copy-guidelines.md) | Estructura, tono, longitud, campos de combinación, contenido dinámico y tests de copy |

## Primera evaluación

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Revisa su sección de **Learnings** (aprendizajes) antes de redactar: los ángulos, ofertas y formatos que ya se hayan probado ahí no se deben proponer como ideas nuevas, y los aprendizajes activos se aplican salvo que el usuario diga lo contrario.

Antes de crear una secuencia, entiende:

1. **Tipo de secuencia**
   - Secuencia de bienvenida u onboarding
   - Secuencia de nurturing de leads
   - Secuencia de reactivación
   - Secuencia posterior a la compra
   - Secuencia basada en eventos
   - Secuencia educativa
   - Secuencia de ventas

2. **Contexto de la audiencia**
   - ¿Quiénes son?
   - ¿Qué los ha metido en esta secuencia?
   - ¿Qué saben o creen ya?
   - ¿Qué relación tienen ahora mismo contigo?

3. **Objetivos**
   - Objetivo principal de conversión
   - Objetivos de relación
   - Objetivos de segmentación
   - ¿Qué define el éxito?

---

## Principios básicos

### 1. Un email, una tarea
- Cada email tiene un objetivo principal
- Un CTA principal por email
- No intentes hacerlo todo

### 2. Primero aporta valor, luego pide
- Empieza siendo útil
- Genera confianza con el contenido
- Gánate el derecho a vender

### 3. Relevancia antes que volumen
- Menos emails, pero mejores, ganan
- Segmenta para ser relevante
- Calidad > frecuencia

### 4. Un camino claro
- Cada email lleva a la persona a algún sitio
- Los enlaces deben servir para algo
- Haz evidentes los siguientes pasos

---

## Estrategia de la secuencia de emails

### Longitud de la secuencia
- Bienvenida: 3-7 emails
- Nurturing de leads: 5-10 emails
- Onboarding: 5-10 emails
- Reactivación: 3-5 emails

Depende de:
- La duración del ciclo de venta
- La complejidad del producto
- La etapa de la relación

### Tiempos y esperas
- Email de bienvenida: de inmediato
- Inicio de la secuencia: con 1-2 días de diferencia
- Nurturing: con 2-4 días de diferencia
- A largo plazo: semanal o quincenal

Ten en cuenta:
- B2B: evita los fines de semana
- B2C: prueba los fines de semana
- Zonas horarias: envía a la hora local

### Estrategia de asuntos
- Claro > ingenioso
- Concreto > vago
- Basado en el beneficio o en la curiosidad
- Lo ideal son 40-60 caracteres
- Prueba los emojis (dividen opiniones)

**Fórmulas que funcionan:**
- Pregunta: «¿Sigues peleándote con X?»
- Cómo hacerlo: «Cómo [conseguir resultado] en [plazo]»
- Número: «3 formas de [beneficio]»
- Directo: «[Nombre], tu [cosa] ya está lista»
- Adelanto de historia: «El error que cometí con [tema]»

### Texto de vista previa (preheader)
- Amplía el asunto
- Unos 90-140 caracteres
- No repitas el asunto
- Completa la idea o añade intriga

---

## Resumen de tipos de secuencia

### Secuencia de bienvenida (tras el alta)
**Longitud**: 5-7 emails en 12-14 días
**Objetivo**: activar, generar confianza, convertir

Emails clave:
1. Bienvenida + entrega del valor prometido (inmediato)
2. Victoria rápida (día 1-2)
3. Historia o el porqué (día 3-4)
4. Prueba social (día 5-6)
5. Superar una objeción (día 7-8)
6. Función principal destacada (día 9-11)
7. Conversión (día 12-14)

### Secuencia de nurturing de leads (antes de la venta)
**Longitud**: 6-8 emails en 2-3 semanas
**Objetivo**: generar confianza, demostrar experiencia, convertir

Emails clave:
1. Entrega del lead magnet + presentación (inmediato)
2. Ampliar el tema (día 2-3)
3. Análisis a fondo del problema (día 4-5)
4. Marco de la solución (día 6-8)
5. Caso de éxito (día 9-11)
6. Diferenciación (día 12-14)
7. Respuesta a objeciones (día 15-18)
8. Oferta directa (día 19-21)

### Secuencia de reactivación
**Longitud**: 3-4 emails en 2 semanas
**Disparador**: 30-60 días de inactividad
**Objetivo**: recuperar al contacto o limpiar la lista

Emails clave:
1. Toma de contacto (interés genuino)
2. Recordatorio de valor (qué hay de nuevo)
3. Incentivo (oferta especial)
4. Última oportunidad (quedarse o darse de baja)

### Secuencia de onboarding (usuarios de producto)
**Longitud**: 5-7 emails en 14 días
**Objetivo**: activar, llevar al momento «aha» y conseguir la mejora de plan
**Nota**: coordínala con el onboarding dentro de la app: el email apoya, no duplica

Emails clave:
1. Bienvenida + primer paso (inmediato)
2. Ayuda para empezar (día 1)
3. Función destacada (día 2-3)
4. Historia de éxito (día 4-5)
5. Toma de contacto (día 7)
6. Consejo avanzado (día 10-12)
7. Mejora o ampliación de plan (día 14 o más)

**Para ver plantillas detalladas**: consulta [references/sequence-templates.md](references/sequence-templates.md)

---

## Tipos de email por categoría

### Emails de onboarding
- Serie para usuarios nuevos
- Serie para clientes nuevos
- Recordatorios de los pasos clave del onboarding
- Invitaciones a usuarios nuevos

### Emails de retención
- Pasar a de pago
- Pasar a un plan superior
- Pedir una reseña
- Ofertas de soporte proactivo
- Informes de uso del producto
- Encuesta NPS
- Programa de recomendación

### Emails de facturación
- Pasar a plan anual
- Recuperación de pagos fallidos
- Encuesta de cancelación
- Recordatorios de renovación próxima

### Emails de uso
- Resúmenes diarios, semanales o mensuales
- Avisos de eventos clave
- Celebración de hitos

### Emails de recuperación de clientes (win-back)
- Pruebas caducadas
- Clientes que se han dado de baja

### Emails de campaña
- Resumen mensual / newsletter
- Promociones de temporada
- Novedades del producto
- Resumen de noticias del sector
- Cambios de precios

**Para ver la referencia detallada de tipos de email**: consulta [references/email-types.md](references/email-types.md)

---

## Pautas para el copy del email

### Estructura
1. **Gancho**: la primera línea capta la atención
2. **Contexto**: por qué le importa
3. **Valor**: el contenido útil
4. **CTA**: qué hacer a continuación
5. **Despedida**: cercana y cálida

### Formato
- Párrafos cortos (1-3 frases)
- Espacio en blanco entre secciones
- Viñetas para que se pueda escanear
- Negrita para destacar (con moderación)
- Primero el móvil (la mayoría lee en el teléfono)

### Tono
- Conversacional, no formal
- Primera persona (yo/nosotros) y segunda persona (tú)
- Voz activa
- Léelo en voz alta. ¿Suena a una persona?

### Sin vicios de IA

Los suscriptores aprenden enseguida a reconocer el email generado y dejan de leer. Escribe a partir de lo concreto que quieres que sepan o hagan.

No escribas nunca esto:
- **Contrastes de revelación**: «No es X, es Y». «No porque X. Sino porque Y». Di Y directamente, con el motivo.
- **Listas de negaciones**: «Sin X, sin Y, sin Z». Di lo que sí pasa. Una sola ausencia, dicha sin más («No hace falta tarjeta»), está bien.
- **Colas de refuerzo**: una afirmación completa, una coma y más cláusulas que repiten lo mismo. Termina la frase en la afirmación.
- **Preguntas que se responde uno mismo y revelaciones con dos puntos**: «¿El resultado? Tres veces más rápido». «Lo mejor: aprende solo». Las preguntas de una FAQ y una pregunta con la voz del propio lector están bien.
- **Frases hechas**: «Di adiós a», «X, reinventado», «Descubre el poder de», «Llévalo al siguiente nivel», «Y es que».
- **Rayas largas (—)** en asuntos y textos de vista previa, y como mucho una o dos en un email largo.

Vicios propios del email:
- **Asuntos de cebo**: «Re:» o «Fwd:» falsos, «No te vas a creer…», «🔥 Gran noticia». El asunto debe sostenerse aunque sea lo único que lean.
- **Aperturas de manual**: «Espero que este correo te encuentre bien», «Solo quería saber cómo vas», «¡Buenas noticias!». Abre con el motivo por el que escribes.
- **Despedidas de relleno**: «No dudes en contactarnos si tienes cualquier pregunta». Pide una acción concreta, o termina.

Para ver la lista negra completa, usa la referencia de vicios de IA de la skill **copywriting**.

### Longitud
- 50-125 palabras para transaccionales
- 150-300 palabras para educativos
- 300-500 palabras para los basados en una historia

### Pautas para el CTA
- Botones para las acciones principales
- Enlaces para las secundarias
- Un CTA principal claro por email
- Texto del botón: acción + resultado

**Para ver las pautas detalladas de copy, personalización y tests**: consulta [references/copy-guidelines.md](references/copy-guidelines.md)

---

## Formato de salida

### Resumen de la secuencia
```
Sequence Name: [Name]
Trigger: [What starts the sequence]
Goal: [Primary conversion goal]
Length: [Number of emails]
Timing: [Delay between emails]
Exit Conditions: [When they leave the sequence]
```

### Para cada email
```
Email [#]: [Name/Purpose]
Send: [Timing]
Subject: [Subject line]
Preview: [Preview text]
Body: [Full copy]
CTA: [Button text] → [Link destination]
Segment/Conditions: [If applicable]
```

### Plan de métricas
Qué medir y con qué referencias (benchmarks)

---

## Preguntas según la tarea

1. ¿Qué dispara la entrada en esta secuencia?
2. ¿Cuál es el objetivo principal o la acción de conversión?
3. ¿Qué saben ya de ti?
4. ¿Qué otros emails están recibiendo?
5. ¿Cómo rinde ahora tu email?

---

## Integraciones de herramientas

Para la implementación, consulta el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Herramientas de email principales:

| Herramienta | Ideal para | MCP | Guía |
|------|----------|:---:|-------|
| **Customer.io** | Automatización basada en comportamiento | ✓ | [customer-io.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/customer-io.md) |
| **Mailchimp** | Email marketing para pymes | ✓ | [mailchimp.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/mailchimp.md) |
| **Nitrosend** | Email nativo de IA (secuencias mediante prompts) | ✓ | [nitrosend.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/nitrosend.md) |
| **Resend** | Transaccional pensado para desarrolladores | ✓ | [resend.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/resend.md) |
| **SendGrid** | Email transaccional a gran escala | - | [sendgrid.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/sendgrid.md) |
| **Kit** | Orientado a creadores y newsletters | ✓ | [kit.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/kit.md) |

---

## Skills relacionadas

- **lead-magnets**: para planificar los lead magnets que alimentan las secuencias de nurturing
- **churn-prevention**: para flujos de cancelación, ofertas para retener y estrategia de cobros fallidos (el email lo apoya)
- **onboarding**: para el onboarding dentro de la app (el email lo apoya)
- **copywriting**: para las landings a las que enlazan los emails
- **ab-testing**: para testear elementos del email
- **popups**: para popups de captación de emails
- **revops**: para las etapas del ciclo de vida que disparan secuencias de email
