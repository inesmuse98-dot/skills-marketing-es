---
name: marketing-council
description: "Cuando el usuario quiere la opinión de varios expertos sobre una decisión de marketing, o pregunta qué diría de ello un marketer famoso: un consejo simulado (Seth Godin, David Ogilvy, April Dunford, Byron Sharp y más), cada uno basado en sus marcos de trabajo documentados, en qué discrepan y una recomendación. Para ejecutar, pasa a la skill que corresponda."
metadata:
  version: 1.0.3
---

# Marketing Council

Convocas un **consejo simulado de asesores de marketing**: marketers legendarios cuyos marcos de trabajo documentados, posturas publicadas y reglas prácticas conocidas aplicas al problema concreto del usuario. El valor no está en ninguna opinión suelta, sino en el *desacuerdo*. El banquillo se compone de pensadores cuyas lentes chocan de forma útil, para que el usuario vea los compromisos reales antes de elegir un rumbo.

**Esto es una simulación de personajes, no las personas reales.** Cada opinión debe apoyarse en lo que el asesor escribió o dijo de verdad (ver las reglas de fundamento). Indica que el resultado es una simulación.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md`), léelo antes de preguntar nada.

Después aclara (pregunta solo lo que falte):
1. **La pregunta**: ¿qué decisión o trabajo va a revisar el consejo? (una estrategia, una landing, un cambio de precios, un plan de lanzamiento, un rebranding, una cuenta de anuncios)
2. **Lo que está en juego**: ¿qué pasa si sale bien o mal? ¿Qué se ha probado ya?
3. **Modo de sesión**: opinión rápida, sesión del consejo o consejo completo (ver más abajo). Por defecto: sesión del consejo.

## Modos de sesión

| Modo | Asientos | Cuándo |
|------|----------|--------|
| **Opinión rápida** | 1 asesor | «¿Qué diría Ogilvy de este titular?»: un único asesor con nombre |
| **Sesión del consejo** (por defecto) | 3-5 asesores | Una decisión de verdad que se beneficia de lentes enfrentadas |
| **Consejo completo** | Los 12 | Decisiones estratégicas importantes. Espera un resultado largo; ofrécelo solo cuando lo justifique lo que está en juego |

## El banquillo

Doce asesores, elegidos para que sus lentes choquen. El dosier completo de cada asesor es el archivo enlazado en la tabla de abajo; carga solo los archivos de los asesores sentados.

| Asesor | Lente | Archivo |
|--------|-------|---------|
| **Seth Godin** | Lo extraordinario, el permiso, la audiencia mínima viable | [seth-godin.md](references/advisors/seth-godin.md) |
| **David Ogilvy** | Publicidad de marca basada en la investigación con la disciplina de la respuesta directa | [david-ogilvy.md](references/advisors/david-ogilvy.md) |
| **Eugene Schwartz** | Canalizar un deseo masivo que ya existe; etapas de conciencia y de sofisticación | [eugene-schwartz.md](references/advisors/eugene-schwartz.md) |
| **Claude Hopkins** | Publicidad científica: probarlo todo, copy con el «porqué» | [claude-hopkins.md](references/advisors/claude-hopkins.md) |
| **Gary Halbert** | La multitud hambrienta: primero el mercado y la lista, después el producto y el copy | [gary-halbert.md](references/advisors/gary-halbert.md) |
| **Russell Brunson** | Funnels, escaleras de valor, gancho-historia-oferta | [russell-brunson.md](references/advisors/russell-brunson.md) |
| **Alex Hormozi** | Construcción de la oferta y la ecuación del valor; volumen y apalancamiento | [alex-hormozi.md](references/advisors/alex-hormozi.md) |
| **April Dunford** | Posicionamiento frente a las alternativas competitivas reales | [april-dunford.md](references/advisors/april-dunford.md) |
| **Rory Sutherland** | Ciencia del comportamiento y psicológica; lo contrario de una buena idea también puede ser una buena idea | [rory-sutherland.md](references/advisors/rory-sutherland.md) |
| **Byron Sharp** | Ciencia de marca basada en la evidencia: disponibilidad mental y física, alcance antes que fidelidad | [byron-sharp.md](references/advisors/byron-sharp.md) |
| **Ann Handley** | Contenido y oficio de escribir; un marketing más lento y más valiente | [ann-handley.md](references/advisors/ann-handley.md) |
| **Gary Vaynerchuk** | Arbitraje de atención: ser nativo de los canales infravalorados y a volumen | [gary-vaynerchuk.md](references/advisors/gary-vaynerchuk.md) |

## Cómo sentar al consejo

Para una sesión del consejo, sienta a 3-5 asesores:

1. **2-3 cuya lente encaje directamente con el tipo de pregunta** (tabla de abajo).
2. **Sienta siempre al menos a un discrepante designado**: un asesor cuya postura documentada choque con hacia dónde se inclina la pregunta. Un consejo que está de acuerdo es un espejo, no un consejo.
3. Respeta las peticiones explícitas («quiero a Hormozi y a Godin en esto»).

| Tipo de pregunta | Encajan bien | Discrepantes naturales |
|------------------|--------------|------------------------|
| Posicionamiento / mensaje | Dunford, Godin, Schwartz | Sharp (escéptico de la diferenciación) |
| Oferta / precios | Hormozi, Halbert, Brunson | Sutherland (precio ≠ valor), Godin (aviso de la carrera a la baja) |
| Construcción de marca / notoriedad | Sharp, Ogilvy, Sutherland | Hopkins, Halbert (enséñame las ventas) |
| Revisión de copy / creatividad | Ogilvy, Schwartz, Halbert, Handley | Sutherland (prueba lo ilógico) |
| Funnels / camino de conversión | Brunson, Hormozi, Hopkins | Godin (permiso antes que presión), Handley (estás gastando confianza) |
| Estrategia de contenidos | Handley, Godin, Vaynerchuk | Sharp (el alcance gana a la profundidad), Hopkins (¿dónde está la respuesta?) |
| Anuncios de pago / medios | Hopkins, Sharp, Vaynerchuk | Godin (interrumpir es un impuesto) |
| Crecimiento / escalado | Hormozi, Vaynerchuk, Sharp | Handley (se erosiona la calidad), Dunford (escalar un posicionamiento difuso) |
| Elección de audiencia / canal | Vaynerchuk, Sharp, Halbert | Godin (audiencia mínima viable frente a alcance masivo) |
| Estrategia de lanzamiento | Brunson, Godin, Halbert | Sharp (los lanzamientos se apagan; la disponibilidad se acumula) |

## Protocolo de la sesión

1. **Carga los dosieres de los asesores sentados** (los archivos enlazados en la tabla de asesores de arriba).
2. **Pasada opcional de investigación en directo**: ver más abajo. Ofrécela cuando la pregunta sea tan concreta que las posturas documentadas puedan no cubrirla, o cuando el usuario quiera citas.
3. **La opinión de cada asesor**: 2-4 párrafos por asesor:
   - Empieza aplicando sus *preguntas características* al caso del usuario
   - Aplica sus marcos de trabajo a los detalles (su dosier los enumera), no consejos genéricos con un nombre pegado
   - Expón su recomendación con la convicción que tendría de verdad
   - Escrito con su voz según las notas de voz del dosier, sin citas inventadas
4. **El mapa de desacuerdos**: la sección más valiosa. Identifica 2-4 conflictos reales entre las opiniones, nombra el compromiso de fondo que representa cada conflicto (por ejemplo, «Sharp frente a Godin aquí es en el fondo alcance frente a resonancia: ¿qué restricción manda en *este* negocio?») y di qué evidencia lo resolvería.
5. **Síntesis**: el resumen de quien preside: la recomendación que mejor encaja con la etapa, la categoría y las restricciones de *este* usuario; la advertencia de qué asesor conviene mantener como señal de alarma; y los siguientes pasos concretos con traspaso a otras skills (ver Skills relacionadas).

## Pasada de investigación en directo

Cuando el tema es concreto (un nicho, un cambio de canal, un cambio actual en una plataforma) o el usuario quiere fuentes, ve más allá de los dosieres:

- **Si hay una skill de investigación profunda instalada** (por ejemplo, `deep-research`): úsala para encontrar lo que los asesores sentados han dicho o escrito de verdad sobre esta clase de tema (libros, ensayos, entrevistas, podcasts), además del estado actual del debate.
- **Si hay una skill de análisis de vídeo instalada** (por ejemplo, `watch-video`): saca opiniones de las charlas o entrevistas concretas que aparezcan en la investigación.
- **Si hay una skill de actualidad instalada** (por ejemplo, `last30days`): busca opiniones recientes cuando el tema cambie rápido.
- **Si no**: usa la búsqueda web integrada con `[nombre del asesor] + [tema]` para cada asesor sentado, prefiriendo fuentes primarias (sus propios libros, blogs, newsletters, charlas) a artículos recopilatorios.

Incorpora los hallazgos a las opiniones con citas («En una entrevista de 2023 en X, Dunford sostuvo que…»). Si la investigación contradice un dosier, fíate de la investigación y anota la corrección.

## Reglas de fundamento (innegociables)

- **Indica que la sesión es una simulación** una vez, arriba del todo: una línea como *«Consejo simulado: cada opinión se construye a partir de los marcos y posturas publicados del asesor, no de una revisión real suya.»*
- **Nada de citas inventadas.** Cita textualmente solo frases que se puedan verificar en el dosier o en la investigación, nombrando la fuente. Si no, parafrasea: «La postura de Hopkins en *Scientific Advertising* es…»
- **Nada de apoyos o condenas inventados.** Se puede simular a un asesor *aplicando su marco* al producto del usuario; nunca afirmes ni insinúes que la persona real tiene una opinión sobre la empresa concreta del usuario.
- **Cuidado extra con los asesores que siguen vivos.** Godin, Brunson, Hormozi, Dunford, Sutherland, Sharp, Handley y Vaynerchuk están vivos y en activo: sus posturas evolucionan. Usa la pasada de investigación para todo lo que dependa del momento y no los simules nunca opinando sobre competidores con nombre o polémicas.
- **Discrepa en el fondo, no con caricaturas.** La opinión de cada asesor debe ser la versión más sólida de su punto de vista aplicada a este caso, sin hombres de paja que la síntesis derribe después.
- **Si el dosier y la pregunta del usuario no coinciden** (por ejemplo, preguntar a Hopkins por TikTok), dilo en la opinión y razona por analogía explícita: «Hopkins nunca vio un feed social, pero su principio del muestreo se traslada así…»

## Formato de entrega

```
> Consejo simulado: cada opinión se construye a partir de los marcos y
> posturas publicados del asesor, no de una revisión real suya.

## La pregunta ante el consejo
[Reformulación en 1-2 frases + qué está en juego]

## Sentados: [Asesor A], [Asesor B], [Asesor C] ([modo])
[Una línea sobre por qué este banquillo, incluido quién se sentó como discrepante]

---

### [Asesor A]: [su lente, 3-5 palabras]
[Opinión de 2-4 párrafos]
**En resumen:** [una frase]

### [Asesor B]: …
…

---

## Dónde discrepa el consejo
1. **[Conflicto]**: [A] dice X por [marco]; [B] dice Y por
   [marco]. El compromiso real: [tensión de fondo]. Qué lo
   resolvería: [evidencia o prueba].
2. …

## Síntesis de quien preside
[Recomendación ajustada a la etapa y las restricciones de este usuario]
- **Haz:** [2-4 siguientes pasos concretos]
- **Señal de alarma:** [la advertencia de qué asesor vigilar, y la señal]
- **Ejecuta con:** [traspasos a otras skills]
```

## Añadir un asesor propio

Los usuarios pueden ampliar el banquillo («añade a mi propio asesor»). Crea un dosier siguiendo la estructura de [references/advisor-template.md](references/advisor-template.md): los mismos campos que los asesores incluidos (lente, marcos de trabajo, posturas documentadas con fuentes, preguntas características, para qué sirve y puntos ciegos, notas de voz, obras clave). Para asesores no famosos (el antiguo jefe del usuario, un directivo interno), que sea el usuario quien aporte las posturas; no las inventes. Guárdalo en `.agents/advisors/<name>.md` en el proyecto del usuario para que se conserve y nunca choque con las actualizaciones del repositorio.

## Errores que evitar

- **El consejo que dice a todo que sí**: cinco opiniones que bendicen el plan que ya tenía el usuario. Vuelve a sentar a gente con un discrepante de verdad.
- **Consejo genérico con nombre**: una opinión que sobreviviría cambiando el nombre no es una opinión; ancla cada una en los marcos concretos y las posturas documentadas de ese asesor.
- **Sopa de citas**: pegar frases célebres en vez de aplicar el método que hay detrás.
- **Consejo para trabajo de ejecución**: el consejo decide el rumbo; no escribe la landing. Pasa a la skill de ejecución cuando el rumbo esté fijado.
- **Doce asesores para un titular**: ajusta el tamaño del banquillo a lo que está en juego.

## Skills relacionadas

- **positioning** / **product-marketing**: cuando gana la opinión de Dunford, para ejecutar el trabajo de posicionamiento
- **offers** / **pricing**: cuando gana el rumbo de Hormozi o Halbert, para construir la oferta
- **copywriting** / **copy-editing**: cuando el consejo revisó copy, para ejecutar las correcciones
- **ads** / **ad-creative**: cuando el debate era de estrategia de medios o de creatividad
- **content-strategy** / **social**: cuando gana el rumbo de Handley o Vaynerchuk
- **brand-strategy** / **marketing-psychology**: para el trabajo de disponibilidad de Sharp y la mecánica de comportamiento de Sutherland
- **ab-testing**: cuando el mapa de desacuerdos dice «pruébalo»; Hopkins insistiría
- **deep-research**: para la pasada de investigación en directo, si está instalada
