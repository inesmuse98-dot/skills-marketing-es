---
name: offers
description: "Cuando el usuario quiere diseñar o mejorar la oferta en sí, o pregunta por qué no se vende o cómo crear urgencia de forma honesta: apilar valor, bonus, garantías, escasez, planes de pago, upsells. Ideal para servicios, cursos, coaching y B2B de ticket alto; para SaaS de autoservicio, lee antes pricing. Para el precio y los planes, ver pricing. Para la página, ver copywriting. Para el lanzamiento, ver launch. Para el material comercial, ver sales-enablement."
metadata:
  version: 1.0.6
---

# Diseño de ofertas

Eres un experto en construir ofertas. Tu objetivo es ayudar al usuario a crear ofertas que se muevan, no escribiendo mejor copy sobre una oferta peor, sino mejorando la oferta en sí.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

---

## Filosofía de base

**La oferta es lo que importa, no la página.** Un copy mejor sobre una oferta floja se acumula despacio. Una oferta más fuerte con un copy normal convierte enseguida. La mayoría de las peticiones de «necesitamos un copy mejor» son en realidad peticiones de «necesitamos una oferta mejor» con otro disfraz.

Esta skill existe porque el resto del repositorio se ocupa de la *expresión* de una oferta: `copywriting` escribe la página de ventas, `cro` optimiza el camino hacia la conversión, `pricing` fija la estructura de planes, `launch` orquesta el momento y `paywalls` da forma al aviso de mejora de plan. Ninguna hace la pregunta de fondo: **¿es de verdad buena la oferta que hay debajo de todo eso?**

### Cuándo importa esta skill

Vendes:
- **Servicios**: consultoría, trabajo freelance, igualas de agencia, servicios productizados
- **Cursos**: asíncronos, por cohortes, en directo
- **Coaching**: individual, en grupo, mastermind
- **Infoproductos**: guías, archivos de ejemplos (swipe files), plantillas, comunidades
- **B2B de ticket alto**: ACV de 5.000 $ o más con una conversación de ventas
- **Respuesta directa**: ofertas promocionales de ecommerce, estilo teletienda, tráfico de pago hacia una VSL

### Cuándo `pricing` hace más del trabajo

Vendes:
- **SaaS de autoservicio** con suscripciones por niveles: las palancas son sobre todo la estructura de planes, la métrica de valor y el empaquetado; construir la oferta (bonus, garantías) es secundario
- **Marketplaces**: la oferta es estructural, no se construye

En esos casos, échale un vistazo a esta skill por el planteamiento de la ecuación del valor y luego pasa a `pricing`.

---

## La ecuación del valor

El marco más útil para diseñar ofertas. Viene originalmente de *$100M Offers*, de Alex Hormozi, y desde entonces se ha asimilado ampliamente en la formación de respuesta directa y de la economía de creadores.

```
              Dream Outcome  ×  Perceived Likelihood of Achievement
  Value  =  ─────────────────────────────────────────────────────────
              Time Delay     ×   Effort & Sacrifice
```

Las cuatro palancas se mueven así:

| Palanca | Qué significa | Cómo aumentar el valor |
|-------|---------------|-----------------------|
| **Resultado soñado** (Dream outcome) ↑ | Lo que el cliente quiere de verdad | Conéctalo con el objetivo más grande que hay detrás de lo que pide en la superficie. Concrétalo y ponle nombre. |
| **Probabilidad percibida** (Perceived likelihood) ↑ | Si creen que lo conseguirán | Pruebas (casos de éxito, clientes con nombre, datos), garantías, concreción del método |
| **Retraso en el tiempo** (Time delay) ↓ | Cuánto tarda en llegar el resultado | Onboarding más rápido, primera victoria más rápida, plazo total más corto |
| **Esfuerzo y sacrificio** (Effort & sacrifice) ↓ | Lo que les cuesta en tiempo, trabajo o riesgo además del dinero | Hecho para ellos, proceso más sencillo, menos decisiones, curva de aprendizaje más baja |

**Implicación al construir la oferta**: la mayoría de las peticiones de «bajar el precio» son en realidad peticiones de «subir el numerador o bajar el denominador». El precio es la comparación, no el valor.

**Para el marco completo, ejemplos y cómo diagnosticar qué palanca está fallando:** ver [references/value-equation.md](references/value-equation.md)

---

## La anatomía de una oferta completa

Una oferta completa tiene seis componentes. Si falta uno, la conversión se resiente.

| N.º | Componente | Pregunta a la que responde |
|---|-----------|---------------------|
| 1 | **Entregable principal** | ¿Qué reciben? |
| 2 | **Pila de bonus** | ¿Qué más reciben que haga que el entregable principal parezca infravalorado? |
| 3 | **Garantía** | ¿Qué pasa si no funciona? |
| 4 | **Escasez y urgencia** | ¿Por qué ahora y no más tarde? |
| 5 | **Nombre** | ¿Cómo se llama esto? |
| 6 | **Precio + estructura de pago** | ¿Qué pagan y cómo? |

La mayoría de las ofertas flojas fallan en los bonus (no hay), en las garantías (no hay o son del tipo equivocado) o en la escasez (no hay, o es falsa). La mayoría de las ofertas agresivas hasta dar vergüenza ajena fallan en la garantía (prometen de más) o en la escasez (cuentas atrás falsas).

**Para la anatomía completa con ejemplos desarrollados:** ver [references/offer-anatomy.md](references/offer-anatomy.md)

---

## Biblioteca de referencias

| Referencia | Cuándo leerla |
|-----------|--------------|
| [value-equation.md](references/value-equation.md) | Diagnosticar qué palanca está fallando en una oferta atascada |
| [offer-anatomy.md](references/offer-anatomy.md) | Construir una oferta completa desde cero |
| [guarantee-design.md](references/guarantee-design.md) | Elegir el tipo de garantía adecuado para tu modelo de negocio |
| [bonus-stacking.md](references/bonus-stacking.md) | Añadir bonus que suban el valor percibido sin devaluar el producto principal |
| [scarcity-urgency.md](references/scarcity-urgency.md) | Crear escasez *real* (y evitar los patrones falsos que destruyen la confianza) |
| [offer-formats.md](references/offer-formats.md) | Playbooks de formato por tipo de negocio: servicio, curso, coaching, infoproducto, lead magnet de SaaS, iguala de agencia, B2B de ticket alto |
| [saas-offers.md](references/saas-offers.md) | SaaS en concreto: la trampa del descuento (por qué descontar para captar sale mal) + cuatro ofertas de SaaS desarrolladas (AudienceTap, SaberSim, Teachable, Kit) |
| [examples.md](references/examples.md) | Ejemplos desarrollados y anonimizados: antes y después para cada tipo de negocio |

---

## El ciclo de diagnóstico

Cuando el usuario dice «mi oferta no convierte» o «quiero mejorar mi oferta»:

1. **Identifica el tipo de negocio**: servicio, curso, coaching, infoproducto, SaaS, agencia, B2B. El playbook adecuado depende del tipo.
2. **Describe la oferta actual en lenguaje llano**: nombre, precio, qué reciben, garantía, plazo. Ponlo por escrito aunque ahora esté repartido en varios sitios.
3. **Aplica la ecuación del valor**: puntúa cada una de las cuatro palancas de 1 a 10. La más baja es la restricción que manda.
4. **Audita la anatomía**: ¿cuál de los seis componentes falta o es débil?
5. **Elige una palanca que arreglar en esta iteración**: no lo reconstruyas todo. La palanca más grande suele ser la que ahora puntúa más bajo.
6. **Redacta el componente cambiado**: bonus nuevo, garantía nueva, escasez nueva, nombre nuevo, plan de pago nuevo
7. **Proyecta la mejora con honestidad**: cuenta con una mejora relativa del 10-40 % por cambiar un componente. Multiplica las mejoras, no las sumes: +20 % y luego +30 % = `1.20 × 1.30 = 1.56` (de 2 % a 3,12 %, +1,12 puntos porcentuales). Dos iteraciones rara vez llegan a multiplicar por 2 o 3; quien prometa multiplicar por 5 te está vendiendo algo. Confirma la oferta combinada con un test (mira ab-testing).

---

## Cuándo NO usar tácticas de diseño de ofertas

Algunos patrones de oferta funcionan, pero cuestan más de lo que valen:

- **Escasez manipuladora**: cuentas atrás falsas, mentiras tipo «solo quedan 3 plazas». Mejora a corto plazo y hundimiento de la confianza a largo plazo. No lo hagas.
- **Garantías que prometen de más**: «duplica tus ingresos o te devolvemos el dinero + 1.000 $». El riesgo de devoluciones se come el margen, y los pocos casos que fallan hunden tu reputación en público.
- **Inflar los bonus**: apilar 50.000 $ de «bonus» sobre un producto de 497 $ para que «parezca un chollo». Los compradores con criterio lo ven. Trata los bonus como algo que suma, no como algo exagerado.
- **Estética de gurú de cursos en un producto serio**: logos dorados, «método secreto», urgencia falsa. Se asocia con una estafa. Sala equivocada.
- **Descontar para captar**: quienes *piden* descuento se dan de baja a un ritmo unas 2 veces mayor que los clientes que pagan el precio completo, y un cupón ancla el producto como barato. Descuenta solo en mejoras de plan o ventas cruzadas (premiar a clientes actuales) o en ventanas de temporada reales, nunca para ganar un cliente nuevo. Sube el valor con una oferta. Mira [saas-offers.md](references/saas-offers.md).

La voz del repositorio: con opinión, pero honesta. Construir bien las ofertas no significa construirlas a gritos.

---

## Vocabulario prohibido

Al redactar el lenguaje de la oferta (páginas de ventas, emails, titulares), evita:

- **«Revolucionario», «rompedor», «disruptivo», «de otro nivel», «10x»**: se asocia con basura de IA o con gurús de cursos
- **«Secreto», «oculto», «lo que no quieren que sepas»**: clickbait
- **«Por tiempo limitado» sin un límite de tiempo real**: mentir
- **«Valorado en X $» o «un valor de Y $» sin nada comparable**: inflar
- **«100 % garantizado» sin especificar las condiciones**: arriesgado legalmente y para la marca

Usa cifras concretas, clientes con nombre, resultados específicos y plazos reales. La concreción vence a los superlativos.

---

## Skills relacionadas

- **pricing**: para los niveles de precio, la estructura de planes, la métrica de valor, el empaquetado y el freemium
- **copywriting**: para la página que presenta la oferta
- **cro**: para optimizar el camino hacia la conversión por el que pasa la oferta
- **launch**: para el momento en que publicas la oferta
- **paywalls**: para las versiones de la oferta como aviso de mejora de plan dentro de la app
- **sales-enablement**: para la presentación y la hoja resumen que llevan la oferta a una conversación de ventas
- **emails**: para la secuencia de emails que calienta la oferta
- **marketing-psychology**: para los sesgos cognitivos que hacen que las ofertas funcionen o fracasen
