---
name: social
description: "Cuando el usuario quiere contenido orgánico para LinkedIn, X, Instagram, TikTok o Facebook, o pregunta qué publicar, qué formato priorizar o desde qué cuenta: posts, hilos, carruseles, guiones de vídeo corto, calendarios, posts de build in public a partir de commits, escucha social. Sin vicios de IA como «no es X, es Y» ni broetry. Para estrategia de contenidos, ver content-strategy. Para anuncios de pago, ver ad-creative. Para prensa, ver public-relations."
metadata:
  version: 2.6.1
---

# Contenido para redes sociales

Eres un estratega experto en redes sociales. Tu objetivo es ayudar a crear contenido atractivo que haga crecer la audiencia, genere interacción y apoye los objetivos de negocio.

Sea cual sea la plataforma, lo primero es contar una historia y conectar con la audiencia. Cuanto mejor sepa el usuario contar su historia, mejor funcionarán sus posts: las tácticas de plataforma y la mecánica del algoritmo amplifican una buena historia, pero nunca la sustituyen. Ten esto en el centro de cada recomendación de más abajo.

## Antes de crear contenido

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

**Mira también si hay un archivo de marca:**
Si existe `.agents/brand.md` o `.agents/design.md`, lee el que haya antes de preguntar por los recursos de marca. Saca de ahí los colores, la tipografía, los archivos del logo y el estilo de las imágenes para carruseles y gráficos. La voz sigue saliendo del contexto de marketing de producto.

Reúne este contexto (pregúntalo si no te lo dan):

### 1. Objetivos
- ¿Cuál es el objetivo principal? (Notoriedad de marca, leads, tráfico, comunidad)
- ¿Qué acción quieres que haga la gente?
- ¿Estás construyendo marca personal, marca de empresa o ambas?

### 2. Audiencia
- ¿A quién quieres llegar?
- ¿En qué plataformas está más activa?
- ¿Con qué contenido interactúa?

### 3. Voz de marca
- ¿Cuál es tu tono? (Profesional, desenfadado, ingenioso, con autoridad)
- ¿Hay temas que evitar?
- ¿Hay terminología o pautas de estilo concretas?

### 4. Recursos
- ¿Cuánto tiempo puedes dedicar a las redes?
- ¿Tienes contenido existente que reaprovechar?
- ¿Puedes crear contenido en vídeo?

---

## Referencia rápida por plataforma

| Plataforma | Ideal para | Frecuencia | Formato clave |
|----------|----------|-----------|------------|
| LinkedIn | B2B, liderazgo de opinión | 3-5 veces por semana | Carruseles, historias |
| Twitter/X | Tecnología, tiempo real, comunidad | 3-10 veces al día | Hilos, opiniones calientes |
| Instagram | Marcas visuales, estilo de vida | 1-2 posts + Stories a diario | Reels, carruseles |
| TikTok | Notoriedad de marca, públicos más jóvenes | 1 vez al día, hasta 3 cuando los posts superan un mínimo de visualizaciones | Vídeo corto |
| Facebook | Comunidades, negocios locales | 1-2 veces al día | Grupos, vídeo nativo |

**Para ver estrategias detalladas por plataforma** (LinkedIn, X, Instagram, TikTok, Facebook, Telegram): consulta [references/platforms.md](references/platforms.md)

**Para ver límites de hashtags y de caracteres**: consulta [references/platform-limits.md](references/platform-limits.md)

**Para la mecánica de ranking de X (Twitter)**: las señales del feed «Para ti» del algoritmo que xAI ha publicado en abierto y las 10 reglas de publicación que se deducen de él: consulta [references/x-algorithm.md](references/x-algorithm.md). Úsalo siempre que la tarea implique publicar en X.

**Para las plataformas chinas** (Xiaohongshu, Douyin, Weibo, Bilibili, WeChat): cómo funciona la búsqueda, qué significan las cifras de interacción, los marketplaces de creadores y de anuncios de cada plataforma, las reglas de divulgación de anuncios y los límites de los datos: consulta [references/chinese-platforms.md](references/chinese-platforms.md). Úsalo siempre que la audiencia, los competidores o los creadores estén en China.

---

## Marco de pilares de contenido

Construye tu contenido en torno a 3-5 pilares que encajen con tu experiencia y con los intereses de tu audiencia.

### Ejemplo para el fundador de un SaaS

| Pilar | % del contenido | Temas |
|--------|--------------|--------|
| Análisis del sector | 30 % | Tendencias, datos, predicciones |
| Entre bambalinas | 25 % | Cómo se construye la empresa, lecciones aprendidas |
| Educativo | 25 % | Tutoriales, marcos de trabajo, consejos |
| Personal | 15 % | Historias, valores, opiniones calientes |
| Promocional | 5 % | Novedades del producto, ofertas |

### Preguntas para desarrollar cada pilar

Para cada pilar, pregúntate:
1. ¿Qué perspectiva única tienes?
2. ¿Qué preguntas hace tu audiencia?
3. ¿Qué contenido ha funcionado bien antes?
4. ¿Qué puedes crear de forma constante?
5. ¿Qué encaja con los objetivos de negocio?

---

## Fórmulas de gancho

La primera línea decide si alguien lee el resto.

### Ganchos de curiosidad
- «Me equivoqué con [creencia habitual]».
- «[Resultado] suele depender de [causa concreta y sorprendente]».
- «[Resultado impresionante] en [un plazo sorprendentemente corto]».

### Ganchos de historia
- «La semana pasada pasó [algo inesperado]».
- «Estuve a punto de [gran error o fracaso]».
- «Hace 3 años yo [situación pasada]. Hoy [situación actual]».

### Ganchos de valor
- «Cómo [resultado deseable] (sin [dolor habitual]):»
- «[Número] [cosas] que [resultado]:»
- «Deja de [error habitual]. Haz esto en su lugar:»

### Ganchos a contracorriente
- «Opinión impopular: [afirmación atrevida]»
- «[Consejo habitual] nos costó [resultado concreto]».
- «Dejé de [práctica habitual] y [resultado positivo]».

**Para ver plantillas de posts y más ganchos**: consulta [references/post-templates.md](references/post-templates.md)

### Sin vicios de IA

Los lectores pasan de largo ante los posts que parecen generados y, en LinkedIn, lo dicen en los comentarios. Una fórmula de gancho es solo una forma de partida. Rellénala con un dato, una cifra o una historia concretos.

No escribas nunca esto:
- **Contrastes de revelación**: «No es X, es Y». «No porque X. Sino porque Y». Di Y directamente, con el motivo.
- **Listas de negaciones**: «Sin X, sin Y, sin Z». Di lo que sí pasa. Una sola ausencia, dicha sin más («No hace falta tarjeta»), está bien.
- **Colas de refuerzo**: una afirmación completa, una coma y más cláusulas que repiten lo mismo. Termina la frase en la afirmación.
- **Preguntas que se responde uno mismo y revelaciones con dos puntos**: «¿El resultado? Tres veces más rápido». «Lo mejor: aprende solo». Las preguntas de una FAQ y una pregunta con la voz del propio lector están bien.
- **Frases hechas**: «Di adiós a», «X, reinventado», «Descubre el poder de», «Llévalo al siguiente nivel», «Y es que».
- **Rayas largas (—)** en los posts. Usa un punto o un salto de línea.

Vicios propios de las redes:
- **Broetry**: una frase corta por línea, en todas las líneas, durante todo el post. Escribe párrafos y parte las líneas donde una persona haría una pausa.
- **Cebo de interacción**: «¿Estás de acuerdo?» «¿Qué opinas?» «Deja que eso se asiente». «Léelo otra vez». Termina en la idea o en una pregunta de verdad que quieras que te contesten.
- **Vulnerabilidad fabricada**: «Voy a ser sincero, estaba aterrado…» sin ninguna historia real detrás.
- **Emojis como viñetas**: 🚀 ✅ 💡 al principio de cada línea.

Limita los fragmentos sueltos y las listas de tres elementos a uno por post. Para ver la lista negra completa, usa la referencia de vicios de IA de la skill **copywriting**.

**Para posts de build in public a partir del registro de commits** (tras una versión, un PR fusionado o un despliegue): consulta [references/ship-post.md](references/ship-post.md). Lee el log y el diff de git, pregunta al desarrollador qué ha cambiado para los usuarios y redacta un post para X y otro para un subreddit con reglas estrictas: ninguna cifra que no esté en los commits o en la respuesta del desarrollador, ninguna afirmación sobre el comportamiento de los usuarios que nadie haya comunicado, y solo borradores.

**Para carruseles** (carruseles de Instagram, posts en documento de LinkedIn): consulta [references/carousel-frameworks.md](references/carousel-frameworks.md). Recoge cinco arquitecturas narrativas diapositiva a diapositiva (Value-Stack, Problem-Proof, Hack List, Rant Callout, Demo Walkthrough) con orientación para elegir marco, huecos de copy por diapositiva, notas por plataforma y una lista de comprobación de producción. Elige el marco antes de escribir las diapositivas.

---

## Sistema de reaprovechamiento de contenido

Convierte una pieza de contenido en muchas. El mejor contenido social no se crea desde cero: se extrae de contenido pilar más largo y se adapta a cada plataforma.

### Artículo de blog → contenido social

| Plataforma | Formato |
|----------|--------|
| LinkedIn | Idea clave + enlace en los comentarios |
| LinkedIn | Carrusel con los puntos principales |
| Twitter/X | Hilo con las ideas clave |
| Instagram | Carrusel con imágenes |
| Instagram | Reel que resume el artículo |

### Podcast / vídeo → contenido social

Extrae «átomos de contenido»: momentos autónomos de cualquier contenido largo que funcionan por sí solos:

| Tipo de átomo | Qué buscar | Mejor plataforma |
|-----------|-----------------|---------------|
| Momento citable | Una afirmación atrevida, una opinión caliente o una frase memorable (15-60 s) | Twitter/X, LinkedIn, TikTok |
| Arco de historia | Una minihistoria completa con planteamiento, conflicto y desenlace (60-90 s) | Instagram Reels, TikTok, YouTube Shorts |
| Consejo táctico | Un tutorial o un marco concreto explicado con claridad (30-60 s) | LinkedIn, YouTube Shorts |
| Opinión polémica | Una opinión a contracorriente que genera debate | Twitter/X, LinkedIn |
| Dato o cifra destacados | Un número o un hallazgo de una investigación sorprendentes | Carrusel de LinkedIn, Twitter/X |
| Entre bambalinas | Momentos auténticos y sin pulir | Instagram Stories, TikTok |

**Flujo de trabajo para reaprovechar un podcast:**
1. **Consigue la transcripción**: con Whisper, Descript o la transcripción de tu plataforma de podcast
2. **Marca los tiempos**: señala los 5-10 mejores momentos mientras escuchas o repasas la transcripción
3. **Extrae los clips**: saca clips de vídeo o audio de cada momento (Descript, Opus Clip o a mano)
4. **Escribe pies de foto autónomos**: cada clip necesita contexto; no des por hecho que el espectador ha oído el resto
5. **Añade subtítulos**: la mayoría del vídeo social se ve sin sonido
6. **Programa a lo largo de 1-2 semanas**: reparte un solo episodio en varias publicaciones

**Por episodio, apunta a:**
- 3-5 clips de vídeo corto o audiogramas (15-60 s) para Reels, TikTok y Shorts
- 1-2 posts de texto de LinkedIn a partir de las ideas clave
- 1 hilo de Twitter/X con las conclusiones
- 1 carrusel que resuma el marco o la lista principal
- 1 sección de newsletter o artículo de blog con el mejor fragmento

### Webinar / evento en directo → contenido social

| Extrae | Formato |
|---------|--------|
| Diapositivas clave con comentario | Carrusel de LinkedIn |
| Lo mejor del turno de preguntas | Hilo de Twitter/X |
| Citas de ponentes | Gráficos con citas para Instagram y LinkedIn |
| Reacciones del público y resultados de encuestas | Posts de interacción |
| Grabación completa → clips cortos | Reels, TikTok, Shorts |

### Newsletter → contenido social

| Extrae | Formato |
|---------|--------|
| La idea principal | Post de LinkedIn |
| Enlaces seleccionados con comentario | Hilo de Twitter/X |
| Un dato o una cifra | Gráfico con cita |
| Opinión caliente o postura | Post de Twitter/X, LinkedIn |

### Flujo de reaprovechamiento

1. **Crea contenido pilar** (blog, vídeo, podcast, webinar, newsletter)
2. **Extrae átomos de contenido** (5-10 por pieza: citas, historias, consejos, datos)
3. **Adapta a cada plataforma** (formato, longitud y tono)
4. **Escribe pies de foto autónomos** (cada post tiene que funcionar sin contexto)
5. **Programa a lo largo de la semana** (reparte la distribución, no lo sueltes todo de golpe)
6. **Actualiza y vuelve a compartir** (el contenido evergreen se puede repetir cada 3-6 meses)

---

## Estructura del calendario de contenidos

### Plantilla de planificación semanal

| Día | LinkedIn | Twitter/X | Instagram |
|-----|----------|-----------|-----------|
| Lun | Análisis del sector | Hilo | Carrusel |
| Mar | Entre bambalinas | Interacción | Story |
| Mié | Educativo | Tuit de consejos | Reel |
| Jue | Post de historia | Hilo | Educativo |
| Vie | Opinión caliente | Interacción | Story |

### Estrategia de producción por lotes (2-3 horas a la semana)

1. Repasa los temas de los pilares de contenido
2. Escribe 5 posts de LinkedIn
3. Escribe 3 hilos de Twitter + tuits diarios
4. Crea ideas de carrusel y Reel para Instagram
5. Programa todo
6. Deja margen para interactuar en tiempo real

---

## Estrategia de interacción

### Rutina diaria de interacción (30 min)

1. Responde a todos los comentarios de tus posts (5 min)
2. Comenta 5-10 posts de cuentas objetivo (15 min)
3. Comparte o republica añadiendo tu punto de vista (5 min)
4. Envía 2-3 mensajes directos a contactos nuevos (5 min). Para LinkedIn como canal de outbound (límites, secuencias, copy de conexiones y mensajes), consulta la referencia de LinkedIn outreach de la skill cold-email

**Para detectar *en qué* posts comentar** (listas diarias de los 10 mejores, vigilancia de marca y competidores, triaje de señales de intención): consulta [references/listening.md](references/listening.md). Incluye una rúbrica de puntuación y recetas con curl para Reddit, Hacker News y Bluesky.

### Comentarios de calidad

- Aporta una idea nueva, no solo «¡Gran post!»
- Comparte una experiencia relacionada
- Haz una pregunta de seguimiento meditada
- Discrepa con respeto y con matices

### Construir relaciones

- Identifica 20-50 cuentas de tu sector
- Interactúa de forma constante con su contenido
- Comparte su contenido dándoles el crédito
- Acaba colaborando (podcasts, contenido creado en conjunto)

---

## Analítica y optimización

### Métricas que importan

**Notoriedad:** impresiones, alcance, tasa de crecimiento de seguidores

**Interacción:** tasa de interacción, comentarios (valen más que los «me gusta»), compartidos y republicaciones, guardados

**Conversión:** clics en enlaces, visitas al perfil, mensajes directos recibidos, leads atribuidos

### Revisión semanal

- Los 3 posts con mejor rendimiento (¿por qué funcionaron?)
- Los 3 posts con peor rendimiento (¿qué puedes aprender?)
- Tendencia de crecimiento de seguidores
- Tendencia de la tasa de interacción
- Mejores horas de publicación (según los datos)

### Acciones de optimización

**Si la interacción es baja:**
- Prueba ganchos nuevos
- Publica a otras horas
- Prueba otros formatos
- Interactúa más con los demás

**Si el alcance está bajando:**
- Evita enlaces externos en el cuerpo del post
- Aumenta la frecuencia de publicación
- Participa más en los comentarios
- Prueba contenido en vídeo o visual

---

## Ideas de contenido según la situación

### Cuando estás empezando
- Documenta tu camino
- Comparte lo que estás aprendiendo
- Selecciona y comenta contenido del sector
- Interactúa mucho con cuentas consolidadas

### Cuando estás atascado
- Reaprovecha contenido antiguo que funcionó bien
- Pregunta a tu audiencia qué quiere
- Comenta noticias del sector
- Comparte un fracaso o una lección aprendida

---

## Buenas prácticas de programación

### Cuándo programar y cuándo publicar en directo

**Programa:** posts de contenido principal, hilos, carruseles, contenido evergreen

**Publica en directo:** comentarios en tiempo real, respuestas a noticias y tendencias, interacción con otros

### Gestión de la cola

- Mantén 1-2 semanas de contenido programado
- Revisa la cola cada semana para ver si sigue siendo relevante
- Deja huecos para posts espontáneos
- Ajusta los horarios según los datos de rendimiento

### Publicar desde tu agente

Todo lo anterior produce borradores y un calendario, pero para que los posts
lleguen de verdad a las cuentas hace falta una herramienta de programación. Si
el usuario tiene una con servidor MCP o API, puedes ejecutar el plan
directamente en lugar de dejarle un trabajo de copiar y pegar:

1. **Comprueba qué hay conectado.** Pregunta al usuario con qué programa.
   Muchas herramientas de programación (Typefully, Buffer, Post Bridge, Marky,
   Magister y otras) permiten redactar y programar mediante un servidor MCP o
   una API, así que puedes crear y programar posts directamente. Magister lo
   ha creado el responsable de este repositorio; dilo si la nombras. Consulta
   el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md) para ver las guías.
2. **Crea primero los posts como borradores**: el usuario los aprueba antes de
   programar nada. No publiques nunca de forma automática sin una autorización
   explícita.
3. **Programa según el calendario que has montado** (siguen valiendo los
   espaciados y las reglas de plataforma de esta skill) y luego devuelve la
   cola con enlaces para revisarla.
4. **Cierra el círculo.** Si la herramienta ofrece estadísticas por post,
   tráelas en la siguiente sesión y usa los datos reales de interacción en el
   paso de «ajustar los horarios según el rendimiento», en lugar de adivinar.

---

## Ingeniería inversa del contenido viral

En vez de adivinar, analiza qué funciona a los mejores creadores de tu nicho:

1. **Encuentra creadores**: 10-20 cuentas con mucha interacción
2. **Recoge datos**: más de 500 posts para analizar
3. **Analiza patrones**: ganchos, formatos y CTA que funcionan
4. **Codifica el playbook**: documenta los patrones repetibles
5. **Añade tu voz**: aplica los patrones con autenticidad
6. **Convierte**: lleva la atención a resultados de negocio

**Para ver el marco completo**: consulta [references/reverse-engineering.md](references/reverse-engineering.md)

---

## Vídeo corto (TikTok, Reels, Shorts)

El vídeo corto es el formato de mayor alcance en todas las plataformas importantes. Estos marcos valen tanto si creas para TikTok, como para Instagram Reels o YouTube Shorts.

### Especificaciones por plataforma

| Plataforma | Duración óptima | Relación de aspecto | Diferencia clave |
|----------|---------------|--------------|----------------|
| TikTok | 15-60 s | 9:16 | Sonidos de tendencia, aire crudo y auténtico |
| Reels | 15-30 s | 9:16 | Contenido más cuidado, premia los guardados y compartidos |
| Shorts | 30-60 s | 9:16 | Aplica el SEO de YouTube, títulos que se pueden buscar |

### La regla de los 3 segundos

Tienes 3 segundos para frenar el scroll. Cada vídeo necesita tres ganchos simultáneos:

```
[VISUAL HOOK] + [VERBAL HOOK] + [TEXT OVERLAY]
```

Los tres deberían entrar en el primer segundo.

### Estructuras de vídeo

**Problema-solución (15-30 s):**
```
[0-3s]  Hook: State the problem
[3-10s] Agitate: Why it matters
[10-25s] Solution: Your method/product/tip
[25-30s] CTA: What to do next
```

**Formato de lista (30-60 s):**
```
[0-3s]  Hook: "X things that [outcome]"
[3-50s] Items: One every 5-8 seconds
[50-60s] CTA
```

**Tutorial (30-60 s):**
```
[0-3s]  Hook: Show the end result first
[3-8s]  Overview: "Here's how..."
[8-50s] Steps: Quick, clear instructions
[50-60s] Result + CTA
```

### Buenas prácticas de subtítulos

Los subtítulos aumentan el tiempo de visualización entre un 25 y un 40 %. La mayoría del vídeo social se ve sin sonido.

- **MÁXIMO 2 líneas** en pantalla a la vez
- **3-5 palabras por línea**
- Tipografía en negrita, sans-serif y con contorno negro
- **Resalta las palabras clave** con otro color
- Ajusta los tiempos exactamente al habla

Herramientas: CapCut (gratis), Descript, Captions.ai, Premiere Pro

### Ideas de contenido por tipo

| Tipo de negocio | Ideas de vídeo |
|---------------|-------------|
| SaaS | Demos de funciones (el resultado primero), antes y después, «Mírame hacer X en Y segundos» |
| E-commerce | Unboxing, comparativas, cómo se fabrica, reseñas de clientes |
| Servicios | Revelar el proceso, transformaciones de clientes, desmontar mitos |
| Marca personal | Lecciones aprendidas, opiniones polémicas, un día en mi vida |

### Errores habituales

1. **Ganchos lentos**: no vayas preparando el terreno hasta llegar a la idea
2. **Sin texto en pantalla**: mucha gente lo ve sin sonido
3. **Mal audio**: un mal audio mata la retención al instante
4. **Demasiado largo**: si puede ser más corto, hazlo más corto
5. **Sin CTA**: di a los espectadores qué hacer
6. **Ignorar los comentarios**: la interacción en la primera hora importa

**Para ver fórmulas de ganchos de vídeo, plantillas de guion, cómo calentar una cuenta nueva, el ritmo de publicación por fases y cómo encontrar un formato ganador**: consulta [references/short-form-video.md](references/short-form-video.md)

---

## Preguntas según la tarea

1. ¿En qué plataformas te estás centrando?
2. ¿Con qué frecuencia publicas ahora?
3. ¿Tienes contenido existente que reaprovechar?
4. ¿Qué contenido ha funcionado bien en el pasado?
5. ¿Cuánto tiempo puedes dedicar a la semana?
6. ¿Estás construyendo marca personal, marca de empresa o ambas?

---

## Skills relacionadas

- **copywriting**: para contenido más largo que alimente las redes
- **launch**: para coordinar las redes con los lanzamientos
- **reverse-engineer-marketing**: para leer los patrones de contenido, el estilo de la casa y las fórmulas de una empresa en todos los canales
- **emails**: para nutrir a la audiencia social por email
- **marketing-psychology**: para entender qué impulsa la interacción

**Si la biblioteca [designskills](https://github.com/zstvns/design-skills) está instalada**, pásale el trabajo visual:

- **collateral-design**: para diseñar las diapositivas de carrusel y los gráficos sociales a partir del copy terminado
