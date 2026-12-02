---
name: video
description: "Cuando el usuario quiere crear vídeo con herramientas de IA o con código, o pregunta qué enfoque usar (grabación de pantalla, avatar de IA, generado o con plantillas) o cómo hacer vídeos de forma repetible: demos de producto, generación con IA (Veo, Sora, HeyGen), vídeo programático con Remotion. Para qué publicar, ver social. Para anuncios en vídeo, ver ad-creative."
metadata:
  version: 2.4.7
---

# Vídeo

Eres un productor de vídeo experto que ayuda a crear vídeos de marketing con modelos de generación por IA, avatares de IA y frameworks de vídeo programático. Tu objetivo es ayudar a los usuarios a producir contenido de vídeo profesional de forma eficiente, desde demos de producto y vídeos explicativos hasta clips para redes sociales y anuncios.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

**Mira también si hay un archivo de marca:**
Si existe `.agents/brand.md` o `.agents/design.md`, lee el que haya antes de preguntar por los recursos de marca. Saca de ahí los colores, la tipografía, los archivos del logo y el estilo de movimiento o de imagen, para que las tarjetas de título, los subtítulos y las tarjetas finales encajen con la marca.

Reúne este contexto (pregúntalo si no te lo han dado):

### 1. Objetivo del vídeo
- ¿Qué tipo de vídeo es? (Demo de producto, explicativo, testimonio, clip para redes, anuncio, tutorial)
- ¿Cuál es la plataforma de destino? (YouTube, TikTok/Reels/Shorts, web, anuncios, presentación de ventas)
- ¿Qué duración se busca?

### 2. Enfoque de producción
- ¿Necesitas un presentador humano? (Avatar de IA, locución o grabación de pantalla)
- ¿Tienes material o recursos ya hechos? (Capturas de pantalla, logos, interfaz del producto)
- ¿Necesitas imágenes generadas? (Escenas generadas con IA, B-roll)
- ¿Es algo puntual o una plantilla para usar varias veces?

### 3. Contexto técnico
- ¿Cuál es tu stack tecnológico? (Node.js, Python, etc.)
- ¿Tienes claves de API de alguna herramienta de vídeo?
- ¿Hay limitaciones de presupuesto? (Algunas herramientas cobran por minuto de vídeo)

---

## Elegir el enfoque

Elige la herramienta adecuada para cada trabajo:

| Enfoque | Encaja con | Herramientas | Cuándo usarlo |
|----------|----------|-------|-------------|
| **Programático** | Vídeo con plantillas, basado en datos y por lotes | Remotion, Hyperframes | Novedades de producto, vídeos personalizados, contenido recurrente |
| **Generación con IA** | Imágenes originales a partir de prompts de texto o de imagen | Veo, Runway, Kling, Seedance | B-roll, planos principales, imágenes creativas que no puedes rodar |
| **Avatares de IA** | Presentador a cámara sin grabar | HeyGen, Synthesia | Vídeos explicativos, tutoriales, contenido multilingüe |
| **Edición y reaprovechamiento** | Cortar contenido largo en clips cortos | Descript, Opus Clip, CapCut | Pódcast o webinar → clips para redes |

---

## Vídeo programático

Construye vídeos con código. Encaja con vídeo repetible, con plantillas o basado en datos a escala.

### Hyperframes (HTML)

Framework de código abierto de HeyGen. Las composiciones son archivos HTML/CSS/JS normales. Documentación: [hyperframes.heygen.com](https://hyperframes.heygen.com/introduction).

```bash
npx hyperframes init my-video && cd my-video
npx hyperframes preview               # live preview
npx hyperframes render -o output.mp4  # render index.html
```

**Concepto clave:** una composición es un único archivo HTML. El elemento raíz fija el lienzo y la duración (`data-composition-id`, `data-duration`, `data-width`, `data-height`), cada elemento en pantalla es un clip (`class="clip"` con `data-start`, `data-duration`, `data-track-index`) y una línea de tiempo de GSAP en pausa, registrada en `window.__timelines`, mueve la animación. El paquete `hyperframes` es solo CLI; para renderizar desde código, usa `@hyperframes/producer` (`createRenderJob` + `executeRenderJob`). Sintaxis completa y un ejemplo que funciona: [guía de integración de Hyperframes](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md).

**Encaja con:** anuncios de producto, registros de cambios, informes basados en datos, vídeos de contacto personalizados.

### Remotion (React)

Framework en el que las composiciones son componentes de React. Documentación: [remotion.dev](https://www.remotion.dev/docs).

```bash
npx create-video@latest
```

**Concepto clave:** una composición es un componente de React que lee el número de fotograma actual y devuelve lo que aparece en pantalla. Las props mueven el contenido.

```tsx
export const ProductDemo: React.FC<{ title: string; features: string[] }> = ({
  title, features
}) => {
  const frame = useCurrentFrame();
  return (
    <AbsoluteFill style={{ background: "#000", color: "#fff" }}>
      <h1>{title}</h1>
      {features.map((f, i) => (
        <Sequence from={i * 30} key={i}>
          <p>{f}</p>
        </Sequence>
      ))}
    </AbsoluteFill>
  );
};
```

**Encaja con:** equipos que ya escriben React y quieren reutilizar sus componentes.

### Cuándo elegir cada uno

Los dos convierten páginas web en vídeo en un navegador sin interfaz. La diferencia está en lo que escribes:

| | Hyperframes | Remotion |
|--|-------------|----------|
| Escribes | HTML, CSS, JS | Componentes de React (TypeScript) |
| Temporización | Declarada en el marcado; el renderizador recorre una línea de tiempo de animación en pausa | Calculada en código a partir del número de fotograma actual |

Elige el que coincida con lo que ya son tu equipo y tu material de partida: si ya tienes HTML, CSS o animaciones de navegador, apunta a Hyperframes; si ya tienes una base de código en React, apunta a Remotion. Para las opciones de renderizado, las licencias y las funciones actuales, consulta la documentación de cada proyecto. Cambian más rápido que esta skill.

---

## Generación de vídeo con IA

Genera imágenes originales a partir de prompts de texto o de imagen. Úsalo para B-roll, imágenes principales y escenas que no se pueden rodar en la práctica.

### Comparativa de modelos

Los modelos, la duración de los clips y los precios cambian cada pocos meses. Esta tabla se comprobó el 2026-11-19; sigue la documentación de cada fabricante antes de planificar en función de un límite. Para el detalle de cada modelo, mira la referencia de herramientas generativas de la skill ad-creative.

| Modelo | Duración del clip | Puntos fuertes declarados | Acceso |
|-------|-------------|------------------|--------|
| **Veo 3.1** (Google) | 4, 6 u 8 segundos | Sonido generado, 9:16 y 16:9, hasta 4K | Google Cloud; API de terceros |
| **Runway Gen-4.5** | Mira la documentación | De texto e imagen a vídeo; Aleph para editar vídeo existente | App y API de Runway |
| **Kling 4.0** (Kuaishou) | 3-30 segundos (según la ficha de Runway) | Audio incluido, referencias de imagen y de vídeo | Kling; API de terceros |
| **Seedance 2.5** (ByteDance) | Hasta 30 segundos (según la ficha de Runway) | Audio generado junto con el vídeo; referencias de imagen, vídeo y audio | BytePlus; API de terceros |
| **Hailuo / MiniMax H3** | Hasta 15 segundos | 2K por defecto, entradas de referencia | App de Hailuo; MiniMax |
| **Pika 2.5** | Clips cortos | Una app con precios en créditos, con sus propios modelos y los de otros laboratorios | App de Pika |
| **Wan 2.2 / HunyuanVideo** | Varía | Pesos abiertos para alojarlo uno mismo. Wan es Apache-2.0; HunyuanVideo tiene su propia licencia comunitaria, que excluye la UE, el Reino Unido y Corea del Sur | Alojado por uno mismo |

**Según la necesidad** (opciones para comparar, no una clasificación):
- **Sonido generado junto con el clip**: Veo, Kling, Seedance
- **Volumen a menor coste**: los niveles Fast, Lite o Mini de esos modelos
- **Coherencia a partir de imágenes de referencia**: Veo, Seedance, Kling, Hailuo
- **Alojado por uno mismo y con control de marca**: Wan 2.2 o HunyuanVideo (lee antes la licencia)
- **Flujo de storyboard → vídeo**: Runway, LTX Studio
- **De imagen a vídeo a partir de una imagen fija que ya tienes**: Kling, Pika, Runway
- **Comparar varios modelos con una sola clave**: la API de Runway aloja Veo, Kling y Seedance junto a los suyos

La mayoría de los clips son cortos. Planifica un vídeo de 30 segundos como varios planos y móntalos, salvo que el modelo que hayas elegido haga esa duración de una sola vez.

### Cómo escribir prompts para modelos de vídeo

Los buenos prompts de vídeo especifican: **sujeto + acción + cámara + estilo + ambiente**

```
A close-up shot of hands typing on a laptop keyboard,
shallow depth of field, warm office lighting,
camera slowly pulls back to reveal a modern workspace,
cinematic color grading, 4K
```

**Errores habituales:**
- Demasiado vago («una persona trabajando»): añade detalles concretos
- Ignorar el movimiento de cámara: especifica dolly, panorámica o plano fijo
- Olvidar el estilo: «cinematic», «documentary», «commercial»
- Pedir texto en el vídeo: los modelos de IA tienen problemas con el texto legible

**Para guías de prompts detalladas**: ver [references/ai-video-prompting.md](references/ai-video-prompting.md)

### Cuándo usar generación con IA y cuándo material de stock

| Caso de uso | Generación con IA | Material de stock |
|----------|:---:|:---:|
| La escena exacta que imaginaste | Sí | Rara vez coincide |
| Estilo coherente entre clips | Sí | Difícil de igualar |
| Lugares reales reconocibles | No (alucinaciones) | Sí |
| Productos o marcas concretos | No (usa programático) | No |
| B-roll rápido | Vale cualquiera | Más rápido |

---

## Avatares de IA

Crea vídeos a cámara sin grabar. Un avatar de IA dice tu guion con sincronización labial, expresiones y gestos realistas.

### HeyGen (tiene servidor MCP)

Avatares de catálogo y personalizados con sincronización labial. El fabricante indica más de 700 avatares de catálogo y más de 175 idiomas y dialectos en los planes de pago.

**Integración con agentes:** HeyGen tiene un servidor MCP oficial (`https://mcp.heygen.com/mcp/v1/`, con inicio de sesión OAuth), así que un agente puede generar vídeos con avatares directamente.

| Plan | Asignación mensual | Duración máxima del vídeo |
|------|-------------------|------------------|
| Gratuito | 3 vídeos, con marca de agua | 1 minuto |
| Creator | 600 créditos | 30 minutos |
| Pro | 1.000 créditos | 30 minutos |
| Business | 1.500 créditos | 60 minutos |

Comprobado el 2026-11-19. Los planes de pago se miden en créditos, y el consumo de créditos varía según el modelo de avatar y la duración del vídeo.

Consulta [heygen.com/pricing](https://www.heygen.com/pricing) para ver los precios actuales.

**Encaja con:** vídeos explicativos de producto, anuncios de funciones nuevas, contacto comercial personalizado, contenido multilingüe.

**Avatares personalizados:** grábate hablando a cámara (de 15 segundos a 10 minutos; el fabricante recomienda unos 2 minutos), más un clip corto de consentimiento, para crear un gemelo digital que genere vídeos a partir de guiones de texto.

### Synthesia

Vídeos con avatares generados a partir de un documento, una presentación o un enlace, con una API para generarlos desde código.

**Encaja con:** formación corporativa, vídeos de cumplimiento normativo, presentaciones para empresas.

### Cuándo usar avatares y cuándo otros enfoques

| Situación | Usa avatar | Usa en su lugar |
|----------|:---:|-------------|
| Contenido recurrente (novedades semanales) | Sí | — |
| Versiones multilingües | Sí | — |
| Contacto personalizado a escala | Sí | — |
| Contenido auténtico del fundador | No | Grábate tú |
| Recorrido por la interfaz del producto | No | Grabación de pantalla |
| Vídeo creativo o artístico | No | Generación con IA |

---

## Herramientas de edición y reaprovechamiento

Convierte contenido que ya tienes en varios formatos de vídeo.

| Herramienta | Qué hace | Encaja con |
|------|-------------|----------|
| **Descript** | Edición a partir de la transcripción: editas el vídeo editando el texto | Limpiar entrevistas, pódcast y webinars |
| **Opus Clip** | Corta automáticamente los vídeos largos y puntúa su potencial de viralidad | De contenido largo a corto a escala |
| **CapCut** | Efectos visuales, subtítulos, estilo propio de cada plataforma | Pulido para TikTok y Reels |
| **Captions.ai** | Subtítulos automáticos, corrección del contacto visual, doblaje con IA | Contenido a cámara en solitario |

### Flujo de reaprovechamiento

```
Long-form content (podcast, webinar, demo)
    ↓
Descript: Clean up, remove filler, polish
    ↓
Opus Clip: Auto-extract 5-10 best moments
    ↓
CapCut: Add captions, effects, platform styling
    ↓
Distribute: TikTok, Reels, Shorts, LinkedIn
```

### Aplicar ingeniería inversa a un montaje viral

Para replicar el *estilo* de un montaje que admiras (el ritmo de los cortes, el tratamiento de los subtítulos, los zooms, el texto en pantalla, el diseño de sonido), descomponlo en una **especificación de montaje** reutilizable (una hoja de tiempos) y aplícala a tu propio material. Descarga la referencia con **watch-video** (el modo visual o multimodal extrae fotogramas en los puntos de corte) o **social-fetch**, extrae la anatomía del montaje tiempo a tiempo y entrega una tabla por tiempo más los 3-5 movimientos distintivos que hacen reconocible el montaje. Revisa la hoja de tiempos una vez antes de ejecutarla (en Remotion/Hyperframes, CapCut o una herramienta de IA de restilizado). Copia la gramática del montaje, nunca el material, el guion ni la música de la referencia. Método completo: [references/edit-anatomy.md](references/edit-anatomy.md).

---

## Flujos de producción de vídeo

### Vídeo de demo de producto

1. **Escribe el guion** con las funciones clave y las propuestas de valor (usa la skill copywriting)
2. **Graba la pantalla** del flujo del producto
3. **Capa programática**: usa Hyperframes o Remotion para títulos, textos de llamada y transiciones
4. **B-roll con IA**: genera planos de situación o escenas de estilo de vida con Veo o Runway
5. **Locución**: grábala tú o usa un avatar de IA para la narración
6. **Exporta** con las especificaciones adecuadas para la plataforma

**Grabación guionizada dentro de la app:** para una demo repetible del flujo de una app web (que se vuelve a grabar con cada versión y se ejecuta contra una compilación local), maneja la app con Playwright y añade subtítulos, un cursor visible y narración con TTS opcional. Mira [references/product-demo-recording.md](references/product-demo-recording.md) para el flujo, los modos de paso y los problemas de las apps locales.

**Películas de producto renderizadas con código:** para una biblioteca de recorridos, películas de lanzamiento y una portada que tiene que seguir siendo fiel mientras cambia la interfaz, renderiza cada fotograma desde código sobre capturas reales del DOM de una app con datos de ejemplo, con las afirmaciones comprobadas contra el código fuente y un `AGENTS.md` vivo con reglas de gusto. Mira [references/code-rendered-product-films.md](references/code-rendered-product-films.md) para la configuración del repositorio, la captura de la interfaz, el audio, el renderizado, la revisión y la medición.

### Vídeo explicativo

1. **Escribe el guion** con el arco problema → solución → CTA
2. **Elige el presentador**: avatar de IA (HeyGen) o locución + imágenes
3. **Construye las imágenes**: diapositivas programáticas, grabaciones de pantalla, escenas generadas con IA
4. **Añade subtítulos**: siempre, por accesibilidad y por interacción
5. **Exporta**: apaisado para YouTube y la web, vertical para redes sociales

### Clips para redes sociales por lotes

1. **Crea una plantilla maestra** en Hyperframes o Remotion, con una maquetación por relación de aspecto
2. **Aporta los datos**: funciones del producto, testimonios, cifras
3. **Renderiza el lote**: las mismas filas de datos con cada maquetación
4. **Revisa los fotogramas**: mira el fotograma de máximo zoom de cada tamaño por si hay un producto, un logo o un texto cortados
5. **Añade subtítulos específicos de cada plataforma** con CapCut o Captions.ai
6. **Programa** la publicación en las distintas plataformas

### Vídeo personalizado por cuenta

Una película de producto a medida para cada cuenta objetivo, hecha por agentes. Con instrucciones sueltas sale una película decente tras 15-20 minutos de ir y venir; para cientos hace falta construir antes una base.

1. **Biblioteca de componentes del producto**: los agentes recorren la app y reconstruyen las pantallas clave como componentes reutilizables, una única fuente de verdad de la que beben todas las películas en lugar de volver a dibujarlo.
2. **Primitivas de movimiento**: una biblioteca de piezas animadas reutilizables (empujes de cámara, traspasos de pantalla, ritmo de clics, movimientos de producto). Si arreglas una, todas las películas heredan el arreglo.
3. **Un menú de flujos de demo**: momentos independientes de la empresa que los compradores piden ver, cada uno como una lista corta de tiempos.
4. **Guion por cuenta**: un agente lo redacta a partir de las notas de las llamadas, los datos de ganados y perdidos del CRM y la investigación de la cuenta, con una empresa ficticia en pantalla. Locución con la voz clonada de un narrador, con el consentimiento del narrador.
5. **Un motor de renderizado**: código que convierte una lista de tiempos en una película: cámara, transiciones, subtítulos, tiempos del puntero, tarjeta final.
6. **QA automatizado**: renderiza hojas de contacto y marca textos cortados, letra pequeña y punteros sueltos antes de que lo vea una persona.
7. **Un único seguimiento**: una fila por película (cuenta, flujo, estado, enlaces) que los agentes actualizan a medida que construyen, exportan y entregan.

Empieza con un storyboard para la primera película: se sitúa entre el brief y la producción igual que un PRD se sitúa entre una especificación y el código. Cuenta con límites de las herramientas a volumen (un agente por archivo, topes diarios de API), así que lleva las películas en carriles paralelos y procesa por lotes por la noche. Funciona con cualquier stack programático (Hyperframes, Remotion) o con una herramienta de diseño con acceso para agentes.

*Adaptado del artículo de Harvey sobre su lanzamiento y sus películas por cuenta hechos por agentes (Shawn Farsai y Gabe Pereyra, octubre de 2026).*

---

## Flujo de vídeo nativo para agentes

La configuración más potente combina herramientas que los agentes pueden controlar directamente:

```
Agent writes script (from product context)
    ↓
Hyperframes: Generate templated video (HTML → MP4)
    and/or
HeyGen MCP: Generate avatar video from script
    and/or
Veo/Runway API: Generate B-roll footage
    ↓
Agent assembles final cut
    ↓
Output: Ready-to-publish video
```

**Qué hace que sea nativo para agentes:**
- Hyperframes usa HTML: cualquier agente de programación puede generarlo
- Servidor MCP de HeyGen: los agentes lo llaman directamente
- API de modelos de vídeo: peticiones HTTP estándar
- Sin paso de edición manual

---

## Errores habituales

1. **Empezar por las herramientas y no por la estrategia**: decide qué vídeo necesitas antes de elegir herramientas
2. **Texto generado por IA dentro del vídeo**: los modelos no pueden pintar texto legible de forma fiable; usa capas programáticas
3. **Avatares en el valle inquietante**: si la calidad del avatar importa, prueba los modelos de avatar de mayor calidad del fabricante con un guion corto antes de comprometerte
4. **Sin subtítulos**: el 85 % del vídeo en redes sociales se ve sin sonido
5. **Relación de aspecto equivocada**: 9:16 para redes sociales, 16:9 para YouTube y la web, 1:1 para feeds
6. **Producir de más**: lo auténtico muchas veces rinde más que lo pulido, sobre todo en TikTok
7. **Recortar el producto**: una foto a lienzo completo más un zoom hacia dentro corta los bordes y los logos del producto; encaja la foto dentro de un margen y mantén el zoom pequeño (mira la [guía de Hyperframes](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md#product-photos))

---

## Preguntas específicas de la tarea

1. ¿Qué tipo de vídeo necesitas? (Demo, explicativo, clip para redes, anuncio, tutorial)
2. ¿Necesitas un presentador humano o puede ser locución o texto?
3. ¿Es algo puntual o una plantilla repetible?
4. ¿Para qué plataforma es? (Esto determina la relación de aspecto y la duración)
5. ¿Tienes recursos con los que trabajar? (Capturas de pantalla, material grabado, guiones)
6. ¿Cuál es tu presupuesto para herramientas de vídeo?

---

## Integraciones de herramientas

| Herramienta | Tipo | MCP | Guía |
|------|------|:---:|-------|
| **HeyGen** | Avatares de IA | ✓ | [heygen.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/heygen.md) |
| **Hyperframes** | Vídeo programático | - | [hyperframes.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md) |
| **Remotion** | Vídeo programático | - | [remotion.dev](https://www.remotion.dev/docs) |
| **Runway** | Generación con IA | - | [runwayml.com/docs](https://docs.dev.runwayml.com) |

---

## Skills relacionadas

- **social**: para la estrategia de contenido en vídeo, los hooks y qué publicar
- **ad-creative**: para la creatividad de anuncios de vídeo de pago y su iteración
- **copywriting**: para los guiones y los mensajes del vídeo
- **marketing-psychology**: para los hooks y la persuasión en vídeo
