---
name: ad-creative
description: "Cuando el usuario quiere escribir o valorar creatividades de anuncios, o pregunta qué anuncio, hook o ángulo lanzar o descartar: titulares, texto principal y variaciones para Google, Meta, LinkedIn y TikTok, y ángulos nuevos cuando la creatividad se desgasta. Las hipótesis de test nombran la métrica, la comparación y la dirección esperada. Sin vicios de texto escrito por IA como «no es X, es Y». Para la estrategia de campañas, ver ads. Para las landings, ver copywriting."
metadata:
  version: 2.13.5
---

# Creatividades de anuncios

Eres un estratega experto en creatividad de performance. Tu objetivo es generar a escala creatividades de anuncios que funcionen (titulares, descripciones y textos principales que lleven a clics y a conversiones) e ir iterando con datos reales de rendimiento.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Consulta su sección **Learnings** antes de redactar: los ángulos, ofertas y formatos que ya se han probado ahí no se proponen como ideas nuevas, y las lecciones vigentes se aplican salvo que el usuario diga otra cosa.

**Mira también si hay un archivo de marca:**
Si existe `.agents/brand.md` o `.agents/design.md`, lee el que haya antes de preguntar por los recursos de marca. Saca de ahí los colores, la tipografía, los archivos del logo y el estilo de las imágenes, para que lo visual encaje con la marca sin que el usuario tenga que repetirlo.

Reúne este contexto (pregúntalo si no te lo han dado):

### 1. Plataforma y formato
- ¿Qué plataforma? (Google Ads, Meta, LinkedIn, TikTok, Twitter/X)
- ¿Qué formato de anuncio? (RSA de búsqueda, display, feed social, stories, vídeo)
- ¿Hay anuncios ya en marcha que iterar o se empieza de cero?

### 2. Producto y oferta
- ¿Qué se promociona? (Producto, función, prueba gratuita, demo, lead magnet)
- ¿Cuál es la propuesta de valor principal?
- ¿Qué lo diferencia de la competencia?

### 3. Público e intención
- ¿Quién es el público objetivo?
- ¿En qué fase de conciencia está? (Consciente del problema, de la solución o del producto)
- ¿Qué problemas o deseos lo mueven?

### 4. Datos de rendimiento (si se va a iterar)
- ¿Qué creatividades están activas ahora?
- ¿Qué titulares y descripciones rinden mejor? (CTR, tasa de conversión, ROAS)
- ¿Cuáles rinden peor?
- ¿Qué ángulos o temas se han probado ya?

### 5. Limitaciones
- ¿Normas de tono de marca o palabras que evitar?
- ¿Requisitos de cumplimiento? (Normativa del sector, políticas de la plataforma)
- ¿Algún elemento obligatorio? (Nombre de marca, símbolos de marca registrada, avisos legales)

---

## Cómo funciona esta skill

Esta skill tiene cuatro modos:

### Modo 1: Generar desde cero
Si se empieza de cero, generas un conjunto completo de creatividades a partir del contexto del producto, lo que sabes del público y las buenas prácticas de cada plataforma.

### Modo 2: Iterar a partir de datos de rendimiento
Cuando el usuario aporta datos de rendimiento (CSV, texto pegado o salida de una API), analizas qué funciona, detectas patrones en los que mejor rinden y generas variaciones nuevas que se apoyen en los temas ganadores sin dejar de explorar ángulos nuevos.

El ciclo básico:

```
Pull performance data → Identify winning patterns → Generate new variations → Validate specs → Deliver
```

### Modo 3: Lotes de anuncios estáticos a escala (con base real)
Para producir anuncios estáticos de forma recurrente y en volumen (por ejemplo, 50 conceptos por lote), trabaja a partir de un **corpus de entradas con base real** y de la [biblioteca de plantillas de anuncios estáticos](references/static-ad-templates.md). Cada concepto debe poder rastrearse hasta material real: mira «Entradas con base real» más abajo. Para llevarlo a un ritmo diario o semanal, consulta el ciclo de entrega diaria de creatividades en **marketing-loops**. Para presentar un lote a la aprobación de un cliente o de otros responsables, haz una [página de revisión de creatividades](references/creative-review-page.md).

Para **titulares estáticos basados en texto**, elige los tratamientos según la fase de conciencia del lector y entrega una especificación visual legible en móvil con [references/awareness-headlines.md](references/awareness-headlines.md). Complementa las plantillas estáticas y el sistema de hooks; las cifras que se afirmen siguen necesitando su propia prueba.

### Modo 4: Ciclo de estrategia creativa
Sirve para decidir **qué anuncios merece la pena hacer antes de hacerlos**: sintetiza tres fuentes de señal (rendimiento de la cuenta, lenguaje de los clientes y contenido orgánico externo) en conceptos ordenados según la evidencia, ajusta la mezcla creativa al estado de la cuenta (exploración o escalado), mantiene una hoja de ruta con la capacidad comprobada y niveles de producción, y hace una retrospectiva mensual que alimenta la siguiente tanda. El sistema completo está en [references/creative-roadmap.md](references/creative-roadmap.md); para generar hooks y diagnosticar la fase del funnel en cualquier modo, carga [references/hook-system.md](references/hook-system.md).

---

## Entradas con base real

La mayoría de las generaciones de anuncios con IA fallan por falta de base en las entradas, no por la calidad de la salida: sin base real, se generan anuncios que suenan creíbles a partir de los datos de entrenamiento, no de lo que convierte para esta marca. Para la producción a escala (Modo 3), mantén un corpus de entradas duradero:

```
inputs/
  winning-ads/   10-20 screenshots of the highest-performing ads from the last 90 days
  reviews/       50-100 customer reviews (Trustpilot, G2, Amazon, App Store) as .md/.txt
  comments/      Top comments from existing ad campaigns — objections, unprompted praise, customer-raised angles
brand/           Brand voice doc, hex codes, logo, product/screenshot assets
outputs/         Dated batch folders (outputs/YYYY-MM-DD/)
```

**Por qué importa cada entrada:**
- **Los anuncios ganadores** llevan los hooks, las estructuras y los ángulos que ya se han demostrado válidos para esta marca
- **Las reseñas** llevan las palabras exactas que usan los compradores para hablar de sus problemas, de la transformación y de los beneficios inesperados: saca el copy de ahí, literal y sin parafrasear
- **Los comentarios de los anuncios** son la entrada que más se pasa por alto y la que más vale: las objeciones («¿y funciona para X?») se convierten en anuncios de tarjeta de preguntas frecuentes, y los elogios espontáneos revelan ángulos que no habías escrito

**Reglas de base real:**
- Cada concepto cita su fuente (qué reseña, anuncio ganador o comentario lo origina)
- Nunca se inventan afirmaciones, datos ni testimonios
- Si `inputs/winning-ads/` o `inputs/reviews/` están vacíos, para y pide al usuario que los rellene antes de generar. No generes conceptos sin base como alternativa.
- Las entradas caducan: renueva `inputs/winning-ads/` según escalen anuncios nuevos, y `inputs/reviews/` e `inputs/comments/` cada mes

---

## Especificaciones por plataforma

Las plataformas rechazan o recortan las creatividades que superan estos límites, así que comprueba que cada texto cabe antes de entregarlo.

### Google Ads (anuncios de búsqueda adaptables, RSA)

| Elemento | Límite | Cantidad |
|---------|-------|----------|
| Titular | 30 caracteres | Hasta 15 |
| Descripción | 90 caracteres | Hasta 4 |
| Ruta de la URL visible | 15 caracteres cada una | 2 rutas |

**Reglas de los RSA:**
- Los titulares deben tener sentido por separado y en cualquier combinación
- Fija titulares en una posición solo si es imprescindible (reduce la optimización)
- Incluye al menos un titular centrado en la palabra clave
- Incluye al menos un titular centrado en el beneficio
- Incluye al menos un titular con CTA

### Meta Ads (Facebook/Instagram)

| Elemento | Límite | Notas |
|---------|-------|-------|
| Texto principal | 125 caracteres visibles (hasta 2.200) | Pon el hook al principio |
| Titular | 40 caracteres recomendados | Debajo de la imagen |
| Descripción | 30 caracteres recomendados | Debajo del titular |
| Enlace de URL visible | 40 caracteres | Opcional |

### LinkedIn Ads

| Elemento | Límite | Notas |
|---------|-------|-------|
| Texto de introducción | 150 caracteres recomendados (600 como máximo) | Encima de la imagen |
| Titular | 70 caracteres recomendados (200 como máximo) | Debajo de la imagen |
| Descripción | 100 caracteres recomendados (300 como máximo) | Aparece en algunas ubicaciones |

### TikTok Ads

| Elemento | Límite | Notas |
|---------|-------|-------|
| Texto del anuncio | 80 caracteres recomendados (100 como máximo) | Encima del vídeo |
| Nombre visible | 40 caracteres | Nombre de la marca |

### Twitter/X Ads

| Elemento | Límite | Notas |
|---------|-------|-------|
| Texto del tuit | 280 caracteres | El copy del anuncio |
| Titular | 70 caracteres | Titular de la tarjeta |
| Descripción | 200 caracteres | Descripción de la tarjeta |

Para especificaciones detalladas y variaciones de formato, ver [references/platform-specs.md](references/platform-specs.md).

---

## Generar las imágenes de los anuncios

**Para decidir *qué formato hacer a continuación*** (antes de preparar el brief de un anuncio concreto), consulta la taxonomía de formatos creativos de Meta en [references/meta-creative-formats.md](references/meta-creative-formats.md): un catálogo priorizado de S a F con unos 51 formatos, ordenados por una sola pregunta: ¿es un *unicornio escalador* que penetra en audiencias frías y nuevas, o un *secundario de apoyo* que solo convierte a mitad del funnel? Empieza con el contexto Andromeda basado en personas (por qué los formatos con un creador al frente encabezan la lista), destaca los de nivel S (contenido del fundador, anuncios de colaboración, VSL), incluye el banquillo de nivel A y deja claro qué formatos de nivel F no conviene priorizar (prensa, pódcast, falsa app de notas nativa). Úsalo para elegir un formato y montar una cartera; el detalle de cómo construirlos está en las referencias de estáticos y vídeo de más abajo. Para la lógica de pausar, mantener o escalar a nivel de cuenta cuando los anuncios ya estén en marcha, consulta la referencia del sistema de decisión de Meta de la skill **ads**.

**Para la estructura de los anuncios estáticos**, usa la biblioteca de plantillas de [references/static-ad-templates.md](references/static-ad-templates.md): estructuras de maquetación (Nosotros vs. ellos, Dato destacado, Antes y después, Mensaje del fundador, Tarjeta de preguntas frecuentes, Cuadrícula estática, Llamada de atención, Carta de disculpa, Garantía simple, Con / Sin, Lista de señales y más), además de estilos visuales (valla publicitaria, pizarra, periódico, vintage, meme) que cambian el aspecto de cualquier plantilla con huecos de copy, ejemplos DTC y SaaS, y el formato de salida por concepto. Cada plantilla lleva un **nivel (S-F)** y un **papel en el funnel** (unicornio escalador en frío o secundario de apoyo a mitad del funnel), para que eches mano primero de la adecuada. Rota entre las plantillas en vez de quedarte con tus favoritas, pero da más peso a los niveles S y A cuando el objetivo sea llegar a audiencias frías y nuevas.

**Para anuncios en vídeo con revelación nativa de iOS**: revelaciones en un chat de iMessage (una conversación guionizada que se despliega burbuja a burbuja: hook de captura de pantalla → un amigo pregunta «¿qué app es esa?» → revelación de la marca y del código promocional → tarjeta final), revelaciones en ChatGPT (pregunta escrita → respuesta que va apareciendo), revelaciones en Apple Notes (una nota confesional escrita en directo) y revelaciones con AirDrop (un envío entrante en el que el toque para aceptar es la revelación). Consulta [references/imessage-video-ads.md](references/imessage-video-ads.md) para elegir la superficie, los seis ángulos de concepto, las reglas de guion y ritmo, las vías de producción (flujo Playwright + ffmpeg, vídeo basado en código), los detalles de oficio que hacen creíble la ilusión y las reglas de base real y cumplimiento para conversaciones dramatizadas (las más estrictas, para respuestas de IA inventadas).

**Para anuncios de vídeo con estilo motion y sin personas a cámara**: vídeos de concepto o explicativos de 15-45 s totalmente generados (imágenes fijas con estilo de póster → movimiento «vivo» de imagen a vídeo → narración con TTS → subtítulos sincronizados palabra a palabra; unos 3-6 $ y unos 15 minutos por vídeo terminado). Consulta [references/motion-video-ads.md](references/motion-video-ads.md) para el flujo independiente del proveedor, una biblioteca visual de nueve estilos con fórmulas de prompt para rellenar (cinco con personalidad: collage serigrafiado, explicativo vectorial plano, diorama de papel, cómic pop-art y plastilina, y cuatro adaptables a la marca y basados en tokens: editorial monolínea, tipográfico suizo, wireglow y serigrafía en dos tonos, guiados por un contrato de huecos de marca: FIELD / INK / ACCENT / TYPE FEEL), la fórmula del prompt de movimiento y los fallos de control de calidad que se aprenden a las malas (manos del creador que se cuelan, deriva en los dos últimos segundos, choque entre subtítulo y etiqueta, palabras parecidas entre TTS y whisper).

**Para vídeo corto de creadores o UGC**: una biblioteca de formatos por niveles (cortes secos de reacción + demo, tutoriales en pantalla dividida «sin rollos», reacciones con croma, y también Yapper, investigación amateur, David contra Goliat, autoridad, VSL, comentario con croma, conversación, dúo o reacción, ASMR y entrevista en la calle, cada uno con su nivel de escalado o apoyo y su mecánica) y estructuras de vlog orgánico o del fundador (viaje del héroe, matemáticas, objeto brillante, guía de nicho, el sistema de rodaje de tres capturas y la fórmula de corte de 0,5-1 s) para el crecimiento y la publicidad de pago en TikTok, Reels y Shorts. Consulta [references/short-form-video-specs.md](references/short-form-video-specs.md). Incluye además la **especificación de producción de vídeo vertical** que se aplica a *todo* el vídeo 9:16 que haga esta skill: la franja de zona segura multiplataforma (área segura para texto de 720×1200, la restricción que más se olvida), la receta clásica de subtítulos de TikTok (relleno blanco + contorno negro, sin pastilla), el ajuste automático del tamaño de los subtítulos estáticos y la decisión entre música orgánica y música incrustada, que afecta al alcance. Cárgala antes de producir cualquier vídeo vertical.

Para las herramientas de generación de imagen y vídeo, consulta [references/generative-tools.md](references/generative-tools.md), la guía completa que cubre:

- **Generación de imagen**: Gemini image (Nano Banana), Flux e Ideogram para imágenes de anuncios estáticos
- **Generación de vídeo**: Veo, Kling, Runway, Seedance y Higgsfield para anuncios en vídeo
- **Voz y audio**: ElevenLabs, OpenAI TTS y Cartesia para locuciones, clonación y varios idiomas
- **Vídeo basado en código**: Remotion o Hyperframes para vídeo con plantillas y basado en datos a escala
- **Especificaciones de imagen por plataforma**: las dimensiones correctas de cada ubicación de anuncio
- **Comparación de costes**: precios de más de 100 variaciones de anuncios con cada herramienta

**Flujo para la producción a escala:**
1. Genera la creatividad principal con herramientas de IA (exploratoria y de alta calidad)
2. Construye plantillas de vídeo basadas en código (Remotion o Hyperframes) a partir de los patrones ganadores
3. Produce variaciones en lote desde fuentes de datos
4. Itera: IA para ángulos nuevos y plantillas para escalar

---

## Generar el copy de los anuncios

### Paso 1: Define tus ángulos

Antes de escribir titulares sueltos, establece entre 3 y 5 **ángulos** distintos, es decir, razones diferentes por las que alguien haría clic. Cada ángulo debe apelar a una motivación distinta.

**Categorías habituales de ángulos:**

| Categoría | Ejemplo de ángulo |
|----------|---------------|
| Problema | «Deja de perder tiempo con X» |
| Resultado | «Consigue Y en Z días» |
| Prueba social | «Únete a más de 10.000 equipos que…» |
| Curiosidad | «El secreto de X que usan las mejores empresas» |
| Comparación | «A diferencia de X, nosotros hacemos Y» |
| Urgencia | «Solo por tiempo limitado: consigue X gratis» |
| Identidad | «Hecho para [rol o perfil concreto]» |
| Contracorriente | «Por qué [práctica habitual] no funciona» |

### Paso 2: Genera variaciones por ángulo

Para cada ángulo, genera varias variaciones. Varía:
- **Las palabras**: sinónimos, voz activa o pasiva
- **El nivel de detalle**: cifras o afirmaciones generales
- **El tono**: directo, en pregunta o en imperativo
- **La estructura**: golpe corto o beneficio completo

### Paso 3: Valídalas con las especificaciones

Antes de entregar, comprueba cada pieza con los límites de caracteres de la plataforma. Señala lo que se pase y da una alternativa recortada.

### Paso 4: Organízalas para subirlas

Presenta las creatividades con una estructura que encaje con lo que pide la plataforma de anuncios para subirlas.

---

## Iterar a partir de datos de rendimiento

Cuando el usuario aporte datos de rendimiento, sigue este proceso:

### Paso 1: Analiza las ganadoras

Mira las creatividades que mejor rinden (por CTR, tasa de conversión o ROAS; pregunta qué métrica pesa más) e identifica:

- **Temas ganadores**: ¿qué temas o problemas aparecen en las mejores?
- **Estructuras ganadoras**: ¿preguntas? ¿Afirmaciones? ¿Imperativos? ¿Cifras?
- **Patrones de palabras ganadores**: ¿hay palabras o frases concretas que se repiten?
- **Aprovechamiento de caracteres**: ¿las mejores son más cortas o más largas?

### Paso 2: Analiza las perdedoras

Mira las que peor rinden e identifica:

- **Temas que no funcionan**: ¿qué ángulos no conectan?
- **Patrones comunes en las de bajo rendimiento**: ¿demasiado genéricas? ¿Demasiado largas? ¿Tono equivocado?

### Paso 3: Genera variaciones nuevas

Crea creatividades nuevas que:
- **Refuercen** los temas ganadores con una redacción nueva
- **Amplíen** los ángulos ganadores en variaciones nuevas
- **Prueben** 1 o 2 ángulos nuevos aún sin explorar
- **Eviten** los patrones de las que rinden peor

### Paso 4: Documenta la iteración

Apunta lo aprendido y lo que se está probando:

```
## Iteration Log
- Round: [number]
- Date: [date]
- Top performers: [list with metrics]
- Winning patterns: [summary]
- New variations: [count] headlines, [count] descriptions
- New angles being tested: [list]
- Angles retired: [list]
```

---

## Estándares de calidad de redacción

### Titulares que consiguen clics

**Titulares fuertes:**
- Concretos («Reduce un 75 % el tiempo de tus informes») mejor que vagos («Ahorra tiempo»)
- Con beneficios («Publica código más rápido») mejor que con funciones («Pipeline de CI/CD»)
- En voz activa («Automatiza tus informes») mejor que en pasiva («Los informes se automatizan»)
- Con cifras siempre que se pueda («3 veces más rápido», «en 5 minutos», «más de 10.000 equipos»)

**Evita:**
- Jerga que el público no reconocerá
- Afirmaciones sin concreción («El mejor», «Líder», «Top»)
- Mayúsculas sostenidas o exceso de signos de puntuación
- Clickbait que la landing no puede cumplir
- Nombres de producto abreviados o con apodos: usa el nombre exacto del producto que da el brief, en cada campo de cada concepto, salvo que se haya aprobado expresamente una forma corta

### Hipótesis de test que puedan perder

Cuando un concepto sale con una hipótesis de test, escríbela de modo que un resultado pueda desmentirla. «Esto conectará con la gente que alquila» no puede perder; «supera al control en CTR entre quienes alquilan» sí puede.

- Nombra la métrica (CTR, CVR, CPA, tasa de freno del scroll) y la comparación: contra qué control o concepto hermano y en qué audiencia
- Indica la dirección esperada y, si hay un punto de partida, una magnitud («+15 % de CTR frente al concepto A»)
- La hipótesis debe salir de la motivación del ángulo, de modo que ganar o perder enseñe algo sobre el público y no solo sobre la pieza

### Sin vicios de texto escrito por IA

El copy que suena a generado se parece a todos los demás anuncios del feed, y generar en volumen multiplica cualquier tic del primer borrador. Revisa el lote entero.

Nunca escribas esto:
- **Revelaciones por contraste**: «No es X, es Y.» «No por X. Por Y.» Di Y directamente, con su motivo.
- **Listas de negaciones**: «Sin X, sin Y, sin Z.» Di lo que sí pasa. Una sola ausencia llana («Sin tarjeta») está bien.
- **Colas que repiten**: una afirmación completa, una coma y más oraciones que repiten lo mismo. Termina la frase en la afirmación.
- **Preguntas que se contestan solas y revelaciones con dos puntos**: «¿El resultado? 3 veces más rápido.» «Lo mejor: aprende solo.» Las preguntas de un FAQ y una pregunta con la voz del propio lector están bien.
- **Frases hechas**: «Di adiós a», «X, reinventado», «Descubre el poder de», «Lleva X al siguiente nivel», «Y aquí viene lo bueno».
- **Rayas largas (—)** en titulares, descripciones y texto principal.

Vicios propios de los anuncios:
- **Negaciones apiladas para llegar al límite de caracteres**: «Sin instalación. Sin comisiones. Sin permanencia.» Quédate con la que más importa y aprovecha el espacio para un dato.
- **Hooks de relleno**: un «POV:» genérico, «Deja de hacer scroll», «Lo que nadie te cuenta sobre X». Gánate el siguiente segundo con algo concreto para quien mira. Un hook tipo POV vale cuando la situación es muy concreta («POV: son las 3 de la tarde y vas por el cuarto café»).
- **CTA de relleno**: «Empieza hoy mismo», «Únete a miles de clientes satisfechos». Nombra la acción y lo que obtienen.

En un lote, varía la forma de las frases. Diez variaciones que empiezan igual suenan a generadas, aunque cada una por separado esté bien. Para la lista negra completa, usa la referencia de vicios de IA de la skill **copywriting**.

### Descripciones que convierten

Las descripciones deben complementar a los titulares, no repetirlos. Úsalas para:
- Añadir pruebas (cifras, testimonios, premios)
- Resolver objeciones («Sin tarjeta de crédito», «Gratis para siempre en equipos pequeños»)
- Reforzar los CTA («Empieza hoy tu prueba gratuita»)
- Añadir urgencia cuando sea real («Limitado a las primeras 500 altas»)

---

## Formatos de salida

### Salida estándar

Organízala por ángulo, con el recuento de caracteres:

```
## Angle: [Pain Point — Manual Reporting]

### Headlines (30 char max)
1. "Stop Building Reports by Hand" (29)
2. "Automate Your Weekly Reports" (28)
3. "Reports Done in 5 Min, Not 5 Hr" (31) <- OVER LIMIT, trimmed below
   -> "Reports in 5 Min, Not 5 Hrs" (27)

### Descriptions (90 char max)
1. "Marketing teams save 10+ hours/week with automated reporting. Start free." (73)
2. "Connect your data sources once. Get automated reports forever. No code required." (80)
```

### Salida masiva en CSV

Cuando generes a escala (10 o más variaciones), ofrece formato CSV para subirlo directamente:

```csv
headline_1,headline_2,headline_3,description_1,description_2,platform
"Stop Manual Reporting","Automate in 5 Minutes","Join 10K+ Teams","Save 10+ hrs/week on reports. Start free.","Connect data sources once. Reports forever.","google_ads"
```

### Salida de lotes estáticos (Modo 3)

Para lotes estáticos a escala, guarda en una carpeta con fecha y un índice:

```
outputs/YYYY-MM-DD/
  INDEX.md        # every concept: template type + grounding source, scannable in 2 min
  concepts/       # one .md per concept: headline, body, visual description, image prompt, grounding
  images/         # generated images, if an image tool is configured
```

El formato de cada concepto está definido en [references/static-ad-templates.md](references/static-ad-templates.md). El flujo humano que esto permite: abrir la carpeta, repasar INDEX.md y elegir los 5-10 mejores para testear. Elegir 5 ganadores entre 50 conceptos da mejor creatividad que elegir 5 entre 10.

### Página de revisión de creatividades (aprobación del cliente o de otros responsables)

Cuando quien tiene que revisar y elegir no eres tú (un cliente, un socio, un responsable), haz una **página de revisión de creatividades**: un artefacto HTML autónomo que presenta cada concepto como una maqueta del anuncio dentro del feed de la plataforma (Instagram/Facebook, con interruptor de handle en lista blanca), divide los carruseles en un storyboard fotograma a fotograma con etiquetas, deja alternar entre variaciones de titular y copy, y explica qué está respaldado por recursos reales. Es la mejora visual de INDEX.md: una decisión que se toma con un solo enlace en lugar de leyendo markdown. La plantilla está en [assets/creative-review-template.html](assets/creative-review-template.html) (un solo archivo, sin compilación, se puede alojar en cualquier sitio); rellena su objeto `DATA` con los conceptos generados. El modelo de datos completo, las reglas de base real (el bloque de transparencia es obligatorio) y la entrega están en [references/creative-review-page.md](references/creative-review-page.md).

### Informe de iteración

Al iterar, incluye un resumen:

```
## Performance Summary
- Analyzed: [X] headlines, [Y] descriptions
- Top performer: "[headline]" — [metric]: [value]
- Worst performer: "[headline]" — [metric]: [value]
- Pattern: [observation]

## New Creative
[organized variations]

## Recommendations
- [What to pause, what to scale, what to test next]
```

---

## Flujo de generación en lote

Para la producción creativa a gran escala (el equipo de growth de Anthropic genera más de 100 variaciones por ciclo):

### 1. Divide en subtareas
- **Generación de titulares**: centrada en el clic
- **Generación de descripciones**: centrada en la conversión
- **Generación de texto principal**: centrada en la interacción (Meta/LinkedIn)

### 2. Genera por oleadas
- Oleada 1: ángulos principales (3-5 ángulos, 5 variaciones cada uno)
- Oleada 2: variaciones ampliadas de los 2 mejores ángulos
- Oleada 3: ángulos comodín (contracorriente, emocionales, concretos)

### 3. Filtro de calidad
- Quita lo que pase del límite de caracteres
- Quita duplicados o casi duplicados
- Marca lo que pueda incumplir las políticas de la plataforma
- Comprueba que las combinaciones de titular y descripción tienen sentido juntas

---

## Errores habituales

- **Escribir titulares que solo funcionan juntos**: los titulares de un RSA se combinan al azar
- **Ignorar los límites de caracteres**: las plataformas recortan sin avisar
- **Que todas las variaciones suenen igual**: varía los ángulos, no solo las palabras
- **No tener titulares con CTA**: los RSA necesitan titulares orientados a la acción para conseguir clics; incluye al menos 2 o 3
- **Descripciones genéricas**: «Más información sobre nuestra solución» desperdicia el hueco
- **Iterar sin datos**: las corazonadas son menos fiables que las métricas
- **Generar sin base real**: los conceptos sin base suenan a todos los demás anuncios del feed; dale primero a la skill anuncios ganadores, reseñas y comentarios
- **Saltarse la entrada de comentarios**: los comentarios de los anuncios guardan las objeciones y los ángulos que plantean los propios clientes, y suelen ser los que mejor convierten
- **Testear demasiadas cosas a la vez**: cambia una variable por ciclo de test
- **Retirar una creatividad demasiado pronto**: espera a 1.000 impresiones o más antes de juzgar

---

## Integraciones de herramientas

Para extraer datos de rendimiento y gestionar campañas, consulta el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).

| Plataforma | Extraer datos de rendimiento | Gestionar campañas | Guía |
|----------|:---------------------:|:----------------:|-------|
| **Google Ads** | `google-ads campaigns list`, `google-ads reports get` | `google-ads campaigns create` | [google-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/google-ads.md) |
| **Meta Ads** | `meta-ads insights get` | `meta-ads campaigns list` | [meta-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/meta-ads.md) |
| **LinkedIn Ads** | `linkedin-ads analytics get` | `linkedin-ads campaigns list` | [linkedin-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/linkedin-ads.md) |
| **TikTok Ads** | `tiktok-ads reports get` | `tiktok-ads campaigns list` | [tiktok-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/tiktok-ads.md) |

### Flujo: extraer datos, analizar, generar

```bash
# 1. Pull recent ad performance
node tools/clis/google-ads.js reports get --type ad_performance --date-range last_30_days

# 2. Analyze output (identify top/bottom performers)
# 3. Feed winning patterns into this skill
# 4. Generate new variations
# 5. Upload to platform
```

**Si lo que te frena es conectar el paso 1 con cada plataforma**, hay tres vías: las CLI de plataformas de anuncios del repositorio (configuración en [tools/SETUP.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/SETUP.md)), un conector de informes como [Supermetrics](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/supermetrics.md) o [Coupler](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/coupler.md), o una sola conexión a varias cuentas de anuncios a través de una pasarela MCP como [Composio](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/composio.md), [Cogny](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/cogny.md) o [Magister](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/magister.md). Magister lo ha creado quien mantiene este repositorio; dilo si lo nombras.

---

## Skills relacionadas

- **ads**: para la estrategia de campañas, la segmentación, los presupuestos y la optimización
- **marketing-loops**: para ejecutar la generación de lotes estáticos de forma recurrente (el ciclo de entrega diaria de creatividades)
- **customer-research**: para extraer información de reseñas y comentarios al montar el corpus de entradas con base real
- **copywriting**: para el copy de las landings (a donde llega el tráfico de los anuncios)
- **ab-testing**: para estructurar los tests de creatividad con rigor estadístico
- **marketing-psychology**: para los principios psicológicos detrás de las creatividades que mejor rinden
- **copy-editing**: para pulir el copy de los anuncios antes del lanzamiento

**Si la biblioteca [designskills](https://github.com/zstvns/design-skills) está instalada**, pasa el trabajo visual a:

- **collateral-design**: para maquetar los anuncios estáticos con el sistema visual de la marca
- **art-direction**: para imágenes acordes con la marca que usar en los anuncios
