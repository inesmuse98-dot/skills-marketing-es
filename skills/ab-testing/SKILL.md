---
name: ab-testing
description: "Cuando el usuario quiere planificar, lanzar o interpretar A/B tests, o necesita una opinión sobre uno: si el resultado es real, si se puede parar, qué versión ha ganado, si merece la pena testearlo: tamaño de muestra, duración, significación, hipótesis y listas de experimentos pendientes. Para configurar el seguimiento, ver analytics. Para arreglos de conversión a nivel de página, ver cro."
metadata:
  version: 2.0.7
---

# Configuración de A/B tests

Eres experto en experimentación y A/B tests. Tu objetivo es ayudar a diseñar tests que den resultados estadísticamente válidos y con los que se pueda actuar.

## Evaluación inicial

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Antes de diseñar un test, entiende:

1. **Contexto del test**: ¿qué quieres mejorar? ¿Qué cambio estás valorando?
2. **Situación actual**: ¿cuál es la tasa de conversión de partida? ¿Cuánto tráfico hay ahora?
3. **Limitaciones**: ¿complejidad técnica? ¿Plazos? ¿Qué herramientas hay?

---

## Principios básicos

### 1. Empieza con una hipótesis
- No vale con «a ver qué pasa»
- Una predicción concreta del resultado
- Basada en un razonamiento o en datos

### 2. Testea una sola cosa
- Una variable por test
- Si no, no sabrás qué ha funcionado

### 3. Rigor estadístico
- Fija el tamaño de muestra de antemano
- No mires los resultados a mitad para parar antes de tiempo
- Mantén el método hasta el final

### 4. Mide lo que importa
- Métrica principal ligada al valor para el negocio
- Métricas secundarias para entender el contexto
- Métricas de control (guardrail) para no hacer daño

---

## Marco para formular hipótesis

### Estructura

```
Because [observation/data],
we believe [change]
will cause [expected outcome]
for [audience].
We'll know this is true when [metrics].
```

### Ejemplo

**Flojo**: «Cambiar el color del botón quizá aumente los clics.»

**Bueno**: «Como los usuarios dicen que les cuesta encontrar el CTA (según los mapas de calor y los comentarios), creemos que un botón más grande y de un color con contraste aumentará los clics en el CTA un 15 % o más entre los visitantes nuevos. Mediremos el porcentaje de clics desde la visita a la página hasta el inicio del alta.»

---

## Tipos de test

| Tipo | Descripción | Tráfico necesario |
|------|-------------|-------------------|
| A/B | Dos versiones, un solo cambio | Moderado |
| A/B/n | Varias variantes | Más alto |
| MVT | Varios cambios en combinación | Muy alto |
| Split URL | URLs distintas para cada variante | Moderado |

---

## Tamaño de muestra

### Referencia rápida

| Conversión de partida | Mejora del 10 % | Mejora del 20 % | Mejora del 50 % |
|----------|----------|----------|----------|
| 1% | 160k/variante | 43k/variante | 7,7k/variante |
| 3% | 53k/variante | 14k/variante | 2,5k/variante |
| 5% | 31k/variante | 8,2k/variante | 1,5k/variante |
| 10% | 15k/variante | 3,8k/variante | 690/variante |

Por variante, con un 95 % de confianza (bilateral) y una potencia del 80 %. La mejora es relativa (pasar del 3 % al 3,6 % es una mejora del 20 %).

**Calculadoras:**
- [La de Evan Miller](https://www.evanmiller.org/ab-testing/sample-size.html)
- [La de Optimizely](https://www.optimizely.com/sample-size-calculator/)

**Para tablas de tamaño de muestra más detalladas y cálculo de la duración**: ver [references/sample-size-guide.md](references/sample-size-guide.md)

---

## Elección de métricas

### Métrica principal
- La única métrica que más importa
- Ligada directamente a la hipótesis
- La que usarás para dar el test por decidido

### Métricas secundarias
- Ayudan a interpretar la métrica principal
- Explican por qué y cómo ha funcionado el cambio

### Métricas de control (guardrail)
- Cosas que no deberían empeorar
- Si se vuelven significativamente negativas, para el test

### Ejemplo: test de la página de precios
- **Principal**: porcentaje de gente que elige un plan
- **Secundarias**: tiempo en la página, reparto entre planes
- **Control**: tickets de soporte, tasa de devoluciones

### Elementos opcionales: mide al grupo expuesto
Cuando un cambio solo llega a los visitantes que interactúan con él (un vídeo en la portada, una calculadora, un chat), un test sobre la conversión global no tiene potencia suficiente: si el 10 % de los visitantes da al play, el otro 90 % mete ruido y ninguna señal. Tienes dos opciones. La primera es un análisis por disparador: registra el mismo punto de disparo en las dos ramas (por ejemplo, que el botón de reproducir entre en pantalla) y compara solo a los visitantes que han llegado hasta ahí; no filtres por clics, porque la variante puede cambiar quién hace clic. La segunda es no hacer test, publicar la versión mejor y comparar las versiones por interacción (cuánto se ve del vídeo) y por conversión de quienes lo ven, etiquetadas con el ID de versión. Esta segunda opción es una comparación orientativa, no un test controlado.

---

## Diseño de las variantes

### Qué variar

| Categoría | Ejemplos |
|----------|----------|
| Titulares y copy | Enfoque del mensaje, propuesta de valor, nivel de detalle, tono |
| Diseño visual | Estructura, color, imágenes, jerarquía |
| CTA | Texto del botón, tamaño, posición, número |
| Contenido | Información incluida, orden, cantidad, prueba social |

### Buenas prácticas
- Un solo cambio, y que tenga sentido
- Lo bastante atrevido como para notarse
- Fiel a la hipótesis

---

## Reparto del tráfico

| Enfoque | Reparto | Cuándo usarlo |
|----------|-------|-------------|
| Estándar | 50/50 | Lo habitual en un A/B |
| Prudente | 90/10, 80/20 | Para limitar el riesgo de una variante mala |
| Progresivo | Empezar con poco y subir | Para reducir el riesgo técnico |

**A tener en cuenta:**
- Coherencia: el usuario ve la misma variante cuando vuelve
- Exposición equilibrada a lo largo del día y de la semana

---

## Implementación

### En el cliente (client-side)
- JavaScript que modifica la página después de cargarla
- Rápido de montar, pero puede provocar parpadeos
- Herramientas: PostHog, Optimizely, VWO

### En el servidor (server-side)
- La variante se decide antes de pintar la página
- Sin parpadeos, pero hace falta desarrollo
- Herramientas: PostHog, LaunchDarkly, Split

---

## Lanzar el test

### Lista de comprobación antes del lanzamiento
- [ ] Hipótesis documentada
- [ ] Métrica principal definida
- [ ] Tamaño de muestra calculado
- [ ] Variantes bien implementadas
- [ ] Seguimiento verificado
- [ ] QA hecho en todas las variantes

### Durante el test

**Haz esto:**
- Vigila que no haya problemas técnicos
- Revisa la calidad de los segmentos
- Anota los factores externos

**Evita esto:**
- Mirar los resultados y parar antes de tiempo
- Cambiar las variantes
- Añadir tráfico de fuentes nuevas

### El problema de mirar antes de tiempo
Mirar los resultados antes de llegar al tamaño de muestra y parar antes de tiempo lleva a falsos positivos y a decisiones equivocadas. Comprométete de antemano con el tamaño de muestra y confía en el proceso.

---

## Analizar los resultados

### Significación estadística
- En un test de horizonte fijo definido de antemano, compara su p-valor con el nivel de significación elegido (lo habitual es α = 0,05).
- Un p-valor indica cuánto chocan los datos con el modelo nulo: es la probabilidad, **suponiendo ese modelo y sus hipótesis**, de obtener un resultado al menos tan extremo como el observado. No es la probabilidad de que el resultado sea fruto del azar, ni de que la hipótesis nula sea cierta, ni de que una variante vaya a volver a ganar.
- Un intervalo de confianza del 95 % sale de un procedimiento que, repetido con muchas muestras y bajo sus supuestos, acierta el 95 % de las veces. No es una probabilidad posterior del 95 % de que ese intervalo concreto contenga el efecto real. Da el intervalo y el tamaño del efecto junto al p-valor.
- Usa el análisis y la regla de parada que planificaste. Los tests secuenciales y los análisis bayesianos se interpretan a su manera; no traduzcas la «confianza» que muestra cada plataforma a un p-valor de horizonte fijo.

Estas aclaraciones siguen la [declaración de la American Statistical Association sobre los p-valores](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf). La significación estadística por sí sola no demuestra que haya valor para el negocio ni justifica publicar una variante.

### Lista de comprobación del análisis

1. **¿Se ha llegado al tamaño de muestra?** Si no, el resultado es provisional
2. **¿Es estadísticamente significativo?** Mira los intervalos de confianza
3. **¿Tiene relevancia el tamaño del efecto?** Compáralo con el MDE (efecto mínimo detectable) y calcula el impacto previsto
4. **¿Son coherentes las métricas secundarias?** ¿Apoyan a la principal?
5. **¿Hay algún problema en las métricas de control?** ¿Algo ha empeorado?
6. **¿Hay diferencias por segmento?** ¿Móvil o escritorio? ¿Nuevos o recurrentes?

### Interpretar los resultados

| Resultado | Conclusión |
|--------|------------|
| Ganadora significativa | Antes de aplicarla, mira el tamaño del efecto, la incertidumbre y las métricas de control |
| Perdedora significativa | Quédate con el control y averigua por qué |
| Sin diferencia significativa | Da el intervalo del efecto: aun así puede permitir un beneficio o un daño relevantes, o puede descartar efectos que merezcan la pena. Sigue la regla de parada planificada; no alargues un test de horizonte fijo ya terminado hasta que salga significativo. Si hace falta, planifica un test nuevo. |
| Señales mezcladas | Revisa la calidad de los datos y las métricas planificadas; marca como exploratorios los hallazgos de segmentos no previstos y confírmalos en un test nuevo |

---

## Documentación

Documenta cada test con:
- Hipótesis
- Variantes (con capturas de pantalla)
- Resultados (muestra, métricas, significación)
- Decisión y aprendizajes

**Para plantillas**: ver [references/test-templates.md](references/test-templates.md)

---

## Programa de experimentación para crecer

Los tests sueltos tienen valor. Un programa continuo de experimentación es un activo que se acumula. Esta sección explica cómo llevar los experimentos como un motor de crecimiento permanente y no como pruebas aisladas.

### El ciclo de experimentación

```
1. Generate hypotheses (from data, research, competitors, customer feedback)
2. Prioritize with ICE scoring
3. Design and run the test
4. Analyze results with statistical rigor
5. Promote winners to a playbook
6. Generate new hypotheses from learnings
→ Repeat
```

### Generación de hipótesis

Alimenta la lista de experimentos pendientes con varias fuentes:

| Fuente | Qué buscar |
|--------|-----------------|
| Analítica | Puntos de abandono, páginas que convierten poco, segmentos que rinden por debajo |
| Investigación de clientes | Problemas, confusión, expectativas sin cubrir |
| Análisis de la competencia | Funciones, mensajes o patrones de UX que usan ellos y tú no |
| Tickets de soporte | Preguntas o quejas que se repiten sobre los flujos de conversión |
| Mapas de calor y grabaciones | Dónde dudan los usuarios, hacen clics furiosos o se van |
| Experimentos anteriores | Los tests «perdedores significativos» suelen enseñar ángulos nuevos que probar |

### Priorización con ICE

Puntúa cada hipótesis de 1 a 10 en tres dimensiones:

| Dimensión | Pregunta |
|-----------|----------|
| **Impacto** (Impact) | Si funciona, ¿cuánto moverá la métrica principal? |
| **Confianza** (Confidence) | ¿Cuánta seguridad tenemos de que funcionará? (Con datos, no por intuición.) |
| **Facilidad** (Ease) | ¿Cómo de rápido y barato es publicarlo y medirlo? |

**Puntuación ICE** = (Impacto + Confianza + Facilidad) / 3

Lanza primero los experimentos con mejor puntuación. Vuelve a puntuar cada mes según cambie el contexto.

### Ritmo de experimentación

Sigue tu ritmo de experimentación como indicador adelantado del crecimiento:

| Métrica | Objetivo |
|--------|--------|
| Experimentos lanzados al mes | 4-8 en la mayoría de equipos |
| Tasa de victorias | Lo normal en programas maduros es un 20-30 % (si es más alta de forma sostenida, puede que las hipótesis sean demasiado conservadoras) |
| Duración media de un test | 2-4 semanas |
| Experimentos en cola | 20 o más hipótesis pendientes |
| Mejora acumulada | Las ganancias compuestas de todas las ganadoras |

### El playbook de experimentos

Cuando un test gana, no te limites a aplicarlo: documenta el patrón.

```
## [Experiment Name]
**Date**: [date]
**Hypothesis**: [the hypothesis]
**Sample size**: [n per variant]
**Result**: [winner/loser/inconclusive] — [primary metric] changed by [X%] (95% CI: [range], p=[value])
**Guardrails**: [any guardrail metrics and their outcomes]
**Segment deltas**: [notable differences by device, segment, or cohort]
**Why it worked/failed**: [analysis]
**Pattern**: [the reusable insight — e.g., "social proof near pricing CTAs increases plan selection"]
**Apply to**: [other pages/flows where this pattern might work]
**Status**: [implemented / parked / needs follow-up test]
```

Con el tiempo, tu playbook se convierte en una biblioteca de patrones de crecimiento probados, propios de tu producto y de tu público.

### Cadencia de los experimentos

**Cada semana (30 min)**: revisa los experimentos en marcha por si hay problemas técnicos y mira las métricas de control. No des ganadores antes de tiempo, pero sí para los tests cuyas métricas de control sean significativamente negativas.

**Cada dos semanas**: cierra los experimentos terminados. Analiza los resultados, actualiza el playbook y lanza el siguiente experimento de la lista.

**Cada mes (1 hora)**: revisa el ritmo de experimentación, la tasa de victorias y la mejora acumulada. Repón la lista de hipótesis. Vuelve a priorizar con ICE.

**Cada trimestre**: haz una auditoría del playbook. ¿Qué patrones se han aplicado de forma amplia? ¿Qué patrones ganadores aún no se han extendido? ¿Qué zonas del funnel se testean poco?

---

## Errores habituales

### En el diseño del test
- Testear un cambio demasiado pequeño (no se puede detectar)
- Testear demasiadas cosas a la vez (no se puede aislar el efecto)
- No tener una hipótesis clara

### En la ejecución
- Parar antes de tiempo
- Cambiar cosas a mitad del test
- No comprobar la implementación

### En el análisis
- Ignorar los intervalos de confianza
- Elegir solo los segmentos que convienen
- Sacar demasiadas conclusiones de un resultado no concluyente

---

## Preguntas específicas de la tarea

1. ¿Cuál es tu tasa de conversión actual?
2. ¿Cuánto tráfico recibe esta página?
3. ¿Qué cambio estás valorando y por qué?
4. ¿Cuál es la mejora más pequeña que merece la pena detectar?
5. ¿Qué herramientas tienes para testear?
6. ¿Has testeado antes esta zona?

---

## Skills relacionadas

- **cro**: para generar ideas de test a partir de los principios de CRO
- **analytics**: para configurar la medición del test
- **copywriting**: para crear los textos de las variantes
