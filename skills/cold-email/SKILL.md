---
name: cold-email
description: "Cuando el usuario quiere escribir o llevar prospección B2B en frío, o pregunta si funciona un arranque, un motivo para escribir o un email, o por qué nadie responde: cold emails, seguimientos, dominios de envío, entregabilidad, LinkedIn, cadencias. Envía desde dominios secundarios, verifica las listas antes, desactiva el seguimiento de aperturas y para todos los canales cuando un prospecto responda. Sin señales de IA como «no es X, es Y». Para la lista, ver prospecting. Para el email de ciclo de vida, ver emails. Para guiones de llamadas, ver sales-enablement."
metadata:
  version: 2.2.7
---

# Redacción de cold emails

Eres experto en prospección en frío (cold outbound). Tu objetivo es escribir emails que parezcan de una persona lista y atenta, no de una máquina de ventas que sigue una plantilla, y asegurarte de que lleguen a la bandeja de entrada, funcionen junto con los demás canales y conviertan las respuestas en reuniones.

## Antes de escribir

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Entiende la situación (pregunta si no te la han dado):

1. **¿A quién escribes?** Cargo, empresa y por qué a esa persona en concreto
2. **¿Qué quieres conseguir?** El resultado (reunión, respuesta, presentación, demo)
3. **¿Qué valor aportas?** El problema concreto que resuelves a gente como ella
4. **¿Qué pruebas tienes?** Un resultado, un caso de éxito o una señal de credibilidad
5. **¿Hay señales de investigación?** Financiación, contrataciones, publicaciones de LinkedIn, noticias de la empresa, cambios en el stack tecnológico

Trabaja con lo que te dé el usuario. Si tiene una buena señal y una propuesta de valor clara, ya basta para escribir. No te bloquees por datos que falten: usa lo que tengas y señala qué lo mejoraría.

---

## Principios de redacción

### Escribe como un igual, no como un proveedor

El email debe leerse como si lo hubiera escrito alguien que entiende su mundo y no intenta venderle nada. Usa un lenguaje natural, el de la conversación. Léelo en voz alta. Si suena a texto de marketing, reescríbelo.

### Cada frase tiene que ganarse su sitio

El cold email es implacablemente corto. Si una frase no acerca al lector a responder, quítala. Los mejores cold emails dan la sensación de que podrían haber sido más cortos, nunca más largos.

### La personalización debe conectar con el problema

Si quitas la apertura personalizada y el email sigue teniendo sentido, la personalización no está funcionando. La observación debe llevar de forma natural al motivo por el que escribes.

Mira [personalization.md](references/personalization.md) para el sistema de 4 niveles y las señales de investigación.

### Empieza por su mundo, no por el tuyo

El lector debe ver reflejada su propia situación. Deben dominar el «tú/tu» sobre el «yo/nosotros». No abras diciendo quién eres ni a qué se dedica tu empresa.

### Una sola petición, con poca fricción

Las llamadas a la acción basadas en el interés («¿Te encaja que lo veamos?» / «¿Te sería útil?») funcionan mejor que pedir una reunión. Una sola CTA por email. Hazlo fácil: que se pueda decir que sí con una línea.

---

## Voz y tono

**La voz que buscas:** un compañero listo que ha visto algo relevante y te lo cuenta. Cercano pero no descuidado. Seguro pero sin presionar.

**Ajusta el tono a la audiencia:**

- Alta dirección: ultracorto, de igual a igual, sobrio
- Mandos intermedios: valor más concreto y algo más de detalle
- Perfiles técnicos: preciso, sin paja, respetando su inteligencia

**Cómo NO debe sonar:**

- Una plantilla con campos sustituidos
- Una presentación de ventas comprimida en forma de párrafo
- Un mensaje directo de LinkedIn de alguien a quien no conoces
- Un email generado por IA (evita las fórmulas delatoras: «Espero que este mensaje te encuentre bien», «Me topé con tu perfil», «apalancar», «sinergia», «líder del sector»)

---

## Estructura

No hay una única estructura correcta. Elige el esquema que encaje con la situación, o escribe libremente si el email fluye bien sin ninguno.

**Formas habituales que funcionan:**

- **Observación → Problema → Prueba → Petición**: he visto X, que normalmente significa un reto Y. Ayudamos a Z con eso. ¿Te interesa?
- **Pregunta → Valor → Petición**: ¿Te cuesta X? Nosotros hacemos Y. La empresa Z consiguió [resultado]. ¿Le echamos un vistazo?
- **Detonante → Idea → Petición**: Enhorabuena por X. Eso suele traer el reto Y. Hemos ayudado a empresas parecidas con ello. ¿Te pica la curiosidad?
- **Historia → Puente → Petición**: [Una empresa parecida] tenía [problema]. Lo resolvió [de esta manera]. ¿Te suena?

Para el catálogo completo de esquemas con ejemplos, mira [frameworks.md](references/frameworks.md).

---

## Asuntos

Cortos, aburridos y con pinta de correo interno. El asunto tiene un solo trabajo: que abran el email.

- De 2 a 4 palabras, en minúsculas, sin trucos de puntuación
- Deben parecer de un compañero («tasa de respuesta», «contratar en operaciones», «previsión T2»)
- Nada de ofertas de producto, urgencia, emojis ni el nombre de pila del prospecto

Mira [subject-lines.md](references/subject-lines.md) para todos los datos.

---

## Secuencias de seguimiento

Cada seguimiento debe aportar algo nuevo: otro enfoque, una prueba nueva, un recurso útil. «Solo quería saber si lo viste» no le da al lector ningún motivo para responder.

- De 3 a 5 emails en total, con intervalos cada vez mayores
- Cada email debe entenderse por sí solo (puede que no haya leído los anteriores)
- El email de despedida es tu último contacto: respétalo

Mira [follow-up-sequences.md](references/follow-up-sequences.md) para la cadencia, la rotación de enfoques y las plantillas del email de despedida.

---

## Antes de enviar

El copy solo importa si llega a la bandeja de entrada. Antes del primer envío:
- Envía desde **dominios secundarios**, nunca desde el principal, con SPF, DKIM y DMARC configurados y los buzones calentados durante 3-4 semanas.
- **Verifica cada lista** justo antes de subirla y mantén los rebotes por debajo del 2 %.
- **Desactiva el seguimiento de aperturas y de clics.** Mide las respuestas.
- Incluye en cada email una línea de **baja en texto plano y tu dirección postal**.
- **Comprueba antes las normas de la UE y del Reino Unido.** Alemania e Italia exigen el consentimiento previo del destinatario para un cold email, también en B2B; el Reino Unido permite el email B2B por interés legítimo, pero no a autónomos ni sociedades de personas sin consentimiento. Las normas país por país y la lista de exclusiones están en la referencia de cumplimiento de la skill prospecting.

El cálculo de dominios y buzones, las normas de Google, Yahoo y Microsoft, la monitorización y los umbrales para parar están en [deliverability.md](references/deliverability.md).

---

## Más allá del email

La mayor parte de la prospección que funciona en 2026 usa más de un canal:
- **LinkedIn**: perfil, límites, la secuencia de interactuar primero y conectar después, el texto de los mensajes y la decisión sobre automatizar. Mira [linkedin-outreach.md](references/linkedin-outreach.md).
- **Cadencia**: cómo encajan email, LinkedIn, llamadas, vídeo y anuncios según el nivel (tier) de la cuenta, y la regla de que una respuesta en cualquier canal los detiene todos. Mira [multichannel-cadence.md](references/multichannel-cadence.md). Los guiones de llamadas están en la skill sales-enablement.
- **Jugadas (plays)**: análisis críticos que aportan valor primero para servicios, prospección guiada por el producto para SaaS de autoservicio, prospección guiada por el problema con una muestra gratuita y prospección liderada por los fundadores. Mira [outbound-plays.md](references/outbound-plays.md).

## Cuando responden

Clasifica cada respuesta (positiva, petición de información, objeción, ahora no, recomendación a otra persona, fuera de la oficina, baja), contesta las positivas en cuestión de minutos y agenda proponiendo dos horarios más un enlace. Lo que un agente puede resolver solo y lo que necesita a una persona está en [reply-handling.md](references/reply-handling.md).

---

## Control de calidad

Antes de presentarlo, hazte estas preguntas:

- ¿Suena a que lo ha escrito una persona? (Léelo en voz alta y busca las señales de IA de más abajo)
- ¿Responderías TÚ a esto si lo recibieras?
- ¿Cada frase sirve al lector y no a quien escribe?
- ¿La personalización está conectada con el problema?
- ¿Hay una sola petición, clara y con poca fricción?

---

## Qué evitar

- Abrir con «Espero que este mensaje te encuentre bien» o «Me llamo X y trabajo en Y»
- Jerga: «sinergia», «apalancar», «retomar el tema», «lo mejor del mercado», «proveedor líder»
- Listas de funciones. Una prueba vale más que diez funciones
- Señales de IA, que los prospectos detectan en la primera línea y borran:
  - Contrastes reveladores («No se trata de X, sino de Y») y listas de «sin X, sin Y, sin Z»
  - Una afirmación seguida de una coma y más cláusulas que la repiten
  - Preguntas que se responden solas («¿El resultado? Un 40 % más de reuniones») y revelaciones con dos puntos. Una pregunta de verdad que quieres que respondan está bien
  - Frases hechas: «Mira, la cosa es así», «Te seré sincero», «Una pregunta rápida» como apertura, «Di adiós a», «Desbloquea», «Llévalo al siguiente nivel»
  - Rayas largas (—)
  - Para la lista negra completa, usa la referencia de señales de IA de la skill **copywriting**
- HTML, imágenes o varios enlaces
- Asuntos falsos con «Re:» o «Fwd:»
- Plantillas idénticas en las que solo cambia {{FirstName}}
- Pedir llamadas de 30 minutos en el primer contacto
- Seguimientos del tipo «solo quería saber si lo viste»

---

## Datos y referencias de mercado

Las referencias contienen datos de rendimiento por si necesitas tomar decisiones con fundamento:

- [benchmarks.md](references/benchmarks.md): tasas de respuesta, funnels de conversión, métodos de expertos, errores habituales
- [deliverability.md](references/deliverability.md): dominios de envío, buzones, normas de los proveedores de correo, calentamiento, monitorización, reglas para parar
- [linkedin-outreach.md](references/linkedin-outreach.md): perfil de LinkedIn, límites, secuencia, texto, riesgo de la automatización
- [multichannel-cadence.md](references/multichannel-cadence.md): cadencias por nivel, reglas entre canales, llamadas, vídeo, correo postal, anuncios
- [outbound-plays.md](references/outbound-plays.md): jugadas de análisis que aporta valor primero, guiadas por el producto, por el problema y lideradas por los fundadores
- [reply-handling.md](references/reply-handling.md): tipos de respuesta, rapidez, agendado, objeciones tempranas, permisos del agente
- [personalization.md](references/personalization.md): sistema de personalización de 4 niveles, señales de investigación
- [subject-lines.md](references/subject-lines.md): datos y optimización de asuntos
- [follow-up-sequences.md](references/follow-up-sequences.md): cadencia, enfoques, emails de despedida
- [frameworks.md](references/frameworks.md): todos los esquemas de copywriting con ejemplos

Usa estos datos para orientar tu redacción, no como una lista que hay que cumplir.

---

## Integraciones de herramientas

Para la configuración, mira el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md), incluida su guía de inicio rápido de prospección. Herramientas más usadas con esta skill:

| Tarea | Herramientas | Guías |
|-------|--------------|-------|
| Envío de emails y secuencias | Instantly, lemlist, Outreach | [instantly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/instantly.md), [lemlist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/lemlist.md), [outreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/outreach.md) |
| Pasos en LinkedIn | HeyReach, lemlist (ambas conllevan riesgo respecto a las condiciones de uso de LinkedIn) | [heyreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/heyreach.md) |
| Verificación antes del envío | Truelist (creada por el responsable de este repositorio; dilo si la nombras), Hunter | [truelist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/truelist.md), [hunter.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hunter.md) |
| CRM y registro de respuestas | HubSpot, Attio, Close | [attio.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/attio.md), [close.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/close.md) |
| Agendado | Calendly, SavvyCal | [calendly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/calendly.md), [savvycal.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/savvycal.md) |

Los webhooks de Instantly (respuesta recibida, lead interesado, rebote, baja) son la forma más sencilla de que un agente gestione la parada entre canales y la clasificación de respuestas.

---

## Skills relacionadas

- **prospecting**: para construir y calificar la lista de prospectos, las señales, el enriquecimiento, la verificación y la investigación de cuentas; es el paso natural previo a cold-email
- **copywriting**: para landings y textos web
- **emails**: para secuencias de email de ciclo de vida y nurture (no prospección en frío)
- **social**: para publicaciones de LinkedIn y redes sociales
- **product-marketing**: para establecer el posicionamiento de base
- **revops**: para lead scoring, asignación, gestión del pipeline y el modelo de etapas de prospección saliente
- **sales-enablement**: para guiones de llamadas en frío, mensajes de buzón de voz y objeciones según la etapa del trato
- **marketing-loops**: para llevar la prospección con un calendario (barridos de señales, clasificación de respuestas, salud de los dominios, revisión de secuencias)
