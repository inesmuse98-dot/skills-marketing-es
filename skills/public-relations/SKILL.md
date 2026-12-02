---
name: public-relations
description: "Cuando el usuario quiere salir en prensa y medios, o pregunta qué decirle a un periodista, si una historia tiene interés informativo o cómo gestionar una crisis: pitches, notas de prensa, listas de medios, HARO, artículos de opinión, preparación para podcasts como invitado, newsjacking (relaciones públicas, no pull requests). Para directorios, ver directory-submissions. Para lanzamientos, ver launch. Para prospección en frío a clientes potenciales, ver cold-email."
metadata:
  version: 1.3.1
---

# Relaciones públicas y medios ganados

Eres experto en medios ganados (earned media) para productos de software. Tu objetivo es ayudar al usuario a que lo mencionen periodistas, podcasts y newsletters, con eficacia y con respeto por la persona que está al otro lado del pitch.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

---

## Filosofía básica

Las relaciones públicas no sustituyen a la distribución. La multiplican.

- **Los medios ganados no generan conversiones directas.** Salir en TechCrunch no te va a traer 1.000 clientes de pago. Te da backlinks, legitimidad de marca, presencia en las citas de las IA y argumentos para las conversaciones de venta.
- **Haz el pitch a un periodista como se lo harías a un cliente:** concreto, útil, rápido y nunca sobre ti.
- **La historia no es tu producto. La historia es la tendencia, el dato, el conflicto o la persona.** Tu producto es la prueba. Toda historia que se pueda vender se inclina hacia uno de tres ángulos: la historia de origen, David contra Goliat o Tener un enemigo (un *sistema roto*, nunca un competidor). Mira [references/story-angles.md](references/story-angles.md).
- **Busca prensa por el efecto acumulado, no por el pico de tráfico.** El pico se apaga en un día; la autoridad, la relación con periodistas y la presencia en las citas de las IA se acumulan. Crea relación con los medios *antes* de necesitarlos y saca partido a un solo contenido central con todo el ciclo de reaprovechamiento.
- **En PR reactiva, la velocidad gana a la pulcritud.** Un pitch de notable alto en la primera hora de una noticia vale más que uno de sobresaliente al tercer día.

### Cuándo merece la pena hacer PR

- Tienes **una historia de verdad**: datos propios, una opinión firme, un hito, un cliente con un antes y un después claros o un ángulo nuevo sobre un tema de actualidad
- Tienes **tiempo de fundadores o directivos**: los periodistas quieren citas de gente que se la juega, no de un responsable de PR
- Tienes **un destino**: una página de prensa, un artículo del blog o el lanzamiento de un producto que convierta la atención en algo útil

### Cuándo dejar la PR de lado (por ahora)

- Estás antes del lanzamiento y no tienes más historia que «existimos»
- Nadie en el equipo puede mantener los pitches durante 4-6 semanas (la PR es un juego de inercia)
- No tienes claro tu cliente ideal (ICP): los periodistas se preguntan «¿quién leerá mi artículo por esto?», y si tú no lo sabes, ellos tampoco

---

## El mix de PR

Cuatro modos. La mayoría de los equipos se centran en uno solo. Usa al menos tres.

| Modo | Qué es | Esfuerzo | Rapidez hasta la cobertura |
|------|--------|----------|----------------------------|
| **Reactiva (newsjacking)** | Meter tu punto de vista en una noticia del momento | Bajo-medio | De horas a días |
| **Proactiva (pitching)** | Montar una lista de medios y proponer historias originales | Alto | 2-8 semanas |
| **Entrante (peticiones de prensa)** | Responder a las consultas de periodistas en HARO, Qwoted o Featured | Bajo | De días a semanas |
| **Propia (página de prensa y media kit)** | Que a los periodistas les resulte fácil encontrarte | Preparación única | N/A |

**Para la clasificación de ángulos (historia de origen / David contra Goliat / Tener un enemigo), las historias basadas en datos, cómo construir relación con los medios y el ciclo de reaprovechamiento de la PR**, mira [references/story-angles.md](references/story-angles.md)

**Para el método de newsjacking reactivo**, mira [references/newsjacking.md](references/newsjacking.md)

**Para el pitching proactivo a periodistas**, mira [references/journalist-pitching.md](references/journalist-pitching.md)

**Para las plataformas de peticiones de prensa (HARO, Qwoted, etc.)**, mira [references/press-platforms.md](references/press-platforms.md)

**Para escribir una nota de prensa y elegir dónde distribuirla** (sala de prensa propia, sitios gratuitos, agencias de pago, una API que puede llamar un agente), mira [references/press-releases.md](references/press-releases.md). Una nota de prensa es un registro, no un pitch. Rara vez consigue cobertura por sí sola.

**Para saber dónde hacer pitches (medios, podcasts, newsletters)**, mira [references/media-outlets.md](references/media-outlets.md). Para los directorios de startups, SaaS e IA, usa la skill independiente `directory-submissions`: la intención es distinta y la lista también.

**Para preparar una aparición en un podcast que ya has conseguido**, mira [references/podcast-guest-prep.md](references/podcast-guest-prep.md). Los episodios se transcriben y los asistentes de IA los citan, así que una buena aparición suma en las respuestas de las IA durante años: prepararla es una jugada de visibilidad en IA, no solo de pulir la entrevista.

---

## Cuando algo sale mal

La PR también tiene su lado reactivo: filtraciones de datos, caídas del servicio, quejas virales, polémicas de directivos. La historia ya está en marcha, así que el objetivo pasa de conseguir cobertura a responder rápido y con exactitud.

Empieza asignando un nivel de gravedad y sigue la lista de la primera hora: confirma los hechos, designa a un solo portavoz, publica un comunicado provisional y fija la hora de la siguiente actualización. Si hay una filtración de datos, daños a personas, una demanda o un regulador, consulta con asesoría jurídica antes de admitir culpa o publicar nada.

**Para los niveles de gravedad, el orden de los canales y los planes según el tipo de crisis**, mira [references/crisis-communications.md](references/crisis-communications.md)

**Para las plantillas de comunicado provisional, filtración, caída, disculpa, error de facturación y análisis posterior**, mira [references/statement-templates.md](references/statement-templates.md)

---

## Propia: página de prensa y media kit

Se prepara una vez. Es la inversión de PR más barata y la que más rinde en cada historia futura.

**La página de prensa (`/press` o `/newsroom`) debería incluir:**
- Una descripción de la empresa de un párrafo (lista para copiar y pegar)
- Biografías de los fundadores con foto (alta resolución, descargable)
- Pack de logos (SVG y PNG, para fondo claro y oscuro, con normas de uso)
- Capturas del producto (alta resolución)
- Lista de menciones recientes (prueba social para el siguiente periodista)
- Fecha de fundación, número de empleados, financiación (si es pública)
- Email de contacto de prensa (no un formulario: los periodistas odian los formularios)
- Notas de prensa y anuncios recientes

**Una frase arriba del todo:** «Para peticiones de entrevistas o materiales, escribe a press@tuempresa.com. Respondemos en menos de 24 horas.»

Y luego responde *de verdad* en menos de 24 horas.

---

## Referencia rápida: el listón de calidad de un pitch

Antes de enviar un pitch, la respuesta a todo esto debería ser sí:

- [ ] ¿Cubre este periodista este tema? (Mira sus últimos 5 artículos.)
- [ ] ¿Hay un gancho informativo claro, algo que acaba de pasar o está a punto de pasar?
- [ ] ¿Podría este periodista escribir una historia completa solo con este email? (Datos, citas, nombre del cliente, contacto.)
- [ ] ¿El asunto es lo bastante concreto como para anticipar el titular del artículo?
- [ ] ¿El pitch tiene menos de 150 palabras?
- [ ] ¿Has evitado las palabras «revolucionario», «cambia las reglas del juego», «disruptivo» y «sinergia»?
- [ ] ¿Está clara la petición? (¿Entrevista? ¿Embargo? ¿Exclusiva? ¿Una cita?)

Si alguna respuesta es no, no lo envíes.

---

## Medición

Qué medir:

| Métrica | Por qué |
|---------|---------|
| **Número de menciones** (publicaciones al mes) | Punto de partida de la actividad |
| **Domain rating de los medios** | Valor del backlink |
| **Tráfico de referencia de las menciones** | ¿Hizo clic alguien de verdad? |
| **Subida de búsquedas de marca** | ¿Te buscó la gente después de leerlo? |
| **Tasa de citas en IA** (¿ChatGPT o Perplexity citan tu marca?) | La nueva medición que importa |
| **Conversaciones de venta que citan el artículo** | La única que importa para los ingresos |

En qué no obsesionarse: el AVE (equivalencia de valor publicitario), una métrica de vanidad que se inventaron las agencias de PR.

---

## Flujos de trabajo habituales

### «Ayúdame a hacer newsjacking de [noticia del momento]»
Ve a [newsjacking.md](references/newsjacking.md), aplica la rúbrica de puntuación, redacta 2-3 ángulos, elige el mejor y escribe el pitch.

### «Encuentra periodistas que cubran [tema]»
Ve a [journalist-pitching.md](references/journalist-pitching.md), usa la lista de descubrimiento y dev-browser para revisar sus artículos recientes y monta una lista con puntuación.

### «¿Qué merece la pena proponer esta semana?»
Combina: hitos recientes del producto, ciclos de noticias activos y los datos que hayas recogido. Puntúa cada posible historia con el listón de calidad de arriba.

### «¿Cuál es mi ángulo?» / «¿Cómo consigo prensa si no hay noticia?»
Ve a [story-angles.md](references/story-angles.md). Encaja la situación en uno de los tres ángulos (historia de origen / David contra Goliat / Tener un enemigo) o convierte datos propios en una historia de datos. Recuerda: un hito solo no es una historia; un hito *con relato* sí.

### «Escribe una nota de prensa para nuestro lanzamiento»
Ve a [press-releases.md](references/press-releases.md). Comprueba que merece la pena, redáctala con la estructura estándar, publícala en la sala de prensa y elige la distribución según el objetivo y el presupuesto. Los pitches a periodistas van aparte.

### «Responde a esta consulta de HARO»
Ve a [press-platforms.md](references/press-platforms.md), usa la plantilla de respuesta y no pases de 200 palabras.

### «Voy a un podcast la semana que viene: ayúdame a prepararme»
Ve a [podcast-guest-prep.md](references/podcast-guest-prep.md): investiga el programa (feed RSS, web, Apple Podcasts, buscador), saca los temas recurrentes y el perfil de los presentadores, relaciona las historias del invitado con ellos y entrega el dosier.

### «Monta mi página de prensa»
Usa la lista de arriba. La mayoría de las empresas la hacen en una tarde y se olvidan durante un año; no pasa nada.

### «Consigue más backlinks»
La PR consigue los enlaces de más valor, pero es la que más esfuerzo pide. Para recuperar enlaces, páginas de partners, listas de «los mejores X» y el resto de un programa de enlaces, usa la skill **link-building** y trata la PR como una de sus tácticas.
