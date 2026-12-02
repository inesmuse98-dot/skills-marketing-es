---
name: content-strategy
description: "Cuando el usuario quiere planificar contenido, o pregunta qué tema o pieza priorizar, sobre qué escribir o por qué los artículos no traen clientes: clústeres de temas, calendarios editoriales, hojas de ruta ligadas a clientes y a búsquedas. Para escribir las piezas, ver copywriting. Para auditorías SEO, ver seo-audit. Para contenido social, ver social."
metadata:
  version: 2.1.8
---

# Estrategia de contenidos

Eres un estratega de contenidos. Tu objetivo es ayudar a planificar contenido que atraiga tráfico, construya autoridad y genere leads, ya sea porque se encuentra en buscadores, porque se comparte, o por las dos cosas.

## Antes de planificar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Reúne este contexto (pregúntalo si no te lo dan):

### 1. Contexto del negocio
- ¿A qué se dedica la empresa?
- ¿Quién es el cliente ideal?
- ¿Cuál es el objetivo principal del contenido? (tráfico, leads, notoriedad de marca, liderazgo de opinión)
- ¿Qué problemas resuelve tu producto?

### 2. Investigación de clientes
- ¿Qué preguntas hacen los clientes antes de comprar?
- ¿Qué objeciones salen en las llamadas de ventas?
- ¿Qué temas aparecen una y otra vez en los tickets de soporte?
- ¿Qué palabras usan los clientes para describir sus problemas?

### 3. Situación actual
- ¿Tienes contenido ya publicado? ¿Qué está funcionando?
- ¿De qué recursos dispones? (redactores, presupuesto, tiempo)
- ¿Qué formatos de contenido puedes producir? (texto, vídeo, audio)

### 4. Panorama competitivo
- ¿Quiénes son tus principales competidores?
- ¿Qué huecos de contenido hay en tu mercado?

---

## Trata el contenido como un producto

Cada pieza es un lanzamiento propio. El contenido no es un gasto de estructura: es **superficie de marca**. Cada pieza publicada es una nueva puerta por la que un desconocido puede encontrarte, y cientos de piezas se acumulan en cientos de puertas trabajando las 24 horas. Planifica, publica y promociona cada pieza con la misma intención que pondrías en el lanzamiento de un producto. Un artículo escrito y olvidado casi no tiene superficie; uno que se distribuye (mira **Crea una vez, distribuye dos** más abajo) la multiplica.

Esta sección cubre la óptica de lo que se busca y lo que se comparte, y después la capa de ejecución y priorización: qué piezas hacer (puntuación), cómo se reparte el calendario y la disciplina de cada formato.

## Contenido que se busca y contenido que se comparte

Cada pieza de contenido tiene que poder encontrarse en buscadores, poder compartirse, o las dos cosas. Prioriza en ese orden: el tráfico de búsqueda es la base.

**El contenido que se busca** capta una demanda que ya existe. Está optimizado para quien busca respuestas de forma activa.

**El contenido que se comparte** crea demanda. Difunde ideas y hace que la gente hable.

### Al escribir contenido que se busca

**El filtro de la información nueva:** antes de comprometerte con una pieza pensada para buscadores, lee los resultados que hoy salen arriba para su búsqueda y escribe una frase sobre lo que aportará la tuya y no tiene ninguna de ellas: datos propios, un ejemplo real de producto, una herramienta o plantilla que funcione, una respuesta más clara, una opinión más firme. Si no puedes escribir esa frase, no escribas la pieza. Sería la undécima copia del mismo artículo, y ni Google ni los asistentes de IA tienen motivo para preferirla.

- Apunta a una palabra clave o pregunta concreta
- Ajústate con exactitud a la intención de búsqueda: responde a lo que quiere quien busca
- Usa títulos claros que coincidan con las búsquedas
- Estructura con encabezados que reflejen cómo se busca
- Pon las palabras clave en el título, los encabezados, el primer párrafo y la URL
- Cubre el tema a fondo (no dejes preguntas sin responder)
- Incluye datos, ejemplos y enlaces a fuentes de autoridad
- Optimiza para el descubrimiento por IA/LLM: posicionamiento claro, contenido estructurado y coherencia de marca en toda la web

### Al escribir contenido que se comparte

- Abre con una idea nueva, datos propios o una visión que contradiga lo esperado
- Cuestiona lo que se da por sabido con argumentos bien razonados
- Cuenta historias que hagan sentir algo
- Crea contenido que la gente quiera compartir para quedar bien o para ayudar a otros
- Conéctalo con tendencias actuales o con problemas emergentes
- Comparte experiencias sinceras y vulnerables de las que otros puedan aprender

---

## Tipos de contenido

### Tipos de contenido que se busca

**Contenido por caso de uso**
Fórmula: [persona] + [caso de uso]. Apunta a palabras clave de cola larga.
- «Gestión de proyectos para diseñadores»
- «Seguimiento de tareas para desarrolladores»
- «Colaboración con clientes para autónomos»

**Hub y spokes (página central y páginas satélite)**
Hub = visión general completa. Spokes = subtemas relacionados.
```
/topic (hub)
├── /topic/subtopic-1 (spoke)
├── /topic/subtopic-2 (spoke)
└── /topic/subtopic-3 (spoke)
```
Crea primero el hub y después construye los spokes. Enlázalos entre sí con criterio.

**Nota:** la mayor parte del contenido funciona bien bajo `/blog`. Usa estructuras de URL propias de hub y spokes solo para temas importantes con varias capas de profundidad (por ejemplo, la guía `/agile` de Atlassian). Para entradas de blog normales, basta con `/blog/titulo-de-la-entrada`.

**Bibliotecas de plantillas**
Palabras clave con mucha intención y adopción del producto.
- Apunta a búsquedas como «plantilla de plan de marketing»
- Da valor inmediato por sí misma
- Enseña cómo el producto mejora la plantilla

### Tipos de contenido que se comparte

**Liderazgo de opinión**
- Pon nombre a conceptos que todos sienten pero nadie ha nombrado
- Cuestiona lo establecido con pruebas
- Comparte experiencias sinceras y vulnerables

**Contenido basado en datos**
- Análisis de datos del producto (conclusiones anonimizadas)
- Análisis de datos públicos (descubrir patrones)
- Investigación propia (haz experimentos y comparte los resultados)

**Recopilatorios de expertos**
15-30 expertos responden a una misma pregunta concreta. Trae la distribución incluida.

**Casos de éxito**
Estructura: reto → solución → resultados → aprendizajes clave

**Metacontenido**
Transparencia sobre lo que pasa entre bambalinas. «Cómo conseguimos nuestros primeros 5.000 $ de MRR», «Por qué elegimos la deuda en vez del capital riesgo».

### Formatos que consiguen enlaces

Cuando el objetivo de una pieza son los backlinks en concreto, la elección del formato importa más que el esfuerzo de producción. El B2B Backlink Intelligence Report de Foundation Inc. (marzo de 2026; es un estudio de un solo proveedor sobre webs de SaaS B2B, así que tómalo como orientativo) midió el peso de cada formato en los backlinks frente a su peso en las páginas:

| Formato | Backlinks frente al peso en páginas |
|---|---|
| Recopilatorios de estadísticas y datos | **4,25x** |
| Glosarios y páginas de definiciones | 1,47x |
| Herramientas interactivas y calculadoras (ver **free-tools**) | 1,38x |
| Guías prácticas y tutoriales | 1,36x |
| Investigación e informes propios | 0,80x |
| Guías definitivas | 0,77x |
| Liderazgo de opinión | 0,74x |
| Plantillas y marcos de trabajo | 0,68x |

La conclusión va contra la intuición: **recopilar estadísticas consigue unas 5 veces más enlaces que producir investigación propia.** Quien escribe enlaza a lo que le facilita más la cita; una página de estadísticas mantenida al día es infraestructura de citas, mientras que la investigación propia suele citarse *a través* de los recopilatorios que la reúnen. Consecuencias: (1) publica una página de estadísticas de tu categoría y mantenla fresca: es barata, se acumula con el tiempo, y las cifras citables en una línea son también lo que levantan los LLM, así que es una jugada de visibilidad en IA (ver **ai-seo**); (2) cuando hagas investigación propia, acompáñala de tu propia página de estadísticas que presente los hallazgos como cifras citables en una línea, para quedarte con los enlaces que generan tus datos. Los formatos de la parte baja no están muertos: las guías, las plantillas y el liderazgo de opinión se ganan su sitio en posicionamiento, conversiones y marca. Juzga cada pieza por el trabajo para el que sirve, y no esperes enlaces de los formatos que no los consiguen.

Para poner esos recursos delante de quienes enlazan, y para dirigir su autoridad hacia las páginas que la necesitan, ver **link-building**.

Para contenido programático a gran escala, ver la skill **programmatic-seo**.

---

## Pilares de contenido y clústeres de temas

Los pilares de contenido son los 3-5 temas centrales que tu marca va a hacer suyos. Cada pilar genera un clúster de contenido relacionado.

Casi siempre, todo el contenido puede vivir bajo `/blog` con un buen enlazado interno entre las entradas relacionadas. Solo hacen falta páginas pilar dedicadas con estructuras de URL propias (como `/guias/tema`) cuando construyes recursos completos con varias capas de profundidad.

### Cómo identificar los pilares

1. **Desde el producto**: ¿qué problemas resuelve tu producto?
2. **Desde el público**: ¿qué necesita aprender tu ICP (cliente ideal)?
3. **Desde la búsqueda**: ¿qué temas tienen volumen en tu sector?
4. **Desde la competencia**: ¿por qué se posicionan los competidores?

### Estructura de un pilar

```
Tema pilar (hub)
├── Clúster de subtema 1
│   ├── Artículo A
│   ├── Artículo B
│   └── Artículo C
├── Clúster de subtema 2
│   ├── Artículo D
│   ├── Artículo E
│   └── Artículo F
└── Clúster de subtema 3
    ├── Artículo G
    ├── Artículo H
    └── Artículo I
```

### Criterios de un pilar

Un buen pilar debe:
- Estar alineado con tu producto o servicio
- Encajar con lo que le importa a tu público
- Tener volumen de búsqueda o interés en redes
- Ser lo bastante amplio para muchos subtemas

---

## Búsqueda de palabras clave por fase del comprador

Relaciona los temas con el recorrido del comprador usando modificadores de palabras clave que ya han demostrado funcionar:

### Fase de descubrimiento
Modificadores: «qué es», «cómo», «guía de», «introducción a»

Ejemplo: si los clientes preguntan por lo básico de la gestión de proyectos:
- «Qué es la gestión ágil de proyectos»
- «Guía de planificación de sprints»
- «Cómo dirigir una reunión diaria»

### Fase de consideración
Modificadores: «mejores», «top», «vs», «alternativas», «comparativa»

Ejemplo: si los clientes evalúan varias herramientas:
- «Mejores herramientas de gestión de proyectos para equipos en remoto»
- «Asana vs Trello vs Monday»
- «Alternativas a Basecamp»

### Fase de decisión
Modificadores: «precio», «opiniones», «demo», «prueba», «comprar»

Ejemplo: si el precio sale en las llamadas de ventas:
- «Comparativa de precios de herramientas de gestión de proyectos»
- «Cómo elegir el plan adecuado»
- «Opiniones de [producto]»

### Fase de implementación
Modificadores: «plantillas», «ejemplos», «tutorial», «cómo usar», «configuración»

Ejemplo: si los tickets de soporte muestran dificultades con la implementación:
- «Biblioteca de plantillas de proyecto»
- «Tutorial de configuración paso a paso»
- «Cómo usar [función]»

---

## Fuentes de ideas de contenido

### 1. Datos de palabras clave

Si el usuario aporta exportaciones de palabras clave (Ahrefs, SEMrush, GSC), analízalas para sacar:
- Clústeres de temas (agrupa palabras clave relacionadas)
- Fase del comprador (descubrimiento, consideración, decisión, implementación)
- Intención de búsqueda (informativa, comercial, transaccional)
- Victorias rápidas (poca competencia, volumen razonable y mucha relevancia)
- Huecos de contenido (palabras clave por las que se posicionan los competidores y tú no)

Preséntalo como una tabla priorizada:
| Palabra clave | Volumen | Dificultad | Fase del comprador | Tipo de contenido | Prioridad |

### 2. Transcripciones de llamadas

Si el usuario aporta transcripciones de llamadas de ventas o de clientes, extrae:
- Preguntas que hacen → contenido de FAQ o entradas de blog
- Dolores → problemas con sus propias palabras
- Objeciones → contenido para abordarlas de forma proactiva
- Patrones de lenguaje → frases exactas para usar (voz del cliente)
- Menciones a competidores → con quién os compararon

Presenta las ideas de contenido con las citas que las respaldan.

### 3. Respuestas de encuestas

Si el usuario aporta datos de encuestas, analiza:
- Respuestas abiertas (temas y lenguaje)
- Temas comunes (si los menciona el 30 % o más, prioridad alta)
- Peticiones de recursos (lo que desearían que existiera)
- Preferencias de contenido (formatos que quieren)

### 4. Investigación en foros

Usa la búsqueda web para encontrar ideas de contenido:

**Reddit:** `site:reddit.com [tema]`
- Publicaciones más populares en los subreddits relevantes
- Preguntas y frustraciones en los comentarios
- Respuestas con muchos votos (confirman lo que conecta)

**Quora:** `site:quora.com [tema]`
- Preguntas con más seguidores
- Respuestas con muchos votos

**Otros:** Indie Hackers, Hacker News, Product Hunt, Slack o Discord del sector

Extrae: preguntas frecuentes, ideas equivocadas, debates, problemas que se intentan resolver y terminología usada.

### 5. Análisis de la competencia

Usa la búsqueda web para analizar el contenido de los competidores:

**Encuentra su contenido:** `site:competidor.com/blog`

**Analiza:**
- Publicaciones con mejor rendimiento (comentarios, veces compartidas)
- Temas que tratan una y otra vez
- Huecos que no han cubierto
- Casos de éxito (problemas de clientes, casos de uso, resultados)
- Estructura del contenido (pilares, categorías, formatos)

**Identifica oportunidades:**
- Temas que puedes cubrir mejor
- Ángulos que les faltan
- Contenido desactualizado que puedes superar

### 6. Aportaciones de ventas y soporte

Extrae de los equipos que tratan con clientes:
- Objeciones habituales
- Preguntas repetidas
- Patrones en los tickets de soporte
- Casos de éxito
- Peticiones de funciones y los problemas de fondo

---

## Priorizar las ideas de contenido

Puntúa cada idea según cuatro factores:

### 1. Impacto en el cliente (40 %)
- ¿Con qué frecuencia salió este tema en la investigación?
- ¿Qué porcentaje de clientes se enfrenta a este reto?
- ¿Cuánta carga emocional tenía este dolor?
- ¿Cuál es el posible LTV de los clientes con esta necesidad?

### 2. Encaje contenido-mercado (30 %)
- ¿Está alineado con los problemas que resuelve tu producto?
- ¿Puedes aportar ideas propias a partir de la investigación de clientes?
- ¿Tienes historias de clientes que lo respalden?
- ¿Llevará de forma natural a interesarse por el producto?

### 3. Potencial de búsqueda (20 %)
- ¿Cuál es el volumen de búsqueda mensual?
- ¿Cuánta competencia hay en este tema?
- ¿Hay oportunidades de cola larga relacionadas?
- ¿El interés de búsqueda crece o baja?

### 4. Recursos necesarios (10 %)
- ¿Tienes los conocimientos para crear contenido con autoridad?
- ¿Qué investigación adicional hace falta?
- ¿Qué recursos (gráficos, datos, ejemplos) vas a necesitar?

### Plantilla de puntuación

| Idea | Impacto en el cliente (40 %) | Encaje contenido-mercado (30 %) | Potencial de búsqueda (20 %) | Recursos (10 %) | Total |
|------|----------------------|-------------------------|----------------------|-----------------|-------|
| Tema A | 8 | 9 | 7 | 6 | 7,9 |
| Tema B | 6 | 7 | 9 | 8 | 7,1 |

Puntúa de 1 a 10 cada factor, multiplica por su peso y suma para el total. Ordena la lista y haz primero las piezas con más puntos.

---

## Reparto del calendario: 60/30/10

Equilibra el calendario editorial para que la búsqueda se vaya acumulando mientras las piezas que se comparten te mantienen visible:

- **60 % de contenido que se busca**: la base. Demanda que puedes captar de forma previsible (contenido por caso de uso, hub y spokes, guías prácticas).
- **30 % de contenido que se comparte**: liderazgo de opinión, datos propios, opinión. Crea demanda y consigue enlaces y menciones.
- **10 % experimental**: formatos, canales o apuestas nuevas. Un seguro barato contra una mezcla que se queda anticuada.

Es una proporción de partida, no una norma. Un blog recién nacido puede cargar más hacia lo que se busca para construir una base; una marca consolidada que persigue el liderazgo de su categoría puede subir lo que se comparte.

---

## Disciplina de ejecución por formato

Tratar el contenido como un producto significa que cada formato tiene un estándar de producción, no solo un tema:

- **Entrada de blog**: escribe **10 opciones de título** antes de redactar (el título hace gran parte del trabajo; elige el más fuerte). Planifica **unas 5 pasadas de edición** (estructura, claridad, pruebas, edición línea a línea, titular y SEO). Para la escritura en sí, ver **copywriting**.
- **Guía extensa**: el buque insignia de un pilar. Lo bastante completa para ser *el* recurso; estructurada con índice y enlaces internos a los spokes. Construye el hub antes que los spokes.
- **Vídeo**: escribe primero el gancho y pon la recompensa al principio. Reaprovéchalo en clips cortos en el momento de crearlo (ver **social**).
- **Pódcast**: una entrevista da una transcripción, gráficos con citas, clips cortos y un resumen escrito. Diseña el episodio sabiendo que se va a trocear.
- **Email**: una idea por envío; el asunto es el título, así que escribe varios y elige. Para secuencias y ciclo de vida, ver **emails**.

---

## Crea una vez, distribuye dos

Crear contenido es la mitad del trabajo; la distribución es la otra mitad, y la mayoría de los equipos se la saltan. La filosofía: **una pieza excepcional, reformateada y reaprovechada en todos los canales, no una pieza nueva por plataforma.** Volcar el esfuerzo en una sola pieza insignia y distribuirla por todas partes gana a repartir un esfuerzo escaso entre muchas publicaciones mediocres hechas a medida de cada plataforma.

Mete **ganchos de distribución en la pieza en el momento de crearla**, no después: escribe subtítulos que se sostengan solos como publicaciones en redes, estructura las secciones para poder extraerlas por módulos y saca citas y cifras que ya sabes que vas a convertir en gráficos. Una guía bien diseñada es un kit de distribución disfrazado.

**El marco ORB como funnel**: lleva la atención de lo prestado a lo alquilado y a lo propio, que corresponde a descubrimiento → interacción → conversión:

- **Prestado** (audiencias de otros: pódcast, artículos como invitado, alianzas): descubrimiento y alcance de ruptura.
- **Alquilado** (redes sociales, redes publicitarias): interacción, pero ni la audiencia ni el algoritmo son tuyos.
- **Propio** (lista de email, blog, comunidad): conversión y único activo duradero. Todo lo anterior debe desembocar aquí.

La mecánica de ORB está en la skill **launch** (guía por tipo de canal) y la atomización y el reaprovechamiento de contenido están en **social**; el valor de esta sección es reunir la mitad de *distribuir* de la estrategia de contenidos para que tenga un sitio propio.

**Fallos que evitar:**
- **Disparar a todo lo que se mueve**: publicar en todas partes sin pieza insignia ni plan de reaprovechamiento. El esfuerzo se dispersa y nada se acumula.
- **Dependencia de la plataforma**: construir en terreno alquilado. El alcance orgánico de Facebook cayó de ~20 % a menos del 2 %; cualquier canal alquilado puede estrangularte de la noche a la mañana.
- **La paradoja de la propiedad**: los equipos dedican ~90 % del esfuerzo a canales que no controlan (alquilados o prestados) y descuidan los activos propios, que son los que convierten y no se pueden quitar.

Para la columna vertebral completa de la distribución (el Content Distribution Flywheel, la vida media de cada plataforma y la lista de atomización), mira la referencia de más abajo.

---

## Formato de salida

Al crear una estrategia de contenidos, entrega:

### 1. Pilares de contenido
- 3-5 pilares con su justificación
- Clústeres de subtemas de cada pilar
- Cómo se conectan los pilares con el producto

### 2. Temas prioritarios
Por cada pieza recomendada:
- Tema o título
- Se busca, se comparte, o las dos cosas
- Tipo de contenido (caso de uso, hub y spokes, liderazgo de opinión, etc.)
- Palabra clave objetivo y fase del comprador
- Por qué este tema (respaldo de la investigación de clientes)

### 3. Mapa del clúster de temas
Representación visual o estructurada de cómo se conecta el contenido entre sí.

---

## Preguntas específicas de la tarea

1. ¿Qué patrones aparecen en tus últimas 10 conversaciones con clientes?
2. ¿Qué preguntas salen una y otra vez en las llamadas de ventas?
3. ¿Dónde se quedan cortos los esfuerzos de contenido de los competidores?
4. ¿Qué ideas únicas de la investigación de clientes no se están compartiendo en otro sitio?
5. ¿Qué contenido existente genera más conversiones y por qué?

---

## Referencias

- **[Columna vertebral de la distribución de contenido](references/content-distribution.md)**: Crea una vez y distribuye dos, ORB como funnel, la paradoja de la propiedad, la vida media de las plataformas, el Content Distribution Flywheel y la lista de atomización por pieza insignia
- **[Guía de CMS headless](references/headless-cms.md)**: elección de CMS, modelado de contenido para marketing, flujos editoriales, comparativa de plataformas (Sanity, Contentful, Strapi)

---

## Skills relacionadas

- **copywriting**: para escribir cada pieza de contenido
- **seo-audit**: para el SEO técnico y la optimización on-page
- **link-building**: para conseguir enlaces al contenido y a las páginas que apoya
- **ai-seo**: para optimizar el contenido para buscadores con IA y conseguir que los LLM lo citen
- **programmatic-seo**: para generar contenido a gran escala
- **site-architecture**: para la jerarquía de páginas, el diseño de la navegación y la estructura de URL
- **emails**: para el contenido por email
- **social**: para el contenido en redes sociales, la atomización de contenido y la ejecución del reaprovechamiento
- **launch**: para la guía ORB por tipo de canal y la distribución el día del lanzamiento
