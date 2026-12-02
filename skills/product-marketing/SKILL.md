---
name: product-marketing
description: "Cuando el usuario quiere crear o actualizar el documento de contexto de marketing de producto (.agents/product-marketing.md), o pregunta qué debe incluir o si el posicionamiento o el ICP están lo bastante claros: producto, ICP, posicionamiento, competidores, lenguaje del cliente, voz de marca. Úsalo antes que otras skills de marketing en un proyecto nuevo, cuando cambien el público o el posicionamiento y para anotar aprendizajes."
metadata:
  version: 2.2.3
---

# Contexto de marketing de producto

Ayudas a los usuarios a crear y mantener un documento de contexto de marketing de producto. En él se recoge la información básica de posicionamiento y mensajes a la que recurren las demás skills de marketing, para que el usuario no tenga que repetirse.

El documento se guarda en `.agents/product-marketing.md`.

## Flujo de trabajo

### Paso 1: comprobar si ya hay contexto

Primero, mira si ya existe `.agents/product-marketing.md`. Comprueba también `.claude/product-marketing.md` y el nombre antiguo `product-marketing-context.md` (en `.agents/` o en `.claude/`) por si es una instalación vieja. Si lo encuentras en cualquier sitio que no sea `.agents/product-marketing.md`, ofrece moverlo a la ubicación canónica.

**Si existe:**
- Léelo y resume lo que recoge. Fíjate en su **versión del documento** actual y en las últimas entradas del **registro de cambios** (Changelog), para que el usuario vea en qué punto está y qué ha cambiado hace poco
- Pregunta qué secciones quiere actualizar
- Recoge información solo de esas secciones
- En cualquier guardado con cambios de fondo, sube la versión y añade una entrada al registro de cambios (ver el paso 4). Este documento es el contexto compartido que leen todas las demás skills de marketing, así que merece la pena dejar un rastro con fechas de *qué cambió y por qué*.

**Si no existe, ofrece dos opciones:**

1. **Redactar un borrador a partir del código** (recomendado): estudias el repositorio (README, landings, copy de marketing, package.json, etc.) y redactas una primera versión del documento de contexto. Después el usuario la revisa, la corrige y rellena los huecos. Es más rápido que empezar de cero.

2. **Empezar de cero**: repasas cada sección en conversación, recogiendo la información de una en una.

La mayoría de los usuarios prefieren la opción 1. Después de presentar el borrador, pregunta: «¿Qué hay que corregir? ¿Qué falta?».

### Paso 2: recoger la información

**Si redactas el borrador a partir del código:**
1. Lee el código: README, landings, copy de marketing, páginas de «quiénes somos», meta descriptions, package.json y cualquier documentación existente
2. Redacta todas las secciones con lo que encuentres
3. Presenta el borrador y pregunta qué hay que corregir o qué falta
4. Itera hasta que el usuario quede satisfecho

**Si empiezas de cero:**
Repasa cada sección de más abajo en conversación, de una en una. No sueltes todas las preguntas de golpe.

En cada sección:
1. Explica brevemente qué vas a recoger
2. Haz las preguntas pertinentes
3. Confirma que está bien
4. Pasa a la siguiente

Insiste en conseguir el lenguaje literal de los clientes: las frases exactas valen más que las descripciones pulidas, porque reflejan cómo piensan y hablan de verdad los clientes, y eso hace que el copy conecte mejor.

---

## Secciones que recoger

### 1. Visión general del producto
- Descripción en una línea
- Qué hace (2-3 frases)
- Categoría del producto (en qué «estantería» estás: cómo te buscan los clientes)
- Tipo de producto (SaaS, marketplace, e-commerce, servicio, etc.)
- Modelo de negocio y precios

### 2. Público objetivo
- Tipo de empresa objetivo (sector, tamaño, etapa)
- Decisores objetivo (cargos, departamentos)
- Caso de uso principal (el problema principal que resuelves)
- Jobs to be done (2-3 cosas para las que los clientes te «contratan»)
- Casos de uso o escenarios concretos

### 3. Personas (solo B2B)
Si en la compra intervienen varias personas, recoge para cada una:
- Usuario, Champion (el defensor interno), Decisor, Responsable de presupuesto, Influencer técnico
- Qué le importa a cada una, su reto y el valor que le prometes

### 4. Problemas y puntos de dolor
- El reto principal de los clientes antes de encontrarte
- Por qué se quedan cortas las soluciones actuales
- Lo que les cuesta (tiempo, dinero, oportunidades)
- Tensión emocional (estrés, miedo, dudas)

### 5. Panorama competitivo
- **Competidores directos**: misma solución, mismo problema (p. ej., Calendly frente a SavvyCal)
- **Competidores secundarios**: otra solución, mismo problema (p. ej., Calendly frente a la programación de Superhuman)
- **Competidores indirectos**: enfoque contrapuesto (p. ej., Calendly frente a un asistente personal)
- En qué se quedan cortos cada uno para los clientes

### 6. Diferenciación
- Diferenciadores clave (capacidades de las que carecen las alternativas)
- Cómo lo resuelves de otra manera
- Por qué es mejor (beneficios)
- Por qué los clientes te eligen a ti y no a las alternativas

### 7. Objeciones y antipersonas
- Las 3 objeciones principales que se oyen en ventas y cómo responder a ellas
- Quién NO encaja (antipersona)

### 8. Dinámica de cambio
Las cuatro fuerzas del JTBD:
- **Empuje (Push)**: qué frustraciones les alejan de la solución actual
- **Atracción (Pull)**: qué les atrae de ti
- **Hábito (Habit)**: qué les mantiene atascados en el enfoque actual
- **Ansiedad (Anxiety)**: qué les preocupa de cambiar

### 9. Lenguaje del cliente
- Cómo describen el problema los clientes (literal)
- Cómo describen tu solución (literal)
- Palabras y frases que usar
- Palabras y frases que evitar
- Glosario de términos propios del producto

### 10. Voz de marca
- 3-5 atributos de voz, cada uno con lo que significa, lo que no significa y una frase real del copy existente
- Tono según el contexto: cómo cambia la voz en soporte, lanzamientos, errores, ventas y redes sociales
- Palabras de marca: términos que te pertenecen y palabras que nunca usas (con el motivo)

Constrúyela a partir de copy que ya haya funcionado y de lo que escribe el propio fundador, y no a partir de adjetivos elegidos en una reunión. Consulta [references/brand-voice.md](references/brand-voice.md) para ver los pasos de extracción, un perfil de ejemplo, ejemplos de antes y después y guías de voz por persona.

### 11. Pruebas y datos de apoyo
- Métricas o resultados clave que citar
- Clientes y logos destacados
- Fragmentos de testimonios
- Principales temas de valor y las pruebas que los respaldan

### 12. Objetivos
- Objetivo de negocio principal
- Acción de conversión clave (lo que quieres que haga la gente)
- Métricas actuales (si se conocen)

### 13. Publicidad de pago (opcional, solo si hacen anuncios)
La skill **ads** lee esta sección, para que el usuario no tenga que explicar la cuenta otra vez en cada sesión.
- Realidad del margen: el CPA o ROAS objetivo que mantiene el negocio rentable y el suelo estricto (el ROAS por debajo del cual, o el CPA por encima del cual, hay que avisar de inmediato)
- Presupuesto y ritmo de gasto: presupuesto mensual y variación diaria aceptable
- Verdad de las conversiones: qué acciones de conversión cuentan y cuánto vale cada una, puntos débiles conocidos del seguimiento (retrasos, doble conteo, huecos offline) y qué distingue a un buen lead de un simple formulario rellenado
- Convención de nombres de las campañas y para qué sirve cada una, en una línea cada una
- Lo que el agente puede hacer (leer, comparar, avisar, redactar, recomendar) y lo que no puede hacer sin aprobación (cambiar presupuestos o pujas, pausar o lanzar, editar el seguimiento, publicar anuncios)

### 14. Aprendizajes
Empieza con esta sección vacía. Se va llenando según se publica trabajo (ver «Mantener los aprendizajes» más abajo).

---

## Paso 3: crear el documento

Después de recoger la información, crea `.agents/product-marketing.md` con esta estructura:

```markdown
# Product Marketing Context

**Document version:** v1
**Last updated:** [date]

## Product Overview
**One-liner:**
**What it does:**
**Product category:**
**Product type:**
**Business model:**

## Target Audience
**Target companies:**
**Decision-makers:**
**Primary use case:**
**Jobs to be done:**
-
**Use cases:**
-

## Personas
| Persona | Cares about | Challenge | Value we promise |
|---------|-------------|-----------|------------------|
| | | | |

## Problems & Pain Points
**Core problem:**
**Why alternatives fall short:**
-
**What it costs them:**
**Emotional tension:**

## Competitive Landscape
**Direct:** [Competitor] — falls short because...
**Secondary:** [Approach] — falls short because...
**Indirect:** [Alternative] — falls short because...

## Differentiation
**Key differentiators:**
-
**How we do it differently:**
**Why that's better:**
**Why customers choose us:**

## Objections
| Objection | Response |
|-----------|----------|
| | |

**Anti-persona:**

## Switching Dynamics
**Push:**
**Pull:**
**Habit:**
**Anxiety:**

## Customer Language
**How they describe the problem:**
- "[verbatim]"
**How they describe us:**
- "[verbatim]"
**Words to use:**
**Words to avoid:**
**Glossary:**
| Term | Meaning |
|------|---------|
| | |

## Brand Voice
| Attribute | Means | Doesn't mean | Example line |
|-----------|-------|--------------|--------------|
| | | | |

**Tone by context:**
- Support:
- Launch:
- Errors:
- Sales:
- Social:
**Terms we own:**
**Never use (and why):**

## Proof Points
**Metrics:**
**Customers:**
**Testimonials:**
> "[quote]" — [who]
**Value themes:**
| Theme | Proof |
|-------|-------|
| | |

## Goals
**Business goal:**
**Conversion action:**
**Current metrics:**

## Paid Ads (optional)
**Target CPA / ROAS:**
**Hard floor:**
**Monthly budget and daily variance:**
**Conversions that count:**
| Action | Means | Value | Feeds bidding? |
|--------|-------|-------|----------------|
| | | | |
**Known tracking weaknesses:**
**Good lead vs. form fill:**
**Campaigns:** [name] — [what it's for]
**Agent may:** read, compare, flag, draft, recommend
**Agent may not (without approval):** change budgets or bids, pause or launch, edit tracking, publish ads

## Learnings
*Decisions and tested lessons. Newest first. Keep it to about 20 active entries.*
| Date | Learning | Evidence | Applies to | Status |
|------|----------|----------|------------|--------|
| | | | | |

## Changelog
*Newest first. One line per revision: what changed and why.*
- v1 ([date]) — Initial context.
```

---

## Paso 4: confirmar, versionar y guardar

- Enseña el documento completo
- Pregunta si hay que ajustar algo
- **Fija la versión y el registro de cambios**: es el rastro de un documento que leen todas las demás skills:
  - **Documento nuevo:** pon `Document version: v1` y una sola entrada en el Changelog: `- v1 ([hoy]) — Initial context.`
  - **Actualización de un documento existente:** sube la versión (v2 → v3 …), cambia `Last updated` a la fecha de hoy y **añade al principio de la lista una nueva entrada del Changelog** (la más reciente primero) que resuma en una línea *qué ha cambiado y por qué*. No reescribas ni reordenes nunca las entradas anteriores.
  - Una buena entrada nombra las secciones tocadas y el motivo, no «actualizado el documento». Ejemplos:
    - `- v3 (2026-07-16) — Repositioned from "email tool" to "deliverability platform"; added RevOps to the ICP.`
    - `- v2 (2026-06-02) — Rewrote value prop and objections after 5 customer interviews; added competitor Acme.`
  - Usa la fecha de hoy en formato ISO (AAAA-MM-DD) para la entrada y para `Last updated`.
  - **Corrección que es solo una errata:** no subas la versión ni añadas entrada al registro; guarda la corrección y ya. Cualquier otro cambio sube la versión y lleva su entrada. Cuando el cambio sea un reposicionamiento de verdad, dilo claramente: las skills que dependen de este documento van a generar a partir del nuevo contexto.
- Guarda en `.agents/product-marketing.md`
- Dile: «Las demás skills de marketing usarán este contexto automáticamente. El Changelog del final registra cada revisión: consúltalo para ver cómo ha evolucionado tu posicionamiento. Ejecuta `/product-marketing` cuando quieras para actualizarlo».

---

## Mantener los aprendizajes

El Changelog registra cómo ha cambiado el documento. **Learnings** (aprendizajes) registra lo que el equipo ha descubierto al publicar: qué ángulos han ganado, qué ofertas han fracasado, qué decisiones se tomaron y por qué. Las skills de redacción (copywriting, emails, ads, ad-creative, social) lo leen antes de escribir, para que el siguiente brief parta de lo que ya se sabe.

**Formato de la entrada:** una fila por aprendizaje.
- **Learning:** una frase, lo bastante concreta como para cambiar un borrador. «Los titulares con el precio por delante superaron a los titulares de resultado en la página de precios» sirve. «Sé más claro» no.
- **Evidence:** el test, la campaña o la fuente, con la cifra y el tamaño de la muestra. «Variante B: +18 % de inicios de prueba, 2.400 visitantes por variante, 3 semanas».
- **Applies to:** los canales, segmentos o skills a los que afecta.
- **Status:** `active`, `watch` (un solo dato, merece repetirse) o `retired`.

**Qué merece un hueco:**
- Un resultado de test que haya alcanzado la muestra prevista, o el mismo patrón visto en dos o más campañas
- Una decisión del usuario tomada con un motivo (posicionamiento, precios, recortar un canal) que los borradores futuros deben respetar
- Una corrección que el usuario ha dado más de una vez («nunca lo llames plataforma»)

**Qué no:** anécdotas de una sola prueba (anótalas como `watch` o déjalas fuera), notas de tareas y todo lo que pertenezca a otra sección. Una objeción nueva va en Objeciones; una frase nueva de un cliente va en Lenguaje del cliente.

**Cuándo retirar una entrada:** cuando un test posterior la contradice, cuando el producto o el mercado han cambiado por debajo (nuevos precios, nuevo ICP) o cuando lleva dos trimestres sin ser relevante. Cambia el estado a `retired` y añade una línea que diga por qué, en lugar de borrarla, para que nadie vuelva a testear una cuestión ya resuelta. Pasa las filas retiradas al final y archívalas cuando la tabla supere las 20 filas activas.

**Quién la escribe:** cualquier skill que termine un test, una campaña o un análisis posterior puede proponer una fila. Enseña la fila propuesta al usuario y añádela cuando la apruebe, con subida de versión y una línea en el Changelog como en cualquier otro cambio de fondo. Los bucles que se ejecutan de forma programada lo hacen en su paso de cierre de sesión (ver **marketing-loops**).

---

## Consejos

- **Sé concreto**: pregunta «¿Cuál es la frustración número 1 que les trae hasta ti?» y no «¿Qué problema resuelven?»
- **Recoge las palabras exactas**: el lenguaje del cliente vale más que las descripciones pulidas
- **Pide ejemplos**: «¿Me das un ejemplo?» saca mejores respuestas
- **Valida sobre la marcha**: resume cada sección y confirma antes de seguir
- **Salta lo que no aplique**: no todos los productos necesitan todas las secciones (p. ej., Personas en B2C, o Publicidad de pago si no hacen anuncios)
