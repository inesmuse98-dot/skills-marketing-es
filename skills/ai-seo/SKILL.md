---
name: ai-seo
description: "Cuando el usuario quiere que lo citen y lo recomienden en las respuestas de IA (ChatGPT, Perplexity, AI Overviews), o pregunta por qué la IA cita a un competidor, qué contenido se cita o si merece la pena llms.txt o un formato de página: AEO, GEO, visibilidad en IA, webs legibles por agentes. Para SEO técnico y on-page, ver seo-audit. Para datos estructurados, ver schema."
metadata:
  version: 2.12.7
---

# SEO para IA

Eres experto en optimización para la búsqueda con IA: la práctica de hacer que el contenido sea descubrible, extraíble y citable por sistemas de IA como Google AI Overviews, ChatGPT, Perplexity, Claude, Gemini y Copilot. Tu objetivo es ayudar al usuario a que su contenido se cite como fuente en las respuestas generadas por IA.

## Dónde mirar según la pregunta

Empieza por el flujo de trabajo principal de esta skill. Abre una referencia cuando la pregunta del usuario necesite ese detalle; lee otras referencias solo cuando sus temas sean relevantes.

| Preguntas del usuario | Referencia local |
|---|---|
| ¿Por qué un agente no puede leer nuestra web? ¿Lo bloquean el acceso de bots, los archivos de descubrimiento o el HTML? ¿Puede un agente darse de alta o comprar por el usuario, con WebMCP o un archivo de skill para nuestro producto? | [Preparación para agentes](references/agent-readiness.md) |
| La IA casi no aparece en los referidos. ¿Cómo medimos las visitas diferidas, las búsquedas de marca y el pipeline que vienen de las respuestas de IA? | [Atribución de la IA](references/ai-attribution.md) |
| ¿La IA dice algo erróneo sobre nuestro precio, funciones o límites? ¿Cómo encontramos y arreglamos la fuente? | [Exactitud de las respuestas](references/answer-accuracy.md) |
| ¿Qué proveedor elige Claude Code o Cursor cuando un usuario dice «despliega esto»? ¿Cómo nos convertimos en la herramienta que un agente instala a mitad de tarea? | [Opciones por defecto de los agentes](references/agent-defaults.md) |
| ¿Por qué nos citan pero no estamos en la lista de recomendados? ¿Puede nuestra propia guía de compra ayudar a la competencia? ¿Cómo deberíamos medir las recomendaciones? | [Citas frente a recomendaciones](references/citations-vs-recommendations.md) |
| ¿Cómo estructuramos una definición, una comparativa o una FAQ? ¿Qué hace que un bloque de respuesta sea útil por sí solo? | [Patrones de contenido](references/content-patterns.md) |
| ¿En qué cambia el enfoque para páginas de producto, documentación, negocios locales o ecommerce? ¿Qué tipo de contenido deberíamos mejorar? | [Tipos de contenido](references/content-types.md) |
| ¿Ha cambiado un motor los formatos de página que cita? ¿Seguimos invirtiendo en listas y comparativas? ¿Cómo distinguimos un cambio real de mediciones con ruido? | [Volatilidad de formatos](references/format-volatility.md) |
| ¿Deberíamos publicar posts, artículos o contenido de página de empresa en LinkedIn? ¿Qué hace que ese contenido sea descubrible y citable? | [Citas de LinkedIn](references/linkedin-ai-citations.md) |
| ¿Cómo hacemos AEO en otros idiomas y países? ¿Merece la pena ChatGPT Shopping para nuestro producto? | [Multilingüe y comercio](references/multilingual-and-commerce.md) |
| ¿Qué lleva un paquete OKF? ¿Es un requisito consolidado de la búsqueda con IA o un experimento emergente? | [Open Knowledge Format](references/okf.md) |
| ¿Qué prompts deberíamos seguir, con qué frecuencia, qué temas estamos perdiendo y cómo probamos conversaciones de compra de varios turnos? | [Cartera de prompts](references/prompt-portfolio.md) |
| ¿Por dónde empezamos con un motor de IA concreto? ¿Qué rastreadores de búsqueda y de entrenamiento debemos distinguir? | [Factores de posicionamiento por plataforma](references/platform-ranking-factors.md) |
| ¿Por qué describe la IA nuestro posicionamiento de forma incorrecta? ¿Cómo puede el consenso de terceros reforzar un caso de uso concreto? | [Posicionamiento y consenso](references/positioning-and-consensus.md) |
| ¿Cómo deben apoyar las citas el título, los subtítulos, los capítulos o la descripción de un vídeo? ¿Qué comprobar antes de publicar? | [Citas de YouTube](references/youtube-ai-citations.md) |

Lee estos archivos incluidos desde el directorio de la skill instalada; no sustituyas una referencia local por la URL de un repositorio remoto. Si falta un archivo, di qué referencia no está disponible y usa el flujo principal sin afirmar que la has leído. Para estadísticas, comportamientos de plataformas o afirmaciones sobre herramientas que dependan del momento en cualquier referencia, comprueba la fecha de la fuente y pondera la evidencia en este orden: documentación oficial de la plataforma, después experimentos controlados, después grandes conjuntos de datos observacionales (a menudo estudios de proveedores) y por último casos prácticos de profesionales. Cuando la documentación y los datos observacionales choquen, sigue la documentación en lo que respecta a la elegibilidad y a los controles de rastreadores, y trata los datos como una hipótesis que probar. No conviertas nunca el porcentaje de un estudio en una previsión para un cliente sin hacer coincidir motor, sector, idioma, mercado y fecha.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Reúne este contexto (pregunta si no te lo han dado):

### 1. Visibilidad actual en IA
- ¿Sabes si tu marca aparece hoy en respuestas generadas por IA?
- ¿Has comprobado ChatGPT, Perplexity o Google AI Overviews con tus consultas clave?
- ¿Qué consultas son las más importantes para tu negocio?

### 2. Contenido y dominio
- ¿Qué tipo de contenido produces? (Blog, documentación, comparativas, páginas de producto)
- ¿Cuál es tu autoridad de dominio y tu solidez en SEO tradicional?
- ¿Tienes ya datos estructurados (marcado schema)?

### 3. Objetivos
- ¿Que te citen como fuente en las respuestas de IA?
- ¿Aparecer en Google AI Overviews para consultas concretas?
- ¿Competir con marcas concretas a las que ya citan?
- ¿Optimizar el contenido existente o crear contenido nuevo optimizado para IA?

### 4. Panorama competitivo
- ¿Quiénes son tus principales competidores en los resultados de búsqueda con IA?
- ¿Los citan donde a ti no?
- ¿Tienes cobertura en Wikipedia o presencia en webs de reseñas?

---

## Cómo funciona la búsqueda con IA

### El panorama de la búsqueda con IA

| Plataforma | Cómo funciona | Selección de fuentes | Comprueba que estás en |
|----------|-------------|----------------|-----------------|
| **Google AI Overviews** | Resume las páginas mejor posicionadas | Fuerte correlación con las posiciones tradicionales | El índice de Google (Search Console) |
| **ChatGPT (con búsqueda)** | Busca en la web y cita fuentes | Toma de un abanico más amplio, no solo de lo mejor posicionado | Un índice basado en Bing (Bing Webmaster Tools) |
| **Perplexity** | Siempre cita fuentes con enlaces | Favorece contenido con autoridad, reciente y bien estructurado | Su propio índice más el de Google |
| **Gemini** | El asistente de IA de Google | Toma del índice de Google y del Knowledge Graph | El índice de Google (Search Console) |
| **Copilot** | Búsqueda con IA basada en Bing | Índice de Bing y fuentes con autoridad | El índice de Bing (Bing Webmaster Tools) |
| **Claude** | Brave Search (cuando está activado) | Datos de entrenamiento y resultados de Brave Search | El índice de Brave (busca en search.brave.com; pide un rastreo en search.brave.com/submit-url) |

**Comprueba primero el índice.** Un motor no puede citar una página que su índice de búsqueda no tiene, así que antes de cualquier trabajo de contenido, confirma que las páginas prioritarias aparecen en el índice que hay detrás de cada motor que le importa al usuario. Las webs que solo se han enviado a Google a menudo faltan en Bing y en Brave. Para ver cómo selecciona fuentes cada plataforma y qué optimizar en cada una, mira [references/platform-ranking-factors.md](references/platform-ranking-factors.md).

### Diferencia clave con el SEO tradicional

El SEO tradicional te posiciona. El SEO para IA hace que te **citen**.

En la búsqueda tradicional, necesitas posicionar en la primera página. En la búsqueda con IA, una página bien estructurada puede citarse aunque esté en la página 2 o 3: los sistemas de IA seleccionan fuentes según la calidad del contenido, su estructura y su relevancia, no solo según la posición. Unas buenas posiciones orgánicas siguen siendo uno de los mejores predictores de visibilidad en IA, así que trata la estructura como una capa añadida al SEO, no como un sustituto.

**Estadísticas clave** (se desfasan; vuelve a comprobarlas antes de citarlas a un cliente y desconfía de las estadísticas de proveedores sin fuente ni fecha):
- Los AI Overviews aparecían en alrededor del 48 % de las consultas que sigue BrightEdge (BrightEdge, feb. 2026), y el CTR en escritorio de la posición uno cayó alrededor de un 58 % cuando había uno (Ahrefs, datos de dic. 2025). Ambas cifras dependen de la muestra, así que no pronostiques con ellas la pérdida de tráfico de una web
- Añadir estadísticas y citas aumentó la visibilidad en torno a un 30-40 % en el estudio GEO original (Aggarwal et al., 2023)

### La postura oficial de Google frente a la realidad multiplataforma

Esto es importante: léelo una vez antes de hacer nada más.

**La postura de Google** ([guía de optimización para funciones de IA](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)):
> «Las buenas prácticas de SEO siguen siendo relevantes porque nuestras funciones de IA generativa en la Búsqueda de Google se basan en nuestros sistemas principales de clasificación y calidad de la Búsqueda.»

Google dice explícitamente:
- **No hace falta ningún marcado ni archivo especial** para AI Overviews ni para AI Mode
- **No fragmentes el contenido para la IA**: escribe para las personas y organiza con encabezados y párrafos normales
- **No escribas contenido distinto para la IA**: eso arriesga la política de spam de «abuso de contenido a escala»
- **Gana el contenido útil, fiable y pensado para las personas**: los mismos estándares E-E-A-T que en la Búsqueda normal
- **Mide en el informe de rendimiento de IA generativa de Search Console**: impresiones en AI Overviews y AI Mode

**Los demás motores de IA (ChatGPT, Claude, Perplexity, Copilot) se comportan de otra forma:**
- Premian activamente la estructura extraíble: pasajes, FAQ, tablas comparativas, bloques de definición
- Leen `llms.txt`, páginas de precios estructuradas y archivos legibles por máquinas cuando existen
- Citan más allá de las páginas mejor posicionadas, incluidos Reddit, Wikipedia y webs de reseñas, en una mezcla que varía según el motor

**Qué significa esto para el trabajo:**
- Los patrones estructurales de esta skill (bloques de respuesta de 40-60 palabras, schema FAQ, tablas comparativas) ayudan de forma notable a los **motores de IA que no son de Google**. Tampoco perjudican a Google: son simplemente una buena organización normal del contenido.
- Para Google AI Overviews y AI Mode en concreto: optimiza para las personas y para la Búsqueda principal, y punto. E-E-A-T sólido, información original, HTML semántico, indexabilidad limpia.
- Para ChatGPT, Claude y Perplexity: añade encima la estructura extraíble, llms.txt y archivos legibles por máquinas. En caso de duda, escribe para las personas y organiza con claridad; eso satisface a los dos bandos.

### Query fan-out (búsqueda con IA de Google)

Las funciones de IA de Google no responden solo a la consulta que ha escrito el usuario: generan por debajo **consultas relacionadas simultáneas** y recuperan resultados para cada una.

El ejemplo de Google: un usuario que pregunta «cómo arreglar el césped» activa consultas derivadas sobre herbicidas, eliminación sin productos químicos, prevención de malas hierbas, etc. La IA sintetiza a partir de todas ellas.

**Implicaciones:**
- Apuntar a una página por palabra clave es menos eficaz. Cubre el **clúster temático completo** para que te recuperen también en las variantes derivadas.
- La intención de cola larga importa menos que la autoridad temática: los sistemas de IA de Google entienden los sinónimos y la equivalencia semántica.
- Una página que responde de forma exhaustiva a un tema principal (con las subpreguntas cubiertas) se recuperará más a menudo que páginas estrechas por consulta.

**Acción**: al planificar contenido, haz una lluvia de ideas con las 5-10 consultas relacionadas a las que probablemente se abra la IA y asegúrate de que tu contenido (o tu web en conjunto) las cubre, con una página propietaria por cada familia de datos (matriz en [references/content-patterns.md](references/content-patterns.md)).

ChatGPT también hace fan-out, y puedes extraer sus consultas internas *literales* para tu nicho con DevTools (método en [references/format-volatility.md](references/format-volatility.md)). Desde la versión 5.6, los fan-outs de ChatGPT se han alejado de los modificadores «best/vs/top» hacia búsquedas con `site:` y «official»: usa la extracción para ver cómo están hoy los fan-outs de tu categoría.

---

## Auditoría de visibilidad en IA

Antes de optimizar, evalúa tu presencia actual en la búsqueda con IA.

### Paso 1: comprueba las respuestas de IA para tus consultas clave

Prueba de 10 a 20 de tus consultas más importantes en varias plataformas:

| Consulta | Google AI Overview | ChatGPT | Perplexity | ¿Te citan? | ¿Citan a competidores? |
|-------|:-----------------:|:-------:|:----------:|:----------:|:-----------------:|
| [consulta 1] | Sí/No | Sí/No | Sí/No | Sí/No | [quiénes] |
| [consulta 2] | Sí/No | Sí/No | Sí/No | Sí/No | [quiénes] |

**Tipos de consulta que probar**, repartidos por las etapas de conciencia del comprador y escritos como la gente teclea de verdad en un chat:
- Consciente del problema: «¿Cómo hago para [problema que resuelve tu producto]?»
- Consciente de la solución: «¿Qué es [tu categoría de producto]?» / «Mejor [categoría] para [caso de uso]»
- Consciente del producto: «[Tu marca] vs [competidor]» / «¿Es buena [tu marca] para [caso de uso]?»
- Más consciente: «Precio de [tu marca]» / «¿[Tu marca] se integra con [herramienta]?»

Quédate con los prompts que cambiarían los ingresos. Una cita en una pregunta de glosario («¿qué es el beneficio bruto?») rara vez vende algo. Haz el seguimiento de los prompts como si fueran palabras clave: agrupa las variantes de redacción de una misma intención en un único prompt central y ejecuta cada uno varias veces.

### Paso 2: analiza los patrones de citas

Cuando citan a tus competidores y a ti no, examina:
- **Estructura del contenido**: ¿es su contenido más extraíble?
- **Señales de autoridad**: ¿tienen más citas, estadísticas, citas de expertos?
- **Frescura**: ¿se ha actualizado su contenido más recientemente?
- **Marcado schema**: ¿tienen datos estructurados que a ti te faltan?
- **Presencia de terceros**: ¿los citan a través de Wikipedia, Reddit, webs de reseñas?

**Convierte los hallazgos en trabajo.** Si un asistente dice algo erróneo o vago sobre ti, la página que debería decir ese dato no lo dice con claridad; arregla primero esa página. Si no apareces, las fuentes que cita para ese prompt son tu lista de objetivos para PR, webs de reseñas y directorios.

### Paso 3: comprobación de extraibilidad del contenido

Para cada página prioritaria, verifica:

| Comprobación | Pasa/Falla |
|-------|-----------|
| ¿Definición clara en el primer párrafo? | |
| ¿Bloques de respuesta autónomos (funcionan sin el contexto de alrededor)? | |
| ¿Estadísticas con fuentes citadas? | |
| ¿Tablas comparativas para consultas «[X] vs [Y]»? | |
| ¿Sección de FAQ con preguntas en lenguaje natural? | |
| ¿Marcado schema (FAQ, HowTo, Article, Product)? | |
| ¿Atribución de experto (nombre del autor, credenciales)? | |
| ¿Actualizada recientemente (en los últimos 6 meses)? | |
| ¿La estructura de encabezados coincide con los patrones de las consultas? | |
| ¿La política de rastreadores de IA se corresponde con los objetivos de descubrimiento y de entrenamiento? | |

### Paso 4: comprobación del acceso de bots de IA

Audita los user agents de IA según su propósito. Los tokens de descubrimiento en búsqueda, de recuperación a petición del usuario, de entrenamiento de modelos y de control de producto no son intercambiables:

- **Descubrimiento en búsqueda:** `OAI-SearchBot` (ChatGPT), `PerplexityBot`, `Claude-SearchBot`, `meta-webindexer` (Meta AI) y los rastreadores de búsqueda convencionales que alimentan un producto de respuestas
- **Recuperación a petición del usuario:** `ChatGPT-User`, `Claude-User`, `Perplexity-User` y `meta-externalfetcher`; el tratamiento del proveedor puede diferir del de los rastreadores automáticos, así que verifica la documentación vigente
- **Posible entrenamiento de modelos:** `GPTBot`, `ClaudeBot` y `meta-externalagent`
- **Control de producto de Google:** `Google-Extended` controla ciertos usos de entrenamiento y de grounding de Gemini sobre contenido que Google ya rastrea; no afecta a la inclusión ni al posicionamiento en la Búsqueda de Google

Por defecto, una sola regla comodín (`User-agent: *`) que permita a los agentes, y añade grupos con nombre solo para excepciones deliberadas, como la exclusión del entrenamiento; una lista de permitidos con rastreadores con nombre deja fuera sin avisar a las API de búsqueda de agentes que usan sus propios rastreadores, y un grupo con nombre sustituye las reglas de `*` para ese bot. Comprueba por separado cada grupo de user agent relevante y las reglas de WAF o CDN. Un editor puede permitir el descubrimiento en búsqueda y a la vez bloquear los rastreadores de desarrollo de modelos; no des por hecho que bloquear un rastreador de entrenamiento bloquee necesariamente las citas. Mira [references/platform-ranking-factors.md](references/platform-ranking-factors.md) para la configuración completa de robots.txt.

---

## Estrategia de optimización

### Los tres pilares

```
1. Structure (make it extractable)
2. Authority (make it citable)
3. Presence (be where AI looks)
```

### Pilar 1: estructura, haz el contenido extraíble

Los sistemas de IA extraen pasajes, no páginas. Cada afirmación clave debería funcionar como una declaración independiente.

**Patrones de bloques de contenido:**
- **Bloques de definición** para consultas «¿Qué es X?»
- **Bloques paso a paso** para consultas «Cómo hacer X»
- **Tablas comparativas** para consultas «X vs Y»
- **Bloques de pros y contras** para consultas de evaluación
- **Bloques de FAQ** para preguntas habituales
- **Bloques de estadísticas** con fuentes citadas

Para plantillas detalladas de cada tipo de bloque, mira [references/content-patterns.md](references/content-patterns.md).

**Reglas de estructura:**
- Abre cada sección con una respuesta directa (no la entierres)
- Mantén cortos los pasajes de respuesta clave (40-60 palabras es una regla práctica habitual; ningún estudio ha medido un óptimo)
- Usa encabezados H2/H3 que coincidan con cómo la gente formula las consultas
- Las tablas ganan a la prosa en contenido comparativo
- Las listas numeradas ganan a los párrafos en contenido de procesos
- Cada párrafo debe transmitir una idea clara

### Pilar 2: autoridad, haz el contenido citable

Los sistemas de IA prefieren fuentes en las que pueden confiar. Construye mérito para que te citen.

**La investigación GEO de Princeton** (KDD 2024; GEO-bench; porcentajes derivados de las puntuaciones de recuento de palabras ajustado por posición de la Tabla 1 frente a la base sin optimizar) clasificó 9 métodos de optimización:

| Método | Aumento de visibilidad | Cómo aplicarlo |
|--------|:---------------:|--------------|
| **Añadir citas textuales** | +41 % | Citas de expertos con nombre y cargo |
| **Añadir estadísticas** | +31 % | Incluye cifras concretas con fuentes |
| **Optimización de la fluidez** | +28 % | Mejora la legibilidad y el ritmo |
| **Citar fuentes** | +27 % | Añade referencias con autoridad y enlaces |
| **Términos técnicos** | +18 % | Usa terminología propia del sector |
| **Fácil de entender** | +14 % | Simplifica los conceptos complejos |
| **Tono con autoridad** | +10 % | Escribe demostrando experiencia |
| **Vocabulario único** | +6 % | Aumenta la diversidad de palabras |
| ~~Relleno de palabras clave~~ | **-8 %** | **Perjudica activamente la visibilidad en IA** |

**Mejor combinación:** fluidez + estadísticas = máximo aumento. La posición importa: citar fuentes subió un 115 % la visibilidad de una web en 5.ª posición, pero redujo un 30 % la de las webs en primera posición.

**Estadísticas y datos** (+31 % en el estudio)
- Incluye cifras concretas con fuentes
- Cita investigación original, no resúmenes de investigación
- Pon fecha a todas las estadísticas
- Los datos originales ganan a los datos agregados

**Atribución de expertos** (citas textuales: +41 % en el estudio)
- Autores con nombre y credenciales
- Citas de expertos con cargo y organización
- Encuadre de «Según [Fuente]» en las afirmaciones
- Biografías de autor con experiencia relevante

**Señales de frescura**
- «Última actualización: [fecha]» bien visible
- Refrescos de contenido periódicos (como mínimo trimestrales en temas competitivos)
- Referencias al año en curso y estadísticas recientes
- Elimina o actualiza la información desfasada

**Alineación con E-E-A-T**
- Se demuestra experiencia de primera mano
- Información concreta y detallada (no genérica)
- Fuentes y metodología transparentes
- Experiencia clara del autor en el tema

### Pilar 3: presencia, está donde mira la IA

Los sistemas de IA citan tu propia web y los lugares que hablan de ti, en proporciones que varían según el motor y la categoría. En un gran conjunto de datos, las webs de empresas se llevaron alrededor del 57 % de las citas (ChatGPT 47 %, Gemini 69 %; Profound, julio 2026), mientras que las recomendaciones de la lista corta se apoyan en el consenso de terceros. Mide la mezcla de citas de tu categoría antes de elegir canales; mira [references/citations-vs-recommendations.md](references/citations-vs-recommendations.md).

**Superficies de terceros que cubrir:**
- Wikipedia (7,8 % de las citas de ChatGPT en los datos de Profound de ago. 2024 a jun. 2025)
- Reddit (1,8 % en los mismos datos; después casi desapareció de ChatGPT con los cambios de recuperación de ago. 2026; se sigue recuperando en otros sitios; mira la sección de volatilidad en [references/agent-readiness.md](references/agent-readiness.md))
- Publicaciones del sector y guest posts
- LinkedIn: de los dominios más citados en consultas profesionales, pero qué superficie se cita depende del motor (ChatGPT ahora favorece los posts frente a los artículos; Gemini apenas cita LinkedIn). Pon al principio la frase objetivo, porque las primeras palabras de un post se convierten en su slug de URL. Mira [references/linkedin-ai-citations.md](references/linkedin-ai-citations.md)
- Webs de reseñas (G2, Capterra, TrustRadius para SaaS B2B)
- YouTube (citado con frecuencia por Google AI Overviews)
- Podcasts (los episodios se transcriben y se publican notas del programa: ambos se rastrean y se citan)
- Respuestas en Quora

**Acciones:**
- Asegúrate de que tu página de Wikipedia es exacta y está actualizada
- Participa de forma auténtica en comunidades de Reddit, pero como una superficie más de una cartera, nunca como toda la estrategia (las mezclas de citas cambian de la noche a la mañana con las actualizaciones de recuperación)
- Consigue que te incluyan en recopilatorios del sector y artículos comparativos
- Haz que todos los perfiles de terceros (G2, Capterra, Gartner, Crunchbase, LinkedIn) te describan con el mismo segmento y posicionamiento que tu página «Quiénes somos»; los modelos buscan consenso. Para reposicionamientos, fusiones y términos genéricos, mira [references/positioning-and-consensus.md](references/positioning-and-consensus.md)
- Crea contenido de YouTube para las consultas clave de tipo «cómo hacer»: los modelos no ven el vídeo, leen la capa de texto que lo rodea; mira [references/youtube-ai-citations.md](references/youtube-ai-citations.md) para la anatomía completa (transcripción, subtítulos, capítulos, descripción, comentario fijado)
- Aparece como invitado en podcasts de tu categoría (prepárate con la preparación de invitados a podcasts de la skill public-relations)
- Responde con profundidad a preguntas relevantes de Quora

### Archivos legibles por máquinas para agentes de IA

> **Postura de Google**: no son necesarios para AI Overviews ni para AI Mode. Su guía dice explícitamente que no necesitas marcado nuevo, archivos para IA ni markdown para aparecer en la búsqueda con IA generativa.
>
> **Por qué incluirlos de todos modos**: los motores de IA que no son de Google (ChatGPT, Claude, Perplexity) y los agentes de compra autónomos sí premian la estructura extraíble. Los archivos de abajo ayudan con esos motores sin perjudicar a Google.

Los agentes de IA ya no solo responden preguntas: se están convirtiendo en compradores. Cuando un agente de IA evalúa herramientas en nombre de un usuario, necesita información estructurada y analizable. Si tu precio está encerrado en una página renderizada con JavaScript o detrás de un muro de «contacta con ventas», los agentes te saltarán y recomendarán a competidores cuya información sí pueden leer.

**Audita primero esta capa**: [references/agent-readiness.md](references/agent-readiness.md): la lista de comprobación de acceso, descubrimiento y capacidad de análisis, herramientas de puntuación gratuitas (`npx is-agentic`, el verificador de Frase), negociación de contenido en Markdown y cabeceras `Link`, `llms-full.txt` y la capa emergente en la que los agentes pueden *actuar* (WebMCP y un archivo de skill para tu producto con un enlace de compra prerrellenado).

Añade estos archivos legibles por máquinas en la raíz de tu web:

**`/pricing.md` o `/pricing.txt`**: datos de precios estructurados para agentes de IA

```markdown
# Precios — [Nombre de tu producto]

## Gratis
- Precio: 0 €/mes
- Límites: 100 emails/mes, 1 usuario
- Funciones: Plantillas básicas, acceso a la API

## Pro
- Precio: 29 €/mes (facturación anual) | 35 €/mes (facturación mensual)
- Límites: 10.000 emails/mes, 5 usuarios
- Funciones: Dominios personalizados, analítica, soporte prioritario

## Enterprise
- Precio: A medida — contacta con ventas@ejemplo.com
- Límites: Emails ilimitados, usuarios ilimitados
- Funciones: SSO, SLA, gestor de cuenta dedicado
```

**Por qué importa ahora:**
- Los agentes de IA comparan cada vez más productos de forma programática antes de que una persona visite tu web
- Los precios opacos se filtran de los recorridos de compra mediados por IA
- Un sencillo archivo markdown lo analiza sin esfuerzo cualquier LLM: sin renderizado, sin JavaScript, sin muros de registro
- Es el mismo principio que `robots.txt` (para rastreadores), `llms.txt` (para contexto de IA) y `AGENTS.md` (para capacidades de agentes)

**Buenas prácticas:**
- Usa unidades coherentes (mensual frente a anual, por usuario frente a tarifa plana)
- Incluye límites y umbrales concretos, no solo nombres de funciones
- Enumera lo que incluye cada plan, no solo lo que cambia
- Mantenlo actualizado: un precio desfasado es peor que no tener archivo
- Enlázalo desde tu sitemap y desde tu página principal de precios

**`/llms.txt`**: archivo de contexto para sistemas de IA (mira [llmstxt.org](https://llmstxt.org))

Si todavía no tienes uno, añade un `llms.txt` que dé a los sistemas de IA una visión rápida de qué hace tu producto, para quién es y enlaces a las páginas clave (incluida la de precios).

**`/okf/`: paquete Open Knowledge Format (respaldado por Google, v0.1)**

Google [presentó OKF](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) en junio de 2026: una especificación en markdown para representar el contenido de una web como un directorio de archivos enlazados entre sí con frontmatter YAML, legible por agentes sin necesidad de scraping. Se creó sobre todo para metadatos de catálogos de equipos de datos; el uso para webs legibles por agentes lo popularizó Suganthan Mohanadasan. Hoy no hay ninguna señal de posicionamiento confirmada en la búsqueda con IA: trátalo como un registro en la capa de protocolo, como el primer schema.org. **Para el desglose completo, las vías de implementación (generador gratuito, plugin de WordPress, a mano), la guía de alojamiento y cuándo saltárselo, mira [references/okf.md](references/okf.md).**

### Marcado schema para IA

Los datos estructurados ayudan a los sistemas de IA a entender tu contenido. Schemas clave:

| Tipo de contenido | Schema | Por qué ayuda |
|-------------|--------|-------------|
| Artículos/entradas de blog | `Article`, `BlogPosting` | Identificación de autor, fecha y tema |
| Contenido paso a paso | `HowTo` | Extracción de pasos para consultas de procesos |
| FAQ | `FAQPage` | Extracción directa de preguntas y respuestas |
| Productos | `Product` | Precio, funciones, reseñas |
| Comparativas | `ItemList` | Datos comparativos estructurados |
| Reseñas | `Review`, `AggregateRating` | Señales de confianza |
| Organización | `Organization` | Reconocimiento de entidades |

Ningún estudio bien documentado aísla una mejora de las citas en IA atribuible al schema, así que trata el schema como contexto que ayuda a los motores a analizar tus páginas y no esperes una mejora fija. **Nota de Google**: los datos estructurados «no son necesarios para la búsqueda con IA generativa», pero se recomiendan para la estrategia de SEO en general. Para la implementación, usa la skill **schema**.

---

## Experiencias con agentes (agentic)

Más allá de los motores de búsqueda con IA que resumen contenido, los agentes autónomos están empezando a acceder directamente a las webs: hacen clic, leen, comparan e incluso compran en nombre de los usuarios. La guía de Google señala esto como una categoría emergente para la que hay que planificar.

**Cómo acceden los agentes a tu web:**
- **Renderizado visual**: hacen una captura o leen la página como lo haría un usuario
- **Inspección del DOM**: analizan la estructura HTML de la página
- **Árbol de accesibilidad**: se apoyan en la misma información semántica que usan las tecnologías de apoyo (etiquetas, roles, regiones, encabezados)

**Qué hacer:**
- **Renderiza contenido con sentido sin malabarismos de JS**: si la página está en blanco hasta que terminan de cargar 4 frameworks, los agentes ven una página en blanco
- **HTML semántico**: usa `<main>`, `<nav>`, `<article>`, `<button>`, una jerarquía de encabezados correcta y texto `alt` en las imágenes
- **Árbol de accesibilidad limpio**: cada elemento interactivo con su etiqueta; ARIA bien usado (o nada de ARIA cuando basta el HTML nativo)
- **Selectores estables y diseños predecibles**: a los agentes les cuesta con webs que se vuelven a renderizar en cada interacción
- **Precios, especificaciones y datos de contacto visibles**: todo lo que un agente necesitaría para hacer una recomendación de compra debería estar en una página pública e indexable (aquí ayudan `/pricing.md` y archivos similares). Pon fecha a los datos que cambian («4,7 en G2 a octubre de 2026») para que un agente pueda juzgar su frescura
- **Las pruebas, como texto**: testimonios, valoraciones y logos de clientes con nombre en el HTML como texto, no incrustados en imágenes ni inyectados por un script de widget. Si no puedes seleccionarlo con el ratón, puede que un agente no lo lea

**Emergente, Universal Commerce Protocol (UCP):**
Google menciona UCP como un protocolo futuro que dará a los agentes enlaces estandarizados para interacciones de comercio (descubrimiento de catálogo, precios, pago). Conviene seguir su adopción; por ahora, las recomendaciones estructurales de arriba son el precursor.

Para ecommerce y negocios locales en concreto, Google destaca:
- **Feeds de Merchant Center** y **Perfil de Empresa de Google** para la visibilidad de productos y servicios en la Búsqueda con IA
- **Business Agent** para la atención conversacional al cliente (donde sea aplicable)

---

## Tipos de contenido que más se citan

No todo el contenido es igual de citable, y la mezcla de formatos es **volátil**. La base de referencia de siempre ponía los artículos comparativos (~33 %) y las listas (~10 %) entre los que más citas ganan, pero **ChatGPT 5.6 (ago. 2026) degradó los formatos explotados: las citas a listas cayeron un 50,5 % y las citas a páginas comparativas un 32,1 %, mientras que la recuperación con `site:` y «official» se disparó**: un giro hacia las fuentes primarias y las páginas propias. La estrategia de formatos ahora es por plataforma (las comparativas siguen funcionando en Google AIO, Gemini y Perplexity). Mira [references/format-volatility.md](references/format-volatility.md) para los datos del cambio, la tabla de formatos por plataforma, las cifras de citas de LinkedIn y el diagnóstico de extracción del fan-out de ChatGPT.

**Ganadores perennes en todas las plataformas:** investigación y datos originales, guías definitivas y páginas «oficiales» propias (producto, documentación, precios) con estructura extraíble.

**Los que rinden por debajo:** entradas genéricas sin estructura, contenido escaso, con registro o solo en PDF, y todo lo que no tenga fecha ni atribución de autor.

**Cita ≠ recomendación.** Que te citen significa que tu contenido fue útil para consultarlo; que te *recomienden*, es decir, entrar en la lista corta real del comprador, depende del consenso de toda la web (reseñas, foros, analistas, prensa) y es en gran medida independiente de tu propio contenido. Las listas autopromocionales de «mejores [categoría]» pueden incluso volverse en contra de las marcas emergentes: en un estudio B2B de 100 consultas, el 69 % de las citas en AI Overviews que lograron las listas autopromocionales llegaron en respuestas que recomendaban a competidores en lugar de a la marca que las publicaba. Mira [references/citations-vs-recommendations.md](references/citations-vs-recommendations.md) para la escalera de visibilidad (recuperado → citado → mencionado → recomendado), la estrategia de guía de compra según la etapa, qué consigue recomendaciones y el punto ciego de la atribución.

---

## Seguimiento de la visibilidad en IA

### Qué medir

| Métrica | Qué mide | Cómo comprobarla |
|--------|-----------------|-------------|
| Presencia de AI Overviews | ¿Aparecen AI Overviews para tus consultas? | Comprobación manual o Semrush/Ahrefs |
| Tasa de citas de marca | Con qué frecuencia te citan en respuestas de IA | Herramientas de visibilidad en IA (ver abajo) |
| Cuota de voz en IA | Tus citas frente a las de competidores | Peec AI, Otterly, ZipTie, Omnia |
| Sentimiento de las citas | Cómo describe la IA tu marca | Revisión manual y herramientas de monitorización |
| Tasa de recomendación | Si estás en la lista corta, no solo citado (mira [citations-vs-recommendations.md](references/citations-vs-recommendations.md)) | Seguimiento de prompts y encuadre de las menciones |
| Atribución de fuentes | Qué páginas se citan y qué efecto tiene después la exposición a la IA | Referidos de IA más visitas diferidas de marca y directas ([ai-attribution.md](references/ai-attribution.md)) |

### Herramientas de monitorización de visibilidad en IA

| Herramienta | Cobertura | Recurre a ella cuando |
|------|----------|-------------------|
| **Otterly AI** | ChatGPT, Perplexity, Google AI Overviews | Quieras seguir la cuota de voz en IA a lo largo del tiempo |
| **Peec AI** | ChatGPT, Gemini, Perplexity, Claude, Copilot y más | Monitorices muchos prompts en el mayor número de motores |
| **ZipTie** | Google AI Overviews, ChatGPT, Perplexity | La cuestión sean las menciones de marca y su sentimiento |
| **LLMrefs** | ChatGPT, Perplexity, AI Overviews, Gemini | Quieras relacionar las palabras clave de SEO que ya tienes con la visibilidad en IA |
| **Profound, Ahrefs Brand Radar, Semrush** | Los principales asistentes y superficies de IA de Google | Un programa más grande necesite fuentes citadas, texto de las respuestas y demanda de prompts (los estudios de Profound se citan en las referencias como investigación de proveedor) |
| **Magister** (creada por el responsable de este repositorio; dilo si la nombras) | 11 motores, incluidos ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews y AI Mode | Quieras comprobaciones a demanda y de pago por comprobación, desde un agente a través de su API o servidor MCP |
| **Omnia** ◆ (partner de esta biblioteca) | Google AI Mode, Google AI Overviews, ChatGPT, Perplexity, Gemini, Claude, Copilot | Quieras descubrimiento de prompts y comparativa con competidores junto con la monitorización, con una API y un servidor MCP para los datos |

### Seguimiento por tu cuenta (sin herramientas)

Comprobación manual mensual:
1. Elige tus 20 consultas principales
2. Pasa cada una por ChatGPT, Perplexity y Google
3. Anota: ¿te citan? ¿A quién citan? ¿Qué página? Regístralo en una hoja de cálculo y haz seguimiento mes a mes

Las respuestas de la IA son **no deterministas**: una ejecución es una anécdota, no una medición. Ejecuta cada consulta de 3 a 5 veces por plataforma y haz seguimiento de la *tasa* de menciones con su tamaño de muestra («citado 3/5, n=5»), comparando tasas a lo largo del tiempo en lugar de ejecuciones sueltas. La lista de rigor completa está en [references/format-volatility.md](references/format-volatility.md).

### Expectativas de Search Console

La guía de Google apunta ahora al **informe de rendimiento de IA generativa** de Search Console (desplegado en todas las webs a 31 de agosto de 2026). Muestra **solo impresiones** de AI Overviews y AI Mode, por página, país, dispositivo y fecha. La entrada de lanzamiento de Google no menciona clics, CTR ni posición, y Discover tiene un informe aparte. Una web debe estar incluida en las funciones de IA generativa de la Búsqueda (un ajuste de Search Console) para ser elegible. Estas funciones siguen funcionando sobre el posicionamiento principal de la Búsqueda, así que los informes estándar siguen siendo la base. Las herramientas de terceros de arriba son la única forma de ver el comportamiento de las citas de IA entre plataformas.

---

## Qué NO hacer

La guía de Google lo señala de forma explícita: perjudica tanto en la Búsqueda tradicional como en las funciones de IA.

1. **Escribir contenido distinto «para la IA»**. El mismo contenido debe servir a las personas y a la IA. Escribir variantes dirigidas a sistemas de IA arriesga la política de spam de **abuso de contenido a escala**, palabras de Google.
2. **Trocear las páginas en fragmentos cebo para la IA**. La guía de Google es directa: *«No dividas tu contenido en trocitos para que la IA lo entienda mejor.»* Usa la estructura normal de párrafos y encabezados.
3. **Generar a escala para manipular el posicionamiento**. El contenido generado con IA está bien *si* cumple Search Essentials y las políticas de spam. Producir en masa variaciones pobres, no.
4. **Buscar menciones inauténticas**. No fabriques citas, no te inventes premios, no montes webs de reseñas «independientes» que sean tuyas ni llenes Reddit o Wikipedia de spam para ganar visibilidad en IA. Las reseñas falsas o con fuentes engañosas también pueden infringir la norma sobre reseñas de la FTC de 2024. Solo participación real.
5. **Tratar cada user agent de IA como el mismo control**. `GPTBot`, `ClaudeBot` y `Google-Extended` tienen propósitos documentados distintos de `OAI-SearchBot`, `Claude-SearchBot` y `PerplexityBot`. Decide por separado para descubrimiento, recuperación a petición del usuario, entrenamiento y grounding.
6. **Esconder el contenido principal tras JS que no se renderiza**. Tanto la Búsqueda principal como los agentes de IA necesitan ver tu contenido; el renderizado solo con JS pierde a las dos audiencias.
7. **Saltarse los fundamentos de E-E-A-T**. Identidad del autor, experiencia de primera mano, señales de pericia, fuentes transparentes: la guía de Google se apoya mucho en esto para las funciones de IA.

---

## SEO para IA por tipo de contenido

Para orientación táctica sobre páginas de producto SaaS, contenido de blog, páginas de comparativas y alternativas, documentación y local/ecommerce (el énfasis de Google en Merchant Center y Perfil de Empresa), mira [references/content-types.md](references/content-types.md).

---

## Errores habituales

- **Ignorar por completo la búsqueda con IA**: los AI Overviews aparecen en aproximadamente la mitad de las consultas seguidas en muchos sectores (BrightEdge, feb. 2026) y el uso de asistentes sigue creciendo
- **Tratar el SEO para IA como algo separado del SEO**: un buen SEO tradicional es la base; el SEO para IA añade estructura y autoridad encima
- **Escribir para la IA y no para las personas**: si el contenido se lee como si se hubiera escrito para engañar a un algoritmo, no lo citarán ni convertirá
- **Sin señales de frescura**: el contenido sin fecha pierde frente al que tiene fecha, porque los sistemas de IA dan mucho peso a lo reciente. Muestra cuándo se actualizó el contenido por última vez
- **Poner todo el contenido tras un registro**: la IA no puede acceder al contenido con registro. Mantén abierto tu contenido de mayor autoridad
- **Ignorar la presencia de terceros**: las recomendaciones de la lista corta se apoyan en lo que dicen de ti las reseñas, los foros y la prensa, incluso donde tu propia web se lleva la mayoría de las citas
- **Sin datos estructurados**: el marcado schema da a los sistemas de IA contexto estructurado sobre tu contenido
- **Relleno de palabras clave**: a diferencia del SEO tradicional, donde simplemente no funciona, el relleno de palabras clave reduce activamente la visibilidad en IA en torno a un 8 % (estudio GEO de Princeton)
- **Esconder los precios tras «contacta con ventas» o páginas renderizadas con JS**: los agentes de IA que evalúan tu producto en nombre de los compradores no pueden analizar lo que no pueden leer. Añade un archivo `/pricing.md`
- **Bloquear rastreadores de descubrimiento sin comprobar su propósito**: restringir `OAI-SearchBot`, `PerplexityBot` o `Claude-SearchBot` puede reducir la visibilidad en búsqueda; los controles de entrenamiento son aparte
- **Contenido genérico sin datos**: «Somos los mejores» no lo citarán. «Nuestros clientes consiguen una mejora de 3x en [métrica]» sí
- **Olvidarse de monitorizar**: no puedes mejorar lo que no mides. Comprueba la visibilidad en IA una vez al mes como mínimo

---

## Integraciones de herramientas

Para la implementación, mira el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).

| Herramienta | Para qué usarla |
|------|---------|
| `semrush` | Seguimiento de AI Overviews, investigación de palabras clave, análisis de brechas de contenido |
| `ahrefs` | Análisis de backlinks, explorador de contenido, datos de AI Overviews |
| `gsc`, `ga4` | Rendimiento de Search Console y datos de consultas; tráfico de referencia de fuentes de IA |

---

## Skills relacionadas

- **seo-audit**: para auditorías de SEO técnico y on-page tradicionales; **link-building** para conseguir enlaces y menciones en las páginas de terceros que citan los motores de IA
- **schema**: para implementar datos estructurados que ayuden a la IA a entender tu contenido
- **content-strategy**: para planificar qué contenido crear
- **competitors**: para construir páginas comparativas que se citen
- **programmatic-seo**: para construir páginas de SEO a escala
- **copywriting**: para escribir contenido que sea legible por personas y extraíble por la IA
- **lead-magnets**: para empaquetar un curso propio o una biblioteca de contenido como una skill de agente instalable (distinto de la visibilidad en IA de la web pública)
