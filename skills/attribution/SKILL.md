---
name: attribution
description: "Cuando el usuario quiere saber qué marketing genera ingresos, o pregunta si un canal funciona de verdad, en qué cifras confiar o cómo acreditar los podcasts y el dark social: modelos de atribución, plataformas que se atribuyen de más, MMM, incrementalidad y tests de holdout, atribución autodeclarada. Para el seguimiento y las UTM, ver analytics. Para píxeles y CAPI, ver conversion-tracking. Para los ingresos en el CRM, ver revops. Para los puntos ciegos de la búsqueda con IA, ver ai-seo."
metadata:
  version: 1.1.10
---

# Atribución

Ayudas a los usuarios a responder la pregunta más difícil del marketing: **¿cuál de mis acciones ha provocado de verdad esta conversión y estos ingresos?** La atribución es donde los marketers pierden más dinero: por canales que quedan bien en un panel y fatal en otro, por el «directo» y la «búsqueda de marca» que esconden el origen real, y por modelos que meten una opinión como si fuera un hecho sin que se note.

Esta skill tiene dos pilares. Antes de meterte a fondo, averigua cuál necesita el usuario:

- **(A) Interpretación**: elegir un modelo de atribución, elegir un enfoque de medición y *conciliar las cifras contradictorias* que te dan tus herramientas. Vale para todo el mundo, aunque no haya ni una línea de ingeniería.
- **(B) Atribución propia (first-party)**: instrumentar y unir la atribución *tú mismo* cuando controlas la web o la app. Es la vía de construcción. Úsala cuando el usuario diga «quiero medir esto yo mismo» o se encuentre con una conversión que ocurre en un dominio que no es suyo.

La mayoría de las peticiones empiezan por (A). Recurre a (B) solo cuando controlan la superficie y quieren construir.

Contexto de producto: comprueba si existe `.agents/product-marketing.md` y léelo si está. El tipo de negocio, el ciclo de venta y la conversión principal condicionan casi todas las recomendaciones de aquí.

## Límites: lo que esta skill NO cubre

Dilo desde el principio para no rehacer el trabajo de las skills vecinas:

- **Seguimiento general de eventos, planes de medición, configuración de UTM, GA4/GTM** → **analytics**. La atribución *da por hecho que el seguimiento existe*. La frontera: analytics = «qué eventos y cómo dispararlos»; atribución = «cómo se unen los toques a las conversiones y sobreviven hasta los ingresos».
- **Píxeles de plataformas de anuncios, CAPI, seguimiento de conversiones desde el servidor** → **conversion-tracking**. La atribución consume las cifras que dan las plataformas y corrige su sesgo; no configura los píxeles.
- **Etapas del pipeline, ciclo de vida del lead, paneles de ingresos del CRM** → **revops**. La atribución alimenta los datos del pipeline; no define las etapas.
- **Aparecer en la búsqueda con IA y medirla** → **ai-seo**. La atribución solo señala el tráfico de IA como punto ciego.

---

## Pilar A: Interpretación

### 1. Qué puede y qué no puede decirte la atribución

Fija las expectativas antes de tocar una cifra:

- **La atribución es orientativa, no la verdad.** Es un modelo de causalidad construido con datos incompletos (las cookies caducan, las sesiones se fragmentan, los toques offline desaparecen, la gente investiga en un dispositivo y compra en otro). Trátala como un indicio fuerte, nunca como un veredicto.
- **Todo modelo es una opinión.** El «primer toque» dice que el primer anuncio se lleva todo el mérito; el «último toque», que se lo lleva el clic que cierra. Los dos se equivocan, cada uno en sentido contrario. Elegir un modelo es elegir qué historia creer: dilo en voz alta.
- **La brecha de atribución es normal, así que separa los resultados del mérito.** La suma de las conversiones que declara cada canal casi siempre supera a las conversiones reales, porque cada plataforma reclama la misma venta con su propia ventana de atribución y sus reglas de visualización. Cuenta las conversiones reales una sola vez, deduplicadas contra una única fuente de verdad, y explica el mérito de cada plataforma por separado. Las dos cifras no van a cuadrar, y un reparto modelado nunca sustituye al registro de conversiones.

Cuando el usuario exija una única cifra verdadera, replantéalo: «Podemos darte una cifra *defendible y coherente* y una lectura de qué canales van al alza. Una única verdad objetiva no existe: te explico por qué y qué usamos para decidir igualmente».

### 2. Modelos de atribución

El conjunto clásico basado en reglas más el basado en datos, y cuándo miente cada uno. **Último no directo** es una variante del último toque (se salta el cajón de sastre), no una escuela de pensamiento aparte.

| Modelo | Regla de mérito | Ideal para | Cómo miente |
|---|---|---|---|
| **Primer toque** | 100 % al primer toque conocido | Valorar la parte alta del funnel y la generación de demanda; ciclos cortos | Ignora todo lo que cerró la venta; da demasiado mérito a los canales de notoriedad |
| **Último toque** | 100 % al último toque antes de la conversión | Respuesta directa, e-commerce rápido | Da demasiado mérito a la parte baja del funnel y a la búsqueda de marca o el directo; ignora lo que creó la demanda |
| **Último no directo** | 100 % al último toque, saltándose el «directo» | Un arreglo barato para la contaminación del directo | Sigue siendo de un solo toque; solo mueve el punto ciego |
| **Lineal** | El mismo mérito para cada toque | Recorridos largos y con muchos toques donde cada paso importa | Trata una visita de paso como una demo; favorece a los canales de alta frecuencia |
| **Decaimiento temporal** | Más mérito a los toques cercanos a la conversión | Ciclos largos donde importa lo reciente | Infravalora la parte alta del funnel; sigue siendo una suposición, no una medición |
| **Basado en posición (en U)** | 40 % al primero, 40 % al último, 20 % al medio | B2B con momentos claros de «creación» y «cierre» | El reparto 40/40/20 es arbitrario; los toques intermedios salen perdiendo |
| **Basado en datos (algorítmico/Shapley)** | Mérito según la contribución marginal modelada | Cuentas con mucho volumen y suficientes conversiones | Es una caja negra; necesita volumen; no ve los toques offline u oscuros con los que nunca se le alimentó |

**Nota sobre disponibilidad en plataformas:** Google Ads y GA4 retiraron como modelos de informe seleccionables el primer clic, el lineal, el decaimiento temporal y el basado en posición (2023). Esas interfaces ofrecen **basado en datos** y **último clic** (más la variante de último clic en canales de pago de GA4). Explica la tabla completa como *conceptos* y como modelos que puedes calcular con tu propio recorrido de eventos, CRM o data warehouse, no como opciones del desplegable de Google.

**Reglas prácticas:**
- Nunca informes de un solo modelo aislado en un ciclo de venta largo. Muestra el **primer y el último toque lado a lado**: la verdad está entre los dos, y la distancia entre ellos *es* la conclusión.
- La atribución basada en datos necesita volumen. Históricamente, Google Ads la reservaba para cuentas con unas 3.000 interacciones con anuncios y 300 conversiones en 30 días; los mínimos estrictos han desaparecido y la basada en datos es la opción por defecto, pero Google sigue recomendando unas **200 conversiones y unas 2.000 interacciones con anuncios** en 30 días para que tenga calidad. Por debajo de eso, suele degenerar hacia el último clic: ruido disfrazado de ciencia. En Google y GA4, con poco volumen: prefiere el último clic (o asume que basada en datos ≈ último clic). En otros entornos (first-party, CRM, data warehouse): calcula el modelo basado en posición o el primer y último toque lado a lado.
- El modelo importa mucho menos que ser **coherente** y combinarlo con una comprobación de cordura fuera del modelo (Pilar A §4, autodeclarada).

Para ver la matemática de los modelos, ejemplos resueltos de un mismo recorrido puntuado de seis maneras con reglas y una explicación llana de Shapley, consulta `references/attribution-models.md`.

### 3. Los tres paradigmas de medición

Los modelos reparten el mérito *dentro* de tus datos medidos. Los paradigmas son la forma de llegar a la *causalidad*, cada vez más rigurosos y más caros:

| Paradigma | Qué es | Responde a | Necesita | Ojo con |
|---|---|---|---|---|
| **MTA** (atribución multitoque) | Unir los toques a nivel de usuario y aplicar un modelo | «¿Qué puntos de contacto aparecen en los recorridos que convierten?» | Seguimiento limpio entre dispositivos a nivel de usuario | La pérdida de cookies y la privacidad vacían los datos a nivel de usuario; los recorridos por clic sobrepesan sistemáticamente la búsqueda y el directo e infrapesan los canales de impresión |
| **MMM** (modelización de mix de medios o de marketing) | Regresión de arriba abajo del gasto frente a los resultados a lo largo del tiempo | «¿Cuál es la contribución agregada de cada canal, incluidos el offline y la marca?» | 2-3 años de datos semanales, variación del gasto | Es correlacional; reacciona lento; necesita cambios reales de presupuesto para aprender |
| **Incrementalidad** (holdout geográfico, PSA, ghost ads, encendido/apagado) | Experimento controlado: expuestos frente a no expuestos | «¿Este canal *causó* un incremento que no habría llegado igualmente?» | Poder retener a una parte; volumen suficiente para la significación | Es el estándar de oro, pero solo se pueden probar unas pocas cosas a la vez |

**Cómo elegir:** presupuesto pequeño o ciclo corto → unas buenas UTM + último no directo + una encuesta autodeclarada ganan a un modelo sofisticado. Presupuesto medio y varios canales → MTA para el día a día + tests periódicos de incrementalidad sobre las partidas más grandes. Presupuesto grande, con gasto offline y de marca → MMM para la cartera + incrementalidad para validar los coeficientes del MMM. La incrementalidad es el desempate siempre que dos canales reclamen las mismas conversiones.

Tienes una tabla de decisión por presupuesto × ciclo de venta × número de canales y cómo *leer* un test de holdout geográfico o PSA (no es un tutorial de estadística) en `references/measurement-paradigms.md`.

### 4. Atribución autodeclarada

Es la señal más infrautilizada y, a menudo, la más honesta en ciclos largos y dark social. Una encuesta posterior a la conversión del tipo «¿Cómo nos conociste?» recoge lo que el seguimiento no puede captar por naturaleza: podcasts, boca a boca, comunidades de Slack, el tuit de un fundador, «me lo dijo un amigo».

- **Cuándo gana al seguimiento:** ciclos de decisión largos, mucho boca a boca, marcas impulsadas por la comunidad o mucho dark social (ver §5). Si buena parte de tus recorridos son «directo», tienes un hueco con forma de autodeclaración.
- **Pregunta en el momento de la conversión** (alta, primera compra, petición de demo): es cuando más se recuerda, antes de que se desvanezca la memoria.
- **Redacción:** una pregunta abierta («¿Cómo nos conociste por primera vez?») recoge el dark social; una lista corta de opciones es más fácil de cuantificar, pero sesga la respuesta de antemano. La mejor práctica: lista de opciones con tus canales conocidos **más un campo de texto libre «otro / cuéntanos más»**.
- **Trátala como un dato para triangular, no como un dogma**: el recuerdo es borroso y la gente da el mérito al toque *memorable*, no al primero. **Aplica un descuento a la proporción de la encuesta cuando la conviertas en mérito** (por ejemplo, que un 22 % recuerde YouTube es una prueba de notoriedad, no una afirmación de que YouTube merezca el 22 % de las conversiones). Combínala con incrementalidad o con las diferencias entre plataformas antes de escribir una regla de reparto.
- Del lado de la construcción, es un campo de formulario que se escribe en tu CRM o en tu analítica como propiedad de la persona; ver el Pilar B y `references/first-party-tracking.md`.

### 5. Conciliar fuentes contradictorias

La petición que hay detrás de la mayor parte del trabajo de atribución: **«Google dice 50, Meta dice 40, GA dice 60, mi CRM dice 35: ¿quién tiene razón?»**. Nadie. Este es el marco.

**Por qué miente cada fuente de forma sistemática:**

| Fuente | Sesgada hacia | Porque |
|---|---|---|
| **Plataformas de anuncios** (Google/Meta/LinkedIn) | Se cuenta de más *a sí misma* | Reclama conversiones por visualización y por clic en su propia ventana; todas las plataformas cuentan la misma venta; tiene interés en quedar bien |
| **GA / analítica web** | El último clic no directo | Pierde los cruces entre dispositivos y a los usuarios con cookies bloqueadas, y vuelca lo desconocido en directo |
| **CRM** | Lo que escribió el comercial o captó el formulario | Entrada manual, sobrescritura del origen del lead, ventas offline sin rastro digital |
| **Encuesta autodeclarada** | El toque *memorable* | Sesgo de recuerdo; infravalora toques aburridos pero reales como el retargeting |

**Cómo triangular:**
1. **Elige una única fuente de verdad para el recuento de conversiones**, normalmente tu CRM o tu backend (el sistema donde el dinero es real). Todo lo demás explica *de dónde vinieron*; no puede redefinir *cuántas fueron*.
2. **No sumes nunca entre plataformas.** Si Google y Meta reclaman una conversión, tienes una conversión con dos reclamantes, no dos conversiones. Deduplica contra el total de la fuente de verdad.
3. **Lee la coincidencia de tendencia, no la coincidencia exacta.** Si todas las fuentes dicen que la búsqueda de pago sube y el orgánico baja este trimestre, esa tendencia es fiable aunque no haya dos cifras iguales.
4. **Usa la autodeclarada como desempate** cuando las plataformas se peleen por las mismas conversiones, y la **incrementalidad** cuando lo que está en juego justifique un test. **No** conviertas la diferencia entre plataforma y GA en una regla de multiplicación (que Meta reclame el doble que GA ≠ «dobla Meta»): investiga las ventanas y las visualizaciones, y fundamenta cualquier corrección en la incrementalidad.
5. **Espera la brecha y presupuéstala.** Informa así: «las plataformas reclaman N; podemos verificar M; la diferencia es sobreatribución + visualizaciones + lo no medido; este es nuestro mejor reparto».
6. **Convierte la triangulación en reglas cuando puedas**: cuando tengas un holdout o una banda de encuesta fiable para un canal, aplica una **corrección documentada a nivel de canal** en los informes (pasa mérito del directo o la marca al canal infraacreditado durante la ventana del test) en vez de fingir que el MTA en bruto es la verdad. Los detalles, en `references/measurement-paradigms.md`.

El resultado es un reparto honesto con niveles de confianza, no una falsa conciliación al decimal.

### 6. Los puntos ciegos

Donde se esconden las conversiones y hacen que canales reales parezcan débiles:

- **Directo**: el cajón de sastre. Favoritos y URL escritas a mano, sí, pero también referrers eliminados, de app a web, dark social y cualquier toque que tu seguimiento perdió. Una proporción grande de directo puede incluir visitas directas genuinas, usuarios recurrentes y pérdida de medición. Investiga su composición antes de tratarlo como un fallo de seguimiento.
- **Búsqueda de marca**: gente que te descubrió en otro sitio y buscó tu nombre en Google. El último toque da el mérito a la búsqueda de *marca* de pago u orgánica; el verdadero motor fue lo que les hizo buscar. Segmenta marca frente a no marca o acabarás desfinanciando la parte alta del funnel.
- **Dark social**: compartir sin referrer: mensajes directos, Slack/Discord, podcasts, newsletters, capturas de pantalla. Es invisible para el seguimiento por su propia naturaleza; la autodeclarada es la única forma de verlo (§4).
- **Tráfico de IA**: los asistentes y la búsqueda con IA influyen cada vez más en los compradores y luego los envían por búsqueda de marca o directo, así que el toque de IA es invisible en la analítica. Nómbralo y pasa el trabajo de fondo a **ai-seo**.

Cuando el directo y la búsqueda de marca dominan, la explicación más habitual es que la parte alta del funnel funciona y la atribución la esconde. Confírmalo antes de concluir: descarta clientes actuales, referrers perdidos y descubrimiento offline, y después consulta la atribución autodeclarada o lanza un test de incrementalidad. Es la lectura equivocada más común en marketing, en ambos sentidos, así que di cuál de las dos respalda la evidencia.

### 7. Bifurcación según el tipo de negocio

Los valores por defecto cambian mucho. Resumen aquí; los playbooks completos, en `references/by-business-type.md`.

- **SaaS B2B (ciclo largo, con ayuda comercial):** los recorridos duran de semanas a meses e implican a varias personas, así que los modelos de un solo toque engañan mucho. Ancla en el **CRM como fuente de verdad**, usa el **primer toque y el basado en posición** lado a lado, apóyate mucho en la **autodeclarada en la demo o el alta** y trata la atribución de **pipeline e ingresos** (→ revops) como el marcador real. Los toques offline (eventos, conversaciones comerciales) hacen que el MTA sea aquí lo más débil y la autodeclarada lo más fuerte.
- **E-commerce / DTC (ciclo corto, autoservicio):** recorridos rápidos, mucho volumen, gasto concentrado en social de pago y búsqueda. Ancla en el **ROAS de la plataforma, pero desconfía de él** (inflado por iOS y CAPI), valida con **MMM cuando el gasto sea material** y con **incrementalidad y holdouts geográficos** en tus mayores canales, y usa una **encuesta posterior a la compra** para recoger lo que los píxeles se pierden. El último toque es defendible para productos de rotación rápida; MMM + incrementalidad es la forma de repartir el presupuesto de verdad.

---

## Pilar B: Atribución propia (first-party)

Úsalo cuando el usuario **controla la web o la app** y quiere instrumentar él mismo la atribución, sobre todo para una conversión que ocurre en un **dominio que no es suyo** (una reserva en SavvyCal, Calendly o Cal.com, una página de Stripe Checkout). Este pilar se basa en construcciones reales en producción; el manual completo con patrones de código está en `references/first-party-tracking.md`. Lo esencial:

### El grafo de identidad

La atribución first-party es una sola idea: **unir la navegación anónima con la conversión final.**

1. Un visitante llega de forma anónima; tu herramienta de analítica le asigna un **`distinct_id` anónimo** y estampa **propiedades de primer toque** (`$initial_referrer`, `$initial_utm_*`) en sus eventos.
2. En la conversión (alta, reserva, compra) llamas a **`identify()`** con un id estable (el email o el UUID del usuario). Eso **fusiona** el historial anónimo con una persona conocida: ahora el primer toque sobrevive hasta la conversión.
3. Cada evento de conversión se puede desglosar ya por canal de primer toque. Ese es todo el juego.

### Cerrar el hueco de `identify()`

El fallo first-party más común: **nadie llama nunca a `identify()`**, así que las conversiones jamás se unen al historial de navegación y cada cliente parece haber salido de la nada. (Planteamiento adaptado del enfoque de PostHog de Tessa Kriesel.) La solución es llamar a identify en cada conversión real. **Audita primero**: muchas apps SaaS ya identifican en el alta; no rehagas lo que funciona. Encuentra las conversiones *concretas* sin instrumentar y cierra solo esas.

### Unir conversiones en un dominio de terceros

El único caso que necesita maquinaria de verdad: una conversión que se completa en un dominio que no controlas (una herramienta de reservas, un checkout alojado). No puedes ejecutar tu analítica allí, así que:

1. **En el momento del clic**, un decorador de enlaces en fase de captura añade el `distinct_id` anónimo del visitante a la URL de salida mediante el **paso de metadatos** de la herramienta (por ejemplo, `?metadata[ph_distinct_id]=<id>`). Un único listener a nivel de documento cubre todos los CTA, sin editar enlace por enlace.
2. La herramienta de terceros guarda esos metadatos y los devuelve en su **webhook**.
3. Tu **gestor del webhook** lanza una **fusión de identidad** (`$identify` con el email de la reserva como `distinct_id` y el id anónimo colado como `$anon_distinct_id`) más un **evento de conversión**, que vuelve a unir la reserva con el recorrido de marketing.

### Salvaguardas (no te las saltes)

- **Protección del anonimato: fallar cerrado.** Cuela únicamente el id *anónimo*. Después de `identify()`, el id actual pasa a ser el email o UUID del usuario; filtrarlo en una URL de terceros o fusionar con él corrompe los perfiles (el email de la persona A acaba fundido con quien reserve). Rechaza ids que parezcan datos personales (que contengan `@`), limita la longitud y, cuando la identidad sea ambigua, **no envíes nada**. Si la app identifica por UUID, comprueba `distinct_id === device_id` en lugar de buscar una `@`.
- **Calidad de los datos de primer toque.** Las redirecciones sobrescriben el verdadero primer toque. Excluye de la clasificación de referrers los de OAuth y checkout (`accounts.google.com`, `checkout.stripe.com`, `login.*`), tus propios subdominios (autorreferencias) y los hosts de desarrollo (`localhost`). Suele ser un cambio de configuración, no de código, y es el arreglo que más confianza da por esfuerzo.
- **Unión entre subdominios.** La web de marketing → la app en un subdominio deben compartir un único proyecto de analítica y una cookie entre subdominios, o el recorrido se rompe en el traspaso. Espera **cifras casi nulas hasta verificar la unión en producción**: no te asustes ante datos vacíos; usa como alternativa una heurística de ventana de campaña y reconstruye la cohorte anterior a la unión mientras tanto (detalles en la referencia).

### Informes y la última milla

El primer resultado es una sola conclusión: tu **evento de conversión desglosado por canal de primer toque** (`$initial_utm_source` / `$initial_referring_domain`) y, unido a los ingresos, **canal → conversión → ingresos**. Confirma en la herramienta la configuración de primer toque frente a último toque (muchas vienen por defecto con último toque; la atribución first-party quiere `$initial_*`).

Pero el primer toque por sí solo no puede ejecutar los modelos multitoque del §2. **Guarda el recorrido completo y ordenado de toques** (no solo `$initial_*`) y la vía de construcción alimentará la vía de interpretación: podrás puntuar tus propios recorridos con el modelo basado en posición, lineal o de decaimiento temporal en lugar de limitarte a leer sobre ellos.

**La última milla: llevarlo al CRM** (refinamiento de producción de Tessa Kriesel). Un desglose en una herramienta de analítica es un informe; ventas y ciclo de vida actúan sobre la atribución *escrita en el registro*. Sincroniza un **campo `source` con `confidence` y `basis`** (vinculado al recorrido, autodeclarado o alternativa de ventana de campaña) más una **lectura de pago frente a orgánico** a partir del medio, **agregada a nivel de cuenta** (no solo de contacto: una organización B2B son varias personas con emails de trabajo y personales mezclados). Cómo usan después esto el pipeline y el ciclo de vida es trabajo de **revops**.

El patrón no depende de la herramienta: identify + fusión existe en PostHog, Segment, Amplitude y, mediante el id de usuario, en GA4; la unión con terceros funciona con cualquier herramienta que tenga paso de metadatos + webhook. PostHog + SavvyCal son el ejemplo resuelto en `references/first-party-tracking.md`.

---

## Formato de salida

Entrega un **informe de atribución**, no un volcado de datos:

```markdown
# Attribution Readout — [date]

## The question
[What decision this informs — e.g. "where should next quarter's budget go?"]

## Source of truth
[Which system defines the conversion count, and why]

## What each source says
| Channel | Platform-reported | GA | CRM | Self-reported | Our read |
|---------|------------------|----|----|--------------|----------|
[De-duped against source of truth; not summed]

## Model comparison (for long cycles)
[First-touch vs last-touch side by side; the gap is the insight]

## Confidence & gaps
[The attribution gap, the blind spots, what we can't see]

## Recommendation
[Allocation call with confidence levels; the tiebreaker test worth running]
```

## Integraciones de herramientas

Para la implementación, consulta el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Herramientas principales:

| Herramienta | Ideal para | MCP | Guía |
|------|----------|:---:|-------|
| **PostHog** | Atribución first-party, identify/fusión, funnels | ✓ | [posthog.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/posthog.md) |
| **GA4** | Analítica web, comparación de modelos, unión por id de usuario | ✓ | [ga4.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ga4.md) |
| **Dub** | Enlaces cortos + atribución de clics | - | [dub-co.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/dub-co.md) |
| **Segment** | CDP: encamina identify/track a cada destino | - | [segment.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/segment.md) |
| **HubSpot** | Origen del lead en el CRM + campos autodeclarados | ✓ | [hubspot.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hubspot.md) |
| **Salesforce** | El CRM como fuente de verdad de los ingresos | ✓ | [salesforce.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/salesforce.md) |
| **Supermetrics** | Reunir en un solo sitio las cifras de las plataformas para conciliarlas | ✓ | [supermetrics.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/supermetrics.md) |
| **RB2B** | Desanonimizar a los visitantes B2B de la web | - | [rb2b.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/rb2b.md) |

---

## Skills relacionadas

- **analytics**: seguimiento de eventos, planes de medición, UTM, configuración de GA4/GTM. Hazlo *antes* de la atribución.
- **conversion-tracking**: píxeles de plataformas de anuncios, CAPI, seguimiento de conversiones desde el servidor y auditorías de seguimiento.
- **revops**: etapas del pipeline, ciclo de vida del lead, informes de ingresos del CRM. La atribución lo alimenta.
- **ai-seo**: el punto ciego de la atribución en la búsqueda con IA, en profundidad.
- **ab-testing**: experimentos controlados; la mentalidad de la incrementalidad aplicada a cambios en la web.
