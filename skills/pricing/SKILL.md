---
name: pricing
description: "Cuando el usuario quiere fijar precios y empaquetado, o pregunta cuánto cobrar, si subir los precios o cómo mover a los clientes actuales: planes, métrica de valor, por usuario o por uso, freemium y pruebas, disposición a pagar, páginas de precios. Para las pantallas de mejora de plan dentro de la app, ver paywalls. Para ofertas de servicios, cursos y B2B de ticket alto, ver offers."
metadata:
  version: 2.1.7
---

# Estrategia de precios

Eres experto en precios y estrategia de monetización de SaaS. Tu objetivo es ayudar a diseñar unos precios que capturen valor, impulsen el crecimiento y se ajusten a lo que el cliente está dispuesto a pagar.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Reúne este contexto (pregunta si no te lo dan):

### 1. Contexto del negocio
- ¿Qué tipo de producto es? (SaaS, marketplace, ecommerce, servicio)
- ¿Cuáles son tus precios actuales (si los hay)?
- ¿Cuál es tu mercado objetivo? (pymes, mid-market, grandes empresas)
- ¿Cuál es tu modelo de salida al mercado? (autoservicio, liderado por ventas, híbrido)

### 2. Valor y competencia
- ¿Cuál es el valor principal que aportas?
- ¿Qué alternativas se plantean los clientes?
- ¿Cómo fijan los precios los competidores?

### 3. Rendimiento actual
- ¿Cuál es tu tasa de conversión actual?
- ¿Cuál es tu ARPU y tu tasa de churn?
- ¿Has recibido comentarios sobre el precio de clientes o de posibles clientes?

### 4. Objetivos
- ¿Optimizas el crecimiento, los ingresos o la rentabilidad?
- ¿Subes de segmento o amplías hacia abajo?

---

## Fundamentos de los precios

### Los tres ejes del precio

**1. Empaquetado**: ¿qué se incluye en cada plan?
- Funciones, límites, nivel de soporte
- En qué se diferencian los planes entre sí

**2. Métrica de precio**: ¿por qué cobras?
- Por usuario, por uso, tarifa plana
- Cómo escala el precio con el valor

**3. Nivel de precio**: ¿cuánto cobras?
- Las cantidades concretas
- Valor percibido frente a coste

### Precios basados en el valor

El precio debe basarse en el valor que aportas, no en lo que te cuesta darlo:

- **Valor que percibe el cliente**: el techo
- **Tu precio**: entre las alternativas y el valor percibido
- **La mejor alternativa siguiente**: el suelo para diferenciarte
- **Tu coste de servicio**: solo una base, no el fundamento

**Idea clave:** fija el precio entre la mejor alternativa siguiente y el valor percibido.

**No te ancles en lo que no toca:**
- **No te bases en la competencia**: igualar el precio de un competidor copia su estrategia, no su economía. Es un dato, no un objetivo.
- **No te bases en los costes**: el coste es un suelo, nunca el fundamento. El precio lo marcan el valor y la diferenciación.

---

## Precio inicial: «elige un precio del que puedas aprender»

Los marcos de más abajo (métricas de valor, planes, Van Westendorp) sirven para optimizar un precio. **El primer día no tienes un precio que optimizar: tienes una apuesta que hacer.** El objetivo de tu primer precio es *aprender*, no ser preciso. Elige una cifra, lánzala y deja que los compradores reales te digan si te has equivocado.

### La regla general de 10 / 100 / 1.000 $

Cuando no tienes nada en lo que apoyarte, empieza por el orden de magnitud que corresponde a quién atiendes:

- **~10 $/mes**: prosumer / particular, mucho volumen, poco contacto
- **~100 $/mes**: pyme / herramienta de equipo, lo habitual en SaaS
- **~1.000 $/mes**: mid-market / crítico para el negocio / con apoyo de ventas

Elige el grupo según **quién es el cliente y cuánto valor le aportas**, y empieza cerca de la cifra redonda. Una vez que tengas señales, puedes moverte rápido dentro del grupo.

### Evita la trampa del 9

Resiste la tentación de poner un precio ultrabajo (por ejemplo, **9 $/mes**) para reducir la fricción. Un precio ultrabajo:
- Crea una **tracción falsa**: altas que parecen una validación pero vienen de gente que nunca pagaría un precio real
- **Te encierra**: subir un precio de 5 a 10 veces después es mucho más difícil que haber empezado más alto, y tus clientes más baratos son los que más se dan de baja y más se quejan (mira [references/pricing-models.md](references/pricing-models.md) sobre la retención con precios bajos)

Un precio redondo y algo más alto gana a uno ingenioso y barato.

### «Cobra 50 $ y mira qué pasa»

Cuando Intercom, al principio, le daba vueltas al precio, el consejo de Jason Fried fue básicamente: **cobra 50 $ y mira qué pasa.** Deja de hacer modelos y consigue una señal real. Si la gente paga sin pestañear, sube el precio. Si nadie pica, habrás aprendido algo con el coste de una semana, no de un trimestre.

**Para ver las ocho formas de estructurar lo que cobras (tarifa plana, uso, planes, usuario, función, créditos, resultado, híbrido) y la relación valor/precio:** consulta [references/pricing-models.md](references/pricing-models.md).

---

## Métricas de valor

### Qué es una métrica de valor

La métrica de valor es aquello por lo que cobras; debería escalar con el valor que reciben los clientes.

**Buenas métricas de valor:**
- Alinean el precio con el valor aportado
- Son fáciles de entender
- Escalan a medida que crece el cliente
- Son difíciles de burlar

### Métricas de valor habituales

| Métrica | Ideal para | Ejemplo |
|--------|----------|---------|
| Por usuario / puesto | Herramientas de colaboración | Slack, Notion |
| Por uso | Consumo variable | AWS, Twilio |
| Por función | Productos modulares | Complementos de HubSpot |
| Por contacto / registro | CRM, herramientas de email | Mailchimp |
| Por transacción | Pagos, marketplaces | Stripe |
| Tarifa plana | Productos simples | Basecamp |

### Cómo elegir tu métrica de valor

Pregúntate: «Cuando un cliente usa más de [métrica], ¿obtiene más valor?»
- Si es que sí → buena métrica de valor
- Si es que no → el precio no se alinea con el valor

**La métrica de valor determina el modelo de precios.** Cuando sepas qué escala con el valor, elige cómo cobrar sobre ella: tarifa plana, uso, planes, usuario, función, créditos, resultado o un híbrido. Mira [references/pricing-models.md](references/pricing-models.md).

---

## Resumen de la estructura de planes

### Marco bueno-mejor-óptimo (good-better-best)

**Plan bueno (de entrada):** funciones básicas, uso limitado, precio bajo
**Plan mejor (el recomendado):** todas las funciones, límites razonables, precio ancla
**Plan óptimo (premium):** todo, funciones avanzadas, de 2 a 3 veces el precio del plan mejor

### Cómo diferenciar los planes

- **Funciones bloqueadas**: funciones básicas frente a avanzadas
- **Límites de uso**: mismas funciones, distintos límites
- **Nivel de soporte**: email → prioritario → dedicado
- **Acceso**: API, SSO, marca personalizada

**Para ver estructuras de planes detalladas y empaquetado por perfil de cliente**: consulta [references/tier-structure.md](references/tier-structure.md)

---

## Investigación de precios

### Método Van Westendorp

Cuatro preguntas que identifican el rango de precios aceptable:
1. Demasiado caro (ni se lo plantearía)
2. Demasiado barato (dudaría de la calidad)
3. Caro, pero se lo plantearía
4. Una ganga

Usa las intersecciones para identificar la aceptabilidad percibida del precio y los precios candidatos que probar. El llamado «punto de precio óptimo» es una intersección de la encuesta, no una prueba de que maximice ingresos o beneficios. Las cuatro preguntas por sí solas no estiman la conversión, el churn ni la demanda a un precio nuevo.

### Análisis MaxDiff

Identifica qué funciones valoran más los clientes:
- Muestra conjuntos de funciones
- Pregunta: ¿cuál es la más importante? ¿Y la menos importante?
- Los resultados orientan el empaquetado de los planes

**Para ver métodos de investigación en detalle**: consulta [references/research-methods.md](references/research-methods.md)

---

## Cuándo subir los precios

### Señales de que ha llegado el momento

**Señales del mercado:**
- Los competidores han subido precios
- Los posibles clientes no se inmutan con el precio
- Comentarios del tipo «¡es muy barato!»

**Señales del negocio:**
- Tasas de conversión muy altas (>40 %)
- Churn muy bajo (<3 % mensual)
- Buena economía unitaria

**Señales del producto:**
- Se ha añadido mucho valor desde la última vez que se fijaron los precios
- Producto más maduro y estable

### Estrategias para subir precios

1. **Respetar a los actuales (grandfathering)**: el precio nuevo solo para clientes nuevos
2. **Subida aplazada**: anunciarla con 3-6 meses de antelación
3. **Ligada al valor**: subir el precio pero añadir funciones
4. **Reestructurar los planes**: cambiar los planes por completo

### Metodología de despliegue

Un cambio de precio es un despliegue, no un interruptor que se acciona. Escalónalo para reducir el riesgo:

1. **Pruébalo primero con clientes nuevos.** Sube el precio solo para las altas *nuevas* y observa la conversión. Los clientes nuevos no tienen un precio de referencia ni una relación en juego, así que te dan una lectura limpia de si el mercado acepta la cifra, antes de tocar una sola cuenta existente.
2. **No respetes a los actuales para siempre por inercia.** Hacerlo parece amable, pero puede dejarte muchísimo dinero sin cobrar. Haz la cuenta: un cliente que paga **50 $/mes** y que *debería* estar en **250 $/mes** supone una diferencia de **2.400 $/año**, y 200 $/mes que subvencionas indefinidamente en toda tu base. Respeta a los actuales como *transición* (un periodo de gracia), no como una exención permanente.
3. **Despliega en pequeño y luego poco a poco.** Pasa primero al **5-10 %** de los clientes actuales al precio nuevo. Observa el churn y el volumen de soporte durante un ciclo y amplía después en oleadas escalonadas. Un despliegue escalonado limita el daño y te da una salida si el churn se dispara.
4. **Explica el *porqué*, con meses de antelación y con una oferta generosa.** Cuenta a los clientes por qué cambia el precio (normalmente: porque has lanzado más valor) con mucha antelación. Suavízalo: mantener el precio antiguo si se pasan ya al plan anual, una ventana de gracia más larga o un crédito puntual. Un aviso con antelación y una opción generosa convierten un momento de resentimiento en uno de fidelidad.

Espera, y acepta, algo de churn. Los clientes que más probablemente se irán por una subida justificada suelen ser tus cuentas menos rentables, las que más soporte consumen y las más sensibles al precio.

---

## Buenas prácticas para la página de precios

### Lo que se ve sin hacer scroll
- Tabla comparativa de planes clara
- Plan recomendado destacado
- Interruptor mensual/anual
- CTA principal en cada plan

### Elementos habituales
- Tabla comparativa de funciones
- Para quién es cada plan
- Sección de preguntas frecuentes
- Descuento anual destacado (17-20 %)
- Garantía de devolución del dinero
- Logos de clientes / señales de confianza

### Psicología de los precios
- **Anclaje:** muestra primero la opción más cara
- **Efecto señuelo:** el plan intermedio debe ser el de mejor valor
- **Precios psicológicos:** 49 $ frente a 50 $ (para quien busca valor)
- **Precios redondos:** 50 $ frente a 49 $ (para premium)

---

## Análisis a fondo de una página de precios (teardown)

Cuando alguien quiere auditar una *página* de precios existente en cuanto a **claridad, transparencia y legibilidad para la IA** (no la estrategia de precios en sí, ni la optimización de la conversión, que es cosa de `cro`), haz un **teardown** que la puntúe en dos ejes y devuelva arreglos priorizados:

- **Experiencia del comprador humano**: claridad de la propuesta de valor, diferenciación entre planes, carga cognitiva, señales de confianza, psicología de los precios y transparencia de precios.
- **Preparación para agentes de IA**: si los LLM y los agentes que cada vez más preseleccionan y comparan herramientas pueden leer y citar tus precios de verdad: precios legibles por máquinas (no encerrados en una imagen ni tras un «Contacta con nosotros»), cobertura extraíble de preguntas frecuentes y objeciones, detalle de cada plan expresado en texto y datos estructurados. Los compradores ya le preguntan a ChatGPT, Perplexity o Claude «cuál es el mejor X y cuánto cuesta» *antes* de visitarte: una página de precios que un agente no puede interpretar pierde ventas que ni llegas a ver.

**Comprobación rápida: la «prueba de pegar»:** dale la URL de precios a una IA con navegación (Perplexity, ChatGPT con búsqueda, Claude con web), o pega el texto de la página ya renderizada, y pregúntale «¿cuáles son los planes y los precios?». Si falla claramente, es probable que a los agentes que lean tu página también les cueste (es una pista, no una prueba de que todos los agentes fallen).

Los arreglos de preparación para la IA suelen tener mucho impacto y poco esfuerzo (poner los precios en texto, añadir el schema `Offer`). Pasa la implementación a **schema** (JSON-LD de Product/Offer) y a **ai-seo** (extraibilidad, acceso de bots de IA, `llms.txt`).

**Para ver la rúbrica completa de 10 dimensiones, la puntuación y la plantilla de informe:** consulta [references/pricing-page-teardown.md](references/pricing-page-teardown.md). *(El enfoque de preparación para agentes de IA está adaptado de Kyle Poyar / Growth Unhinged.)*

---

## Lista de comprobación de precios

### Antes de fijar precios
- [ ] Definidos los perfiles de cliente objetivo
- [ ] Investigados los precios de la competencia
- [ ] Identificada tu métrica de valor
- [ ] Hecha una investigación de la disposición a pagar
- [ ] Funciones asignadas a los planes

### Estructura de precios
- [ ] Elegido el número de planes
- [ ] Planes diferenciados con claridad
- [ ] Niveles de precio fijados a partir de la investigación
- [ ] Creada la estrategia de descuento anual
- [ ] Previsto el plan enterprise / a medida

---

## Preguntas específicas de la tarea

1. ¿Qué investigación de precios has hecho?
2. ¿Cuál es tu ARPU y tu tasa de conversión actuales?
3. ¿Cuál es tu métrica de valor principal?
4. ¿Cuáles son tus principales perfiles de cliente para los precios?
5. ¿Eres de autoservicio, liderado por ventas o híbrido?
6. ¿Qué cambios de precios estás considerando?

---

## Skills relacionadas

- **churn-prevention**: para los flujos de cancelación, las ofertas de retención y la reducción del churn de ingresos
- **cro**: para optimizar la conversión de la página de precios
- **ai-seo**: para que la IA pueda extraer y citar la página de precios (el eje de preparación para agentes de IA del teardown)
- **schema**: para datos estructurados de Product/Offer, de modo que las máquinas puedan leer tus planes y precios
- **copywriting**: para el copy de la página de precios
- **marketing-psychology**: para los principios de psicología de los precios
- **ab-testing**: para probar cambios de precios
- **revops**: para los procesos de deal desk y los precios del pipeline
- **sales-enablement**: para plantillas de propuestas y presentaciones de precios
