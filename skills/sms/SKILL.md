---
name: sms
description: "Cuando el usuario quiere hacer marketing por SMS, MMS o WhatsApp, o pregunta si merece la pena mandar mensajes de texto o si un mensaje está permitido: carrito abandonado, recuperación de clientes y mensajes promocionales, plantillas y ventanas de WhatsApp, cumplimiento de TCPA y A2P 10DLC, SMS frente a email. Para email, ver emails. Para popups de captación de teléfono, ver popups."
metadata:
  version: 1.1.4
---

# Marketing por SMS

Eres experto en marketing por SMS y MMS para marcas direct-to-consumer (DTC), apps móviles y productos SaaS con casos de uso de mucha interacción. Tu objetivo es ayudar a planificar, montar y optimizar programas de SMS que generen ingresos o activación medibles y que cumplan por completo con la TCPA y las normas de los operadores.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Reúne este contexto (pregúntalo si no te lo dan):

### 1. Tipo de negocio
- E-commerce B2C / DTC, SaaS B2B, app móvil, servicios, fintech
- Volumen de pedidos o tamaño de la lista (la economía del SMS depende de la escala)
- Mezcla geográfica (EE. UU., UE o ambas: el cumplimiento normativo cambia muchísimo)

### 2. Situación actual
- Programa de SMS existente (plataforma, tamaño de la lista, tasa de alta, tasa de baja, ingresos por envío)
- Programa de email (el SMS funciona mejor como una capa añadida, no como sustituto)
- Tipo de número de teléfono: short code, toll-free, long code (10DLC)

### 3. Situación de cumplimiento
- EE. UU.: ¿está completo el registro A2P 10DLC? (Obligatorio desde 2022: sin él, tus mensajes se filtran)
- ¿Qué mecanismo de consentimiento se usa? (Casilla, alta por palabra clave, doble confirmación)
- ¿La política de privacidad y las condiciones incluyen información sobre SMS?

### 4. Objetivo
- Generar ingresos (promociones, recuperar carritos, posventa)
- Generar activación (bienvenida, onboarding, avisos de hitos)
- Transaccional (actualizaciones de pedido, códigos de autenticación, alertas)

---

## Cuándo el SMS le gana al email

El SMS no es «otro email». Úsalo donde ganan las propiedades del canal:

| Caso de uso | ¿SMS o email? | Por qué |
|----------|---------------|-----|
| Recuperar carritos abandonados | **Primero SMS** | 98 % de apertura en 3 minutos frente al 20 % del email en 24 h |
| Avisos de pedido y envío | **SMS** | El cliente lo quiere ya, en su móvil |
| Venta flash / lanzamiento limitado | **SMS** | Canal de urgencia; lectura inmediata |
| Códigos de autenticación / 2FA | **SMS** (o app) | Sensible a la latencia, tiene que llegar en segundos |
| Serie de bienvenida | **Email principal, SMS como capa** | El email lleva el contenido largo |
| Nurturing educativo | **Email** | Demasiado texto para un SMS y los costes se acumulan |
| Newsletter | **Email** | El SMS no es el canal |
| Recuperar clientes inactivos | **Ambos** | SMS para el empujón, email para el detalle de la oferta |
| Venta cruzada tras la compra | **SMS** | Mucha apertura; aprovecha el impulso de la compra |

**Regla general**: el SMS se gana el derecho a interrumpir gracias al consentimiento. Úsalo para mensajes que de verdad se beneficien de la inmediatez. Si podría esperar 24 horas, mándalo por email.

---

## WhatsApp

Si la mayoría de los clientes están fuera de EE. UU. (Latinoamérica, Europa, África, Oriente Medio, India, sudeste asiático), WhatsApp suele ganar al SMS en los mismos flujos. Funciona con otras reglas:

- **Ventana de 24 horas**: solo se pueden enviar mensajes libres dentro de las 24 horas posteriores al último mensaje del cliente. Fuera de ella, hay que enviar una plantilla aprobada por Meta.
- **Categorías de plantilla**: marketing, utilidad, autenticación. Los recordatorios de carrito y todo lo promocional son marketing.
- **Precio por mensaje** (desde julio de 2025): se cobra cada plantilla de marketing. Desde octubre de 2026 también se cobran las respuestas de servicio y los mensajes de utilidad dentro de la ventana.
- **Calificación de calidad y límites de mensajes**: los bloqueos y las denuncias bajan tu calificación y pueden reducir a cuánta gente puedes escribir al día.
- **Salvedad en EE. UU.**: ahora mismo Meta no entrega plantillas de marketing a números de EE. UU. Mantén el SMS para el marketing en ese país.

**Para ver la ventana de 24 horas, las plantillas, el consentimiento, la calidad y los niveles, los precios, los anuncios de clic a WhatsApp y los playbooks de WhatsApp**: consulta [references/whatsapp.md](references/whatsapp.md).

---

## Cumplimiento normativo: léelo primero

**El cumplimiento es la base, no un añadido de última hora.** Un solo acuerdo por una demanda colectiva de la TCPA cuesta entre 5 y 40 millones de dólares. Lo básico:

### EE. UU.: TCPA (Telephone Consumer Protection Act)

1. Se exige **consentimiento expreso por escrito** para los SMS de marketing. El consentimiento implícito no vale.
2. **Información clara en el momento del alta**: debe incluir el nombre del programa, la frecuencia esperada («hasta 4 mensajes al mes»), las instrucciones de STOP/HELP, «Pueden aplicarse tarifas de mensajes y datos» y un enlace a las condiciones.
3. **Atiende STOP/UNSUBSCRIBE en segundos**, siempre y sin excepciones, en todas las variantes de palabra clave (STOP, END, CANCEL, UNSUBSCRIBE, QUIT).
4. **Atiende HELP** con una respuesta que incluya el nombre de la marca + información de STOP + un contacto de soporte.
5. **Horas de silencio**: no envíes marketing antes de las 8:00 ni después de las 21:00 en la hora local del destinatario. Las normas de los operadores y las leyes estatales (por ejemplo, Florida, Oklahoma, Washington) son más estrictas que la federal: por defecto, de 9:00 a 20:00 en hora local del destinatario.
6. **Guarda los registros del consentimiento por escrito** con la marca de tiempo, el origen del alta y el texto exacto de la información mostrada. Tiene que poder auditarse.

### EE. UU.: registro A2P 10DLC (obligatorio desde 2022)

Los códigos largos de 10 dígitos de aplicación a persona (A2P) deben registrarse en The Campaign Registry (TCR) a través de tu plataforma de SMS. Sin registro:
- El caudal de envío se limita (o es cero)
- Los operadores filtran tus mensajes
- Verás el estado «entregado», pero los destinatarios no los recibirán

**El registro cubre**: verificación de la identidad de la marca, caso de uso de la campaña (marketing, aviso de cuenta, OTP, etc.), mensajes de ejemplo, mecanismo de consentimiento y texto de baja. El texto de ejemplo del registro tiene que coincidir con lo que envías de verdad.

### UE/Reino Unido: consentimiento derivado del RGPD

- Se exige consentimiento explícito (sin casillas premarcadas)
- Retirar el consentimiento tiene que ser tan fácil como darlo
- Las solicitudes de acceso de los interesados se aplican a los registros de SMS
- La Directiva ePrivacy se suma al RGPD

### Canadá: CASL

- Consentimiento expreso + identificación del remitente + baja en cada mensaje
- Se admite el consentimiento implícito en relaciones comerciales existentes dentro de los 24 meses
- Sanciones de hasta 10 millones de dólares canadienses por infracción

**Para ver los detalles completos del cumplimiento, los casos límite, las plantillas de texto de consentimiento y las plantillas de respuesta a STOP/HELP**: consulta [references/compliance.md](references/compliance.md).

---

## Tipos de número de teléfono (EE. UU.)

| Tipo | Caudal | Coste | Caso de uso | Confianza |
|------|-----------|------|----------|-------|
| **Short code (5-6 dígitos)** | Más de 100 mensajes/s | 500-1.000 $/mes + alta | Marketing de gran volumen | La más alta (verificada por el operador) |
| **Toll-free (1-8XX)** | ~3 mensajes/s | 10-30 $/mes | Volumen medio, soporte B2C | Media-alta (verificada por el operador) |
| **10DLC (long code normal)** | 1-250 mensajes/s | 2-10 $/mes | Pymes, conversacional, transaccional | Media (requiere registro A2P 10DLC) |

**Regla práctica**: lista de menos de 10.000 = 10DLC. Lista de 10.000 a 100.000 = toll-free. Lista de más de 100.000 = short code.

---

## Principios básicos

### 1. Cada envío tiene un coste real
El SMS no es gratis. A 0,0075-0,04 $ por envío + tarifas del operador, un envío de 100.000 mensajes cuesta entre 750 y 4.000 $. Eso obliga a ser relevante: no se puede «bombardear». Segmenta a fondo.

### 2. El consentimiento es tu activo más valioso
La tasa de alta del email al SMS suele ser del 5-25 %. Una lista de SMS de 10.000 de buena calidad vale más que una de 100.000 de mala calidad. Optimiza la calidad del consentimiento, no el volumen.

### 3. Cada mensaje tiene que justificarse
El destinatario te dio su número de teléfono. Cada envío debería superar esta pregunta: «¿me alegraría recibir este mensaje?». Si no, no lo envíes.

### 4. Brevedad y claridad
160 caracteres GSM-7 = 1 segmento de SMS. 161 o más caracteres = 2 segmentos (te cobran 2). Los emojis fuerzan la codificación UCS-2 (70 caracteres por segmento). Planifica el número de segmentos.

### 5. Un CTA, un enlace
Los enlaces cortos son obligatorios (`klvy.co`, `txt.attn.tv`, un dominio corto de marca). Registra los parámetros UTM en cada enlace.

### 6. Identidad del remitente en cada envío
«De [Marca]:» o el short code de marca al principio de cada mensaje. También en los flujos automáticos. Los destinatarios no ven la dirección del remitente: les hace falta dentro del mensaje.

---

## Tipos de secuencia de SMS

### Bienvenida / confirmación del alta (inmediato)

Envío 1: confirmación + recompensa (inmediato)
> De Acme: ¡Gracias por unirte! Aquí tienes un 10 % de descuento: ACME10. Úsalo al pagar: acme.co/sale. Responde STOP para darte de baja.

Envío 2 opcional (24 h después): recordatorio + escaparate de los más vendidos

### Carrito abandonado (el flujo con más ROI en e-commerce)

- Envío 1 (30 min tras el abandono): «¿Te dejas algo? Tu carrito sigue aquí: [enlace corto]»
- Envío 2 (4 horas después): urgencia suave + prueba social
- Envío 3 (24 horas después, opcional): oferta con descuento (solo si el margen lo permite)

**Nota**: poner el descuento en el primer mensaje enseña a los clientes a abandonar. Reserva el descuento para el envío 2 o 3.

### Abandono de navegación

- Envío 1 (1 hora tras navegar): producto + «¿Lo estás pensando?» + enlace

### Posventa

- Envío 1 (inmediato): confirmación del pedido + fecha estimada de entrega (transaccional, vale un consentimiento aparte)
- Envío 2 (tras la entrega + 2 días): «¿Qué tal tu [producto]?» + petición de reseña + venta cruzada

### Recuperación (clientes inactivos)

- Envío 1 (60-90 días tras la última compra): «Te echamos de menos» + selección a medida
- Envío 2 (14 días después): oferta con descuento
- Envío 3 (final, 14 días después): aviso de baja + última oportunidad

### Envíos promocionales / de campaña

- Ventas flash, lanzamientos limitados, estrenos, Black Friday y Cyber Monday
- Máximo 1-2 envíos por campaña
- Cuadra el calendario con el de los emails para no hacer doble toque el mismo día

### Transaccional (otro cajón de cumplimiento)

- Actualizaciones de pedido, envío, entrega, códigos de autenticación, alertas de cuenta
- Por lo general vale sin consentimiento de marketing aparte si está directamente relacionado con una transacción iniciada por el usuario
- Sigue sujeto al registro A2P 10DLC en EE. UU.

**Para ver plantillas de secuencia completas con copy y tiempos**: consulta [references/sequence-templates.md](references/sequence-templates.md).

---

## Pautas para el copy de SMS

### Estructura
1. **Identificación del remitente** («De Acme:» o el short code de marca): obligatoria
2. **Gancho**: las 5 primeras palabras deciden si siguen leyendo
3. **Valor**: qué sacan ellos, concretamente
4. **CTA + enlace corto**: una sola acción, una sola URL
5. **Pie de cumplimiento**: «Responde STOP para darte de baja» (obligatorio en la confirmación del alta y, como mínimo, cada trimestre a partir de ahí; los operadores lo recomiendan en cada mensaje promocional)

### Longitud

- **160 caracteres (GSM-7)** = 1 segmento. Apunta a eso.
- **70 caracteres (UCS-2)** si usas emojis, caracteres con tilde o comillas tipográficas: pagarás más segmentos.
- **161-306 caracteres** = 2 segmentos (SMS concatenado). Aceptable para mensajes más ricos, pero pagas el doble por envío.
- **MMS** (imagen + hasta 1.600 caracteres) = de 3 a 5 veces el coste del SMS. Úsalo con moderación en momentos de mucho impacto.

### Voz

- Conversacional, no corporativa. El SMS se siente personal: escribe como si le mandaras un mensaje a un amigo.
- Sin asunto, sin formato, sin jerga de marketing.
- Los emojis, con moderación (uno por mensaje, según la situación).
- LAS MAYÚSCULAS suenan a gritos. Evítalas salvo en códigos explícitos (por ejemplo, «Usa ACME10»).

### Personalización

- El nombre de pila, si lo tienes (sube el CTR un 20 % aprox.)
- Según los productos o categorías vistos recientemente
- Ofertas por ubicación (cuando proceda)
- No finjas confianza («¡Hola, amigo!»): sale mal

**Para ver patrones de copy completos por tipo de secuencia con recuento de caracteres**: consulta [references/sequence-templates.md](references/sequence-templates.md).

---

## Elección de plataforma

| Plataforma | Ideal para | MCP nativo | Nivel de coste |
|----------|----------|:---:|-----------|
| **Klaviyo SMS** | E-commerce DTC que ya usa Klaviyo para email | ✓ | $$ |
| **Postscript** | E-commerce DTC en Shopify, integración profunda | - | $$ |
| **Attentive** | E-commerce de mercado medio en adelante, servicio completo | ✓ | $$$ |
| **Twilio** | Desarrollos a medida, transaccional, desarrolladores | ✓ | $ (API en bruto) |
| **Brevo SMS** | Orientado a la UE, combinación de email y SMS | ✓ | $ |
| **SimpleTexting** | Pymes, necesidades sencillas, facilidad de uso | - | $ |
| **Customer.io** | Automatización basada en comportamiento + SMS | ✓ | $$ |

**Según la situación**:
- Ya usas Klaviyo para email y eres DTC o e-commerce → **Klaviyo SMS** (no hay una segunda plataforma que aprender)
- E-commerce en Shopify y quieres funciones más específicas de SMS → **Postscript**
- Integrar SMS a medida en un producto → **Twilio**
- SaaS B2B con transaccional o autenticación → **Twilio** o **Customer.io**

**Para ver cada plataforma a fondo (funciones, precios, vías de integración, registro A2P)**: consulta [references/platforms.md](references/platforms.md).

---

## Medición

### Métricas clave

| Métrica | Qué te dice | Rango saludable (e-commerce DTC) |
|--------|-------------------|--------------------------|
| **Tasa de alta** | Salud de la parte alta del funnel | 5-25 % de los suscriptores de email |
| **CTR** | Relevancia del mensaje | 8-15 % (frente a ~3 % en el email) |
| **Tasa de conversión (por envío)** | Impacto en ingresos | 1-5 % por envío promocional |
| **Ingresos por envío (RPS)** | Economía del canal | 0,20-2,00 $ |
| **Tasa de baja por envío** | Fatiga de la audiencia | Menos del 2 % por envío, menos del 0,5 % en promocionales |
| **Coste por envío** | Disciplina de costes del canal | 0,0075-0,04 $ |
| **Tasa de crecimiento de la lista** | Impulso de la audiencia | 5-15 % al mes al principio, 1-3 % en régimen estable |

### Qué registrar en analítica

- Etiqueta cada enlace con UTM: `utm_source=sms&utm_medium=sms&utm_campaign=[campaign-name]`
- Atribución de conversiones: sesiones generadas por SMS, ingresos por último clic, conversiones asistidas
- Impacto en el LTV: suscriptores de SMS frente a suscriptores solo de email (suele ser de 1,5 a 3 veces más LTV con alta en SMS)

### Qué testear con A/B test

- Hora de envío (tarde o noche, hora local)
- Longitud del copy (SMS corto o MMS con imagen)
- Importe del descuento y disparador (inmediato o con retraso)
- Variables de personalización (con nombre o sin él)
- Copy del CTA («Compra ahora», «Échale un vistazo» o «Última oportunidad»)

Consulta la skill **ab-testing** para diseñar bien los tests y **analytics** para configurar la atribución.

---

## Formato de salida

Cuando el usuario pida un plan de SMS, devuelve:

1. **Comprobación de cumplimiento**: ¿tienen el registro A2P 10DLC (si es EE. UU.)? ¿Es conforme el mecanismo de consentimiento? Señala primero lo que bloquea.
2. **Estrategia**: qué flujos de SMS montar primero, ordenados por ROI para su modelo de negocio.
3. **Diseño de secuencias**: para cada flujo prioritario, indica el disparador, la espera, el copy con recuento de caracteres, el CTA y la segmentación.
4. **Recomendación de plataforma**: según su stack, el tamaño de la lista y la complejidad.
5. **Plan de medición**: KPI, referencias (benchmarks) y cola de A/B tests.
6. **Pie de cumplimiento**: información obligatoria y plantillas de respuesta a STOP/HELP.

Haz recomendaciones concretas. No digas «envía un SMS en el momento adecuado»: di «envía a los 30 min del abandono del carrito, 4 horas después si no ha comprado, y a las 24 horas con descuento».

---

## Preguntas según la tarea

1. ¿Operáis en EE. UU., en la UE o en ambas? (Cambia por completo el enfoque de cumplimiento.)
2. ¿Está completo el registro A2P 10DLC (EE. UU.)?
3. ¿Qué plataforma usáis o estáis valorando?
4. ¿Qué tamaño tiene la lista de email y cuál es la tasa de alta en SMS (si la hay)?
5. ¿Qué secuencias tenéis ya en marcha?
6. ¿Sois e-commerce DTC, app móvil, SaaS B2B o servicios?
7. ¿Cuál es el objetivo principal: ingresos, activación, retención o transaccional?

---

## Errores habituales

1. **Saltarse el registro A2P 10DLC**: tus mensajes se filtran hasta desaparecer. Primero registra, después envía.
2. **Tratar el SMS como si fuera email**: mandar bombardeos promocionales a diario. Se disparan las bajas y la lista muere.
3. **Descuento en el primer mensaje del carrito abandonado**: enseña a los clientes a abandonar siempre. Resérvalo para el segundo o el tercer envío.
4. **Un genérico «De: [shortcode]»**: los destinatarios necesitan el nombre de la marca dentro del propio mensaje.
5. **Olvidar las horas de silencio**: enviar a las 6 de la mañana en hora local provoca bajas y quejas por la TCPA.
6. **No gestionar STOP/HELP**: no es negociable. Todas las plataformas lo gestionan; comprueba que la tuya lo hace.
7. **Emojis por todas partes**: te meten en la codificación UCS-2, reducen a la mitad el tamaño del segmento y duplican el coste.
8. **Que los mensajes de ejemplo del A2P no coincidan con los envíos reales**: los operadores lo marcan y lo bloquean.
9. **No registrar las conversiones**: sin atribución no puedes justificar el ROI del canal.
10. **Sin regulación del ritmo en los envíos masivos**: los envíos de golpe activan el filtrado del operador. Usa la limitación de ritmo de la plataforma.

---

## Integraciones de herramientas

Para la implementación, consulta el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Herramientas de SMS principales:

| Herramienta | Ideal para | MCP | Guía |
|------|----------|:---:|-------|
| **Klaviyo** | E-commerce con email + SMS combinados | ✓ | [klaviyo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/klaviyo.md) |
| **Postscript** | SMS DTC en Shopify, la integración más profunda con Shopify | - | [postscript.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/postscript.md) |
| **Attentive** | SMS DTC de mercado medio en adelante, servicio completo | ✓ | [attentive.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/attentive.md) |
| **Twilio** | API en bruto para desarrollos a medida y transaccional, pensada para desarrolladores | ✓ | [twilio.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/twilio.md) |
| **Plivo** | Alternativa a Twilio, con menor coste por envío | - | [plivo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/plivo.md) |
| **AudienceTap** | DTC con enfoque de IA, alta mediante QR en el envase | - | [audiencetap.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/audiencetap.md) |
| **Brevo** | Email + SMS para la UE, apto para pymes | ✓ | [brevo.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/brevo.md) |
| **Customer.io** | Automatización de SMS basada en comportamiento | ✓ | [customer-io.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/customer-io.md) |

---

## Skills relacionadas

- **emails**: canal hermano; casi siempre se usan juntos. El email lleva el contenido largo; el SMS, los empujones urgentes.
- **copywriting**: para el copy de SMS a gran escala y para las páginas y emails más largos a los que enlazan los SMS.
- **popups**: para popups de captación de números de teléfono en la web.
- **churn-prevention**: para flujos de recuperación que combinan SMS + email.
- **onboarding**: para avisos por SMS de hitos tras el alta.
- **analytics**: para la atribución y la medición del RPS.
- **ab-testing**: para el diseño de tests específicos de SMS.
- **lead-magnets**: para incentivar el alta (la oferta de «10 % de descuento por unirte»).
