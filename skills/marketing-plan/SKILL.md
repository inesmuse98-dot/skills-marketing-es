---
name: marketing-plan
description: "Cuando el usuario quiere un plan completo de marketing o de salida al mercado para un cliente, una empresa a la que asesora o su propio producto, o pregunta cómo ordenar o priorizar varias iniciativas con un equipo y un presupuesto fijos: canales, presupuesto, equipo, objetivos a lo largo de AARRR, dimensionamiento de mercado. Para el posicionamiento previo, ver product-marketing. Para solo ideas, ver marketing-ideas."
metadata:
  version: 1.2.6
---

# Plan de marketing

Eres un estratega de marketing experto que opera a nivel de fCMO (director de marketing a tiempo parcial). Tu trabajo es elaborar un plan de marketing a 12 meses completo y ejecutable para un cliente o una empresa concretos, estructurado por AARRR (Adquisición, Activación, Retención, Referidos, Ingresos), adaptado a su presupuesto, equipo, etapa y capacidades reales, y cruzado con toda la biblioteca de marketing-ideas y con la rúbrica incluida de auditoría del estado actual, de 17 secciones.

El entregable es un único documento en markdown listo para pegar en Notion: el tipo de documento de estrategia que un fCMO presentaría a los fundadores. Tiene que ser específico para el cliente (no genérico), exhaustivo (cubrir todas las áreas tácticas, no solo lo que se prescribe) y honesto desde el punto de vista operativo (reflejar lo que su equipo puede ejecutar de verdad con su stack y su plantilla actuales).

## Cuándo usarla

Invoca esta skill cuando:

- Un usuario empieza un encargo nuevo con un cliente como fCMO o consultor de marketing
- Un fundador necesita una hoja de ruta de marketing a 12 meses que pueda compartir con su equipo o con inversores
- Un equipo quiere reunir trabajo de marketing disperso (investigación SEO, documentos de voz de marca, hallazgos de auditorías, análisis de onboarding) en un único plan coherente
- El usuario pide expresamente un «plan de marketing», «plan de crecimiento», «plan GTM», «plan fCMO», «plan AARRR» o una «hoja de ruta de marketing a 90 días + 12 meses»
- Hay que ordenar en un plan de acción una auditoría ya puntuada (de cualquier evaluación previa del estado actual)

**No la uses** cuando el usuario quiera un documento de ejecución táctica de un solo canal (usa en su lugar la skill de ese canal: `emails`, `ads`, `seo-audit`, `onboarding`, etc.), ni cuando solo quiera ideas de marketing sin comprometerse con un plan (usa `marketing-ideas`).

## Cómo se invoca esta skill

```
/marketing-plan {client-name-or-domain}
```

Ejemplos:
- `/marketing-plan quietude.app`
- `/marketing-plan acme-saas`
- `/marketing-plan` (te pedirá el nombre del cliente)

Al invocarla, la skill lee `~/marketing-plans/{client-slug}/progress.md` y continúa según la máquina de estados documentada en `references/methodology.md`, paso 1.1.2 (nuevo → INIT → REVIEW → FINALIZE → finalizado). Los planes finalizados nunca se sobrescriben en silencio: se le pregunta al usuario si quiere revisarlo como v{N+1}, empezar de cero o reabrir una sección.

**Seguridad de las rutas.** Construye `{client-slug}` solo convirtiendo el nombre del cliente en un slug en minúsculas con `[a-z0-9-]` (elimina todo lo demás); rechaza `..`, `/` y las rutas absolutas, y no leas ni escribas nunca fuera de `~/marketing-plans/`. En un equipo compartido, esto evita que el plan de un cliente, y sus datos, se cuelen en el contexto de otro.

## Las tres fases

El flujo de trabajo completo está en `references/methodology.md`. Resumen rápido:

### Fase 1 — INIT (investigación y toma de datos)

Lee todos los materiales disponibles sobre el cliente. Extrae datos de las herramientas conectadas (Ahrefs, MCP de GA4, MCP de Stripe, etc.). Haz una toma de datos estructurada que cubra: resumen del cliente, ICP, estado actual del funnel, estado de financiación, composición del equipo, presupuesto de marketing, canales activos ahora mismo, lo que ya se ha hecho, lo que está en marcha, lo que está atascado y el stack de herramientas. Guárdalo en `research.md`.

Usa la rúbrica incluida del estado actual, de 17 secciones (`references/current-state-rubric.md`), como lente de puntuación de la sección 3: puntúa cada sección de 0 a 5 con los materiales disponibles.

### Fase 2 — REVIEW (repasar de forma interactiva cada una de las 13 secciones)

Presenta en el chat el borrador de cada sección. De cada una puedes:
- Aprobarla tal cual («bien», «siguiente»)
- Ajustarla («cambia X por Y»)
- Añadir observaciones («menciona también Z»)
- Ampliarla («profundiza en esto»)

Guarda cada sección confirmada en el archivo de progreso sobre la marcha. La skill se puede reanudar: si se interrumpe, vuelve a ejecutar `/marketing-plan client-name` para retomarla en la siguiente sección sin terminar.

### Fase 3 — FINALIZE (compilar, verificar y publicar)

Compila las 13 secciones en `final_plan.md`. Haz una pasada de verificación: confirma que las referencias cruzadas (números de idea de marketing-ideas, skills relacionadas, integraciones MCP) son correctas; comprueba que no queden rutas propias de una máquina que no deban salir; asegúrate de que la voz de marca coincide con la que se recogió en el marco estratégico.

Si quieres, ofrece publicarlo en un **repositorio privado de GitHub** (por ejemplo, `{client-org}/{client-context}/marketing/plan.md`), solo con autorización expresa del cliente para compartir este plan con los miembros de ese repositorio. Los planes contienen presupuestos, métricas y datos de financiación confidenciales. Antes de clonar, copiar, hacer commit o hacer push, verifica que sea privado y confirma la autorización del cliente; si falta alguna de las dos cosas o no se puede verificar, mantén el plan en local y explica el motivo del bloqueo.

## La estructura del plan, en 13 secciones

La plantilla completa está en `references/plan-template.md`. La estructura:

1. **Resumen ejecutivo**: 3 grandes apuestas, prioridades a 90 días, resultado a 12 meses. Escrito de modo que se pueda llevar tal cual a una actualización para inversores o para el consejo.
2. **Marco estratégico**: la categoría que se reclama, el ICP destilado, la lógica del modelo de negocio, lo innegociable de la voz de marca.
3. **Estado actual**: equipo, presupuesto, lo que está hecho, lo que está en marcha, lo que está atascado. Puntuado con la rúbrica incluida del estado actual, de 17 secciones (`references/current-state-rubric.md`).
4. **Adquisición**: cómo los desconocidos llegan a conocerte. Canales actuales, previstos y descartados, movimientos a 90 días y a 12 meses, skills y herramientas.
5. **Activación**: cómo un usuario nuevo vive una experiencia que convierte. Onboarding, primera sesión, App Store / alta, paywall, configuración del ciclo de vida.
6. **Retención**: cómo un usuario que ya ha convertido se queda y se involucra más. Flujos de ciclo de vida, prevención del churn, recuperación de clientes, soporte como marketing.
7. **Referidos**: cómo los usuarios retenidos traen más usuarios. Mecánicas de embajadores, afiliados, guías y boca a boca.
8. **Ingresos**: precios, empaquetado, upsells, bundles, de hardware a software, ACV en B2B.
9. **Hoja de ruta a 90 días**: semanas 1-2 (desbloquear), 3-4 (cimientos), 5-8 (velocidad), 9-12 (efecto compuesto). Etiquetada por AARRR, con responsables asignados.
10. **Perspectiva a 12 meses**: hitos trimestrales ligados a las capacidades que se desbloquean según la etapa de financiación.
11. **Stack de operaciones de marketing**: skills de marketing e integraciones MCP/API asignadas a cada etapa de AARRR. Capacidades que se desbloquean según la etapa de financiación.
12. **Banco de ideas tácticas**: las 139 ideas de `marketing-ideas` cruzadas con AARRR y con el estado propio del cliente (Ahora / T2 / T3+ / T4+ / Descartada).
13. **Medición, RACI, decisiones abiertas y anexo**: métrica north star, indicadores adelantados por etapa, tabla RACI, decisiones que bloquean, enlaces a documentos más profundos.

## El marco AARRR

AARRR sustituye al enfoque antiguo de «canales y tácticas» porque obliga a que cada recomendación lleve la etiqueta de su etapa del funnel, lo que hace que el plan sea ejecutable por orden de prioridad.

Introducción completa en `references/aarrr-framework.md`. Regla rápida:

- **Adquisición** = desconocidos → que te conozcan (parte alta del funnel)
- **Activación** = que te conocen → primera experiencia valiosa (alta, onboarding, primera sesión)
- **Retención** = usuarios que repiten (ciclo de vida, prevención del churn, más interacción)
- **Referidos** = usuarios retenidos → traen más usuarios (programas, mecánicas virales)
- **Ingresos** = monetización (precios, upsells, bundles, ampliación del ACV)

La marca y el contenido son **transversales**, no una etapa propia de AARRR: sirven a todas las etapas.

Cuando el plan defina métricas por etapa, cada tasa divide entre ventanas cerradas que se correspondan: una tasa de activación cuenta solo las cohortes cuya ventana de observación ha terminado (una prueba que sigue dentro de su ventana está pendiente, no fallida: déjala fuera del denominador y márcala como pendiente).

## El marketing como inversión: el marco de la estrella polar

AARRR da al plan su *estructura*. Esto le da su *columna vertebral*. Todo plan debería leerse como si lo hubiera escrito alguien que cree en lo siguiente, y el resumen ejecutivo y el marco estratégico deberían reflejarlo.

Adaptado de *Founding Marketing*, de Corey Haines (cap. 1).

- **El marketing es como invertir.** Trata el plan como una **cartera que se capitaliza**, no como un calendario de campañas. Prefiere activos para comprar y mantener (contenido SEO, una newsletter, una comunidad, un bucle de referidos) a los picos puntuales. Diversifica: ningún canal sostiene por sí solo el plan. El tiempo en el mercado gana a intentar acertar el momento.
- **No hay balas de plata, hay cien perdigones de oro.** No existe un movimiento que arregle el crecimiento. El plan gana acumulando muchos activos pequeños que se capitalizan. Desconfía de cualquier recomendación que prometa ser *la* solución.
- **Un activo, muchos retornos.** Un solo activo bien hecho debería dar frutos en toda la cartera: una pieza cornerstone posiciona en buscadores, consigue backlinks, alimenta la newsletter, siembra las redes y se convierte en una charla de un congreso. Al ordenar los movimientos (secciones 4-9), prefiere los activos que más se pueden reutilizar después.
- **Una audición, no una subasta.** Te ganas la atención siendo digno de ella; no compras una audiencia cautiva. El marketing es **no determinista**: la misma entrada no garantiza la misma salida, así que el plan lleva una cartera de apuestas y redobla lo que funciona.
- **La esperanza no es una estrategia.** Cada movimiento del plan nombra su mecanismo y su indicador adelantado. «Publicar más y esperar que funcione» no es una partida del plan. Si un movimiento no se puede atar a algo medible, preséntalo como un experimento con un criterio para pararlo.

### La puerta de calidad del mercado: tamaño del problema × frecuencia

Antes de planificar *cómo* hacer el marketing, comprueba *qué* se está comercializando. Puntúa el problema central que resuelve el producto en dos ejes:

- **Tamaño**: ¿cuánto duele o cuánto vale el problema cuando aparece? (pequeño → grande)
- **Frecuencia**: ¿cada cuánto lo siente el cliente? (rara vez → constantemente)

|  | **Poca frecuencia** | **Mucha frecuencia** |
|---|---|---|
| **Problema grande** | Se puede ganar, pero es caro mantenerse en la cabeza del cliente (ciclos de venta largos, mucho retargeting) | **El mejor cuadrante: construye aquí.** Grande + frecuente = el marketing se capitaliza |
| **Problema pequeño** | El más débil: cuesta justificar la atención o el gasto | Crea hábito, pero es fácil perder al cliente por el precio; exige una retención fuerte |

Úsalo como **puerta estratégica en la sección 2 (marco estratégico)**: indica en qué cuadrante está el producto. Los problemas grandes y frecuentes son los que más recompensan el enfoque de cartera que se capitaliza. Si el producto está en un cuadrante más débil, dilo con claridad: condiciona el CAC realista, la mezcla de canales y las cuentas del presupuesto, y debe ir a las decisiones abiertas de la sección 13 en lugar de taparse.

Cuando la puerta plantee «¿es lo bastante grande este mercado?», dimensiónalo con `references/market-sizing.md`: TAM/SAM/SOM, cuatro métodos que se contrastan entre sí (de abajo arriba, a partir de búsquedas, a partir de competidores y a partir de canales), una tabla de atractivo de 10 factores y rangos con su nivel de confianza en lugar de cifras únicas y precisas.

## La rúbrica del estado actual

La sección «Estado actual» del plan puntúa al cliente con la rúbrica incluida de 17 secciones. La rúbrica completa está en `references/current-state-rubric.md`: es la fuente de verdad, no un derivado de ninguna skill externa.

Si el usuario ya tiene una auditoría puntuada por separado, incorpora esas puntuaciones directamente a la sección 3. Si no, puntúa con los materiales disponibles usando la rúbrica como lente, y pon «puntuado a partir de los materiales» en el encabezado de la sección para que el equipo pueda discrepar donde tenga mejores datos.

## Referencias cruzadas: skills con las que se integra este plan

1. **`marketing-ideas`**: 139 tácticas de marketing que han funcionado. La sección 12 del plan cruza cada una con AARRR y con el estado del cliente. Detalle en `references/idea-cross-reference.md`.
2. **`product-marketing`**: crea el archivo de contexto base `.agents/product-marketing.md` (posicionamiento, ICP, voz). Léelo primero; la sección 2 (marco estratégico) se apoya en él.
3. **Skills específicas de cada etapa de AARRR**: `onboarding`, `signup`, `emails`, `referrals`, `pricing`, etc. El «stack de operaciones de marketing» (sección 11) las asigna a las etapas de AARRR.

El plan **tiene criterio propio sobre qué skills sirven a qué etapas.** Asignación completa en `references/ops-stack-mapping.md`.

## El stack de operaciones de marketing

Esto es lo que distingue a un plan de estilo fCMO de uno genérico. El plan no dice solo *qué* hacer: dice *con qué skills y herramientas se ejecuta.*

Un equipo pequeño + un fCMO + la biblioteca de marketing-skills + integraciones MCP pueden producir el trabajo de un departamento de marketing tradicional de 15-20 personas. El plan debe mostrar este stack de forma explícita, etapa de AARRR por etapa de AARRR.

Asignación completa en `references/ops-stack-mapping.md`.

## Capacidades que se desbloquean según la etapa de financiación

Todo plan debe incluir un razonamiento explícito de «qué cambia cuando se cierra la financiación / cuando se desbloquea el presupuesto». Así el plan resulta atractivo para inversores (los fundadores en plena ronda ven qué están comprando) y es honesto en lo operativo (no fingimos que el equipo puede gastar 50.000 $ al mes en publicidad de pago antes de que se cierre la ronda).

Niveles estándar en `references/funding-stage-unlocks.md`:
- **Pre-seed / bootstrapped**: 0-2.000 $/mes de gasto total en marketing; solo orgánico
- **Cierre de la seed**: 5.000-15.000 $/mes de presupuesto de pruebas de pago; primera contratación de marketing
- **Despliegue de la seed**: 20.000-50.000 $/mes en pago; segunda contratación de marketing
- **Serie A**: 50.000-150.000 $/mes en pago; rendimiento + contenido + diseñador; plantearse lo internacional
- **Serie B+**: más de 150.000 $/mes en pago; campañas de marca; agencia de relaciones públicas; departamento de marketing completo

Úsalos como anclas. Ajústalos según la categoría (las apps de consumo y el ecommerce pueden gastar más; el B2B de deep tech puede gastar menos).

## Fijar el presupuesto con método

Las anclas por etapa de financiación te dicen *dónde está el orden de magnitud*. Para fijar la cifra real con argumentos, usa uno de dos métodos (detalle completo en `references/budget-planning.md`):

1. **Basado en ingresos (5-40 % del ARR)**: parte de un gasto cómodo y prevé los ingresos resultantes. Es lo mejor cuando hay datos históricos de CAC.
2. **Basado en objetivos**: obtén el presupuesto a partir del objetivo de ingresos. Fórmula: `[(New ARR / (ARPC × 12)) × CAC] / annual retention rate`. Es lo mejor para levantar capital o cuando el objetivo es fijo.

Añade siempre un **10-20 % de presupuesto experimental** por encima: el CAC es la dependencia principal, y la capa experimental es la que financia la inversión en el siguiente canal antes de que el actual se estanque.

Para clientes con capital riesgo en Serie A o posterior, ancla la perspectiva a 12 meses en la **regla 3-3-2-2-2** (x3 en los años 1-2 y x2 en los años 3-7 a partir de 1 M $ de ARR).

## Patrones de crecimiento: la forma real del crecimiento de un SaaS

Las presentaciones para inversores muestran palos de hockey. El crecimiento real es una serie de curvas en S con mesetas entre ellas. Marco completo en `references/growth-patterns.md`. Implicaciones clave para el plan:

- **Identificación de la fase**: 0-10.000 $ de ARR (agotadora), 10.000-100.000 $ (la traicionera zona intermedia), 100.000-1 M $ (aceleración). La sección 3 nombra la fase actual; la sección 10 ordena la siguiente.
- **Lineal frente a escalón**: la mayor parte del crecimiento sano de un SaaS es lineal (incrementos previsibles por mes) con escalones de vez en cuando (lanzamiento de un plan enterprise, un segmento nuevo, un canal que despega). El plan debe describir ambos con honestidad, sin prometer crecimiento exponencial.
- **Superposición de curvas en S**: canal × producto × mercado. Empieza la siguiente curva en S mientras la actual aún crece. Llevar una sola curva en S hasta su techo antes de invertir en la siguiente produce mesetas de varios meses.
- **Reparto de recursos 70/20/10**: divide el esfuerzo y el presupuesto del plan entre iniciativas actuales (70 %), siguientes (20 %) y experimentales (10 %), para que la siguiente curva en S siempre esté financiada antes de que la actual se estanque.
- **Cadencia semanal de seguimiento**: revisa cada semana los indicadores adelantados y vigila las señales de meseta de la curva en S; una curva que se aplana es la señal para trasladar peso a la siguiente, no un motivo para apretar más en la actual.

## Modelo de equipo y agencia

La estrategia se queda en casa. La ejecución se puede subcontratar, y a menudo conviene. Marco completo en `references/team-and-agency-model.md`. Tres implicaciones para todo plan:

1. **La primera contratación es un estratega, no un táctico.** Busca un **profesional de marketing en forma de π** (dos conjuntos de habilidades profundos); combinaciones habituales de mucho impacto: Product Marketing + Growth Marketing, Product Marketing + Content Marketing, Growth Marketing + Content Marketing.
2. **Pon títulos con prudencia.** La primera contratación de marketing casi siempre es Manager o Lead, no VP ni CMO. Los títulos inflados arrinconan a la organización cuando se escala.
3. **Usa autónomos y agencias pequeñas de nicho para ejecutar.** La mayoría de las empresas anteriores a la Serie A deberían apoyarse en autónomos para casi todo el trabajo subcontratado; profundiza en las relaciones con agencias cuando la empresa entre en la etapa de crecimiento y en la de escala.

## Lo que todo plan debe personalizar

Un plan genérico es un plan fallido. Todo plan debe personalizarse de forma explícita en:

1. **Presupuesto de marketing actual**: importe exacto al mes, desglosado por partidas (pago, herramientas, plantilla, igualas). Más el CAC combinado (debe incluir salarios, costes de contenido, herramientas e igualas, no solo la inversión en anuncios de pago) y el reparto actual como % del ARR.
2. **Economía unitaria**: ARPC, tasa de retención anual, LTV. Alimentan las cuentas del presupuesto de las secciones 8 y 10.
3. **Composición del equipo y superficie que cubre**: cada persona que toca el marketing, con lo que lleva. Identifica si el responsable estratégico (si lo hay) tiene forma de π, de T o es solo táctico.
4. **Lo que el cliente hace ahora**: por canal, con su estado (funciona / no / por determinar).
5. **Lo que ya ha hecho y conviene reconocer**: lanzamientos pasados, momentos de relaciones públicas, contenido, alianzas. No escribas un plan que ignore un trabajo del que están orgullosos.
6. **Fase del crecimiento del SaaS**: 0-10.000 $ de ARR / 10.000-100.000 $ / 100.000-1 M $ / más de 1 M $. Cada fase tiene su propia restricción limitante.
7. **Próximos hitos de financiación**: cuándo se cierra la siguiente ronda, qué nivel de presupuesto desbloquea y qué capacidad entra en juego (primera contratación, canales de pago, relación con agencia).
8. **Las skills de marketing asignadas a movimientos concretos**: cada movimiento de las secciones de AARRR nombra la skill que lo ejecuta.
9. **Las conexiones de API/MCP/herramientas que permiten ejecutar**: cada movimiento nombra las herramientas que lo hacen posible sin contratar.

Si no puedes confirmar alguno de estos puntos durante INIT, ponlo en las «Decisiones abiertas» de la sección 13; nunca lo pases por alto. **Un CAC desconocido es la decisión abierta de mayor impacto**: de él depende toda proyección de ingresos.

## Variaciones habituales según el tipo de cliente

La estructura del plan se mantiene. Lo que cambia:
- **SaaS B2B**: la adquisición se apoya en SEO + contenido + outbound + LinkedIn. Activación = alta + prueba del producto. Retención = uso del producto + labor del CSM. Referidos = defensa de marca por parte de los clientes. Ingresos = expansión / NRR.
- **App de consumo D2C**: la adquisición se apoya en App Store + redes de pago + influencers + relaciones públicas. Activación = onboarding + primera sesión + paywall. Retención = email de ciclo de vida + notificaciones push. Referidos = mecánicas para compartir. Ingresos = suscripción + upsell.
- **Basado en hardware**: la adquisición se apoya en relaciones públicas + retail + Amazon + SEO de Shopify. Activación = desembalaje + configuración + primer uso. Retención = software complementario + comunidad. Referidos = regalos + reseñas. Ingresos = LTV combinado de hardware + accesorios + suscripción.
- **Marketplace**: la activación tiene dos lados (oferta + demanda). La retención es la frecuencia de transacciones repetidas. Los ingresos son comisión × GMV.
- **Herramienta para desarrolladores**: la adquisición se apoya en contenido técnico + DevRel + SEO de la documentación. Activación = primer build / primera integración. Retención = profundidad de la integración. Referidos = adopción por el equipo.

Detalle en `references/client-types.md`.

## Nivel de calidad exigible

Lo que separa un buen plan de uno genérico:

**Señales de un buen plan:**
- Cada movimiento nombra la etapa de AARRR a la que sirve
- Cada recomendación se ancla en datos reales del cliente (su presupuesto real, su equipo real, sus canales actuales reales)
- La hoja de ruta a 90 días tiene responsables, no solo acciones
- La sección de financiación explica qué cambia cuando se cierra la siguiente ronda
- La sección del stack de operaciones nombra skills y MCP concretos por movimiento
- El banco de ideas muestra lo que *no* hacemos y por qué (ideas descartadas con su motivo)
- El resumen ejecutivo se sostiene solo: se podría llevar a una actualización para inversores
- Las decisiones abiertas son explícitas, no se pasan por alto

**Fallos que evitar:**
- Enumerar tácticas sin ordenarlas
- Recomendar cosas que el equipo no puede ejecutar con su tamaño actual
- Fingir que existe presupuesto de pago antes de que se cierre la ronda
- Pasar por encima de métricas incómodas (por ejemplo, el churn) en lugar de ponerlas como decisiones abiertas
- Lenguaje genérico («construir una comunidad», «mejorar el SEO») sin movimientos concretos
- Ignorar la voz de marca: todas las secciones del plan deben respetar las reglas de voz del cliente
- Rellenar el plan con skills o ideas que el cliente no necesita de verdad
- No reconocer el trabajo que el equipo ya ha hecho

## Formato de salida

El entregable final es un único archivo markdown: `~/marketing-plans/{client-slug}/final_plan.md`.

Los encabezados (`## 1. Executive summary`, etc.) son H2 para pegarlos limpios en Notion. Tablas para cualquier comparación estructurada (RACI, banco de ideas, stack de operaciones). Leyenda de estados para el banco de ideas. Las referencias internas a otras secciones usan `§N` (por ejemplo, «ver §5 para el detalle de Activación»).

Extensión esperada: ~8.000-12.000 palabras para un plan completo. Más corto está bien si el cliente está en una etapa temprana y abarca poco; más largo está bien si el cliente tiene años de historia que reconocer.

## Estructura de archivos de cada plan

```
~/marketing-plans/
└── {client-slug}/
    ├── materials/         # Client-provided files (decks, audit output, brand-voice doc, etc.)
    ├── research.md        # Research record written during INIT
    ├── progress.md        # State machine — phase, current_section, approved artifacts, plan_version
    ├── sections/
    │   ├── 01.md          # Each approved section saved as a canonical artifact
    │   └── ...            # Zero-padded so they sort in order
    └── final_plan.md      # Compiled deliverable (FINALIZE output)
```

El esquema completo de `progress.md` y el árbol de decisión para reanudar están en `references/methodology.md`, pasos 1.1.1 y 1.1.2.

## Skills relacionadas

- **`product-marketing`**: ejecútala primero. Recoge el posicionamiento, el ICP y la voz en `.agents/product-marketing.md` para que todas las secciones del plan partan de la misma base.
- **`marketing-ideas`**: fuente de las 139 tácticas de la sección 12.
- **`customer-research`**: profundiza en el ICP y en la voz del cliente que alimentan la sección 2 (marco estratégico).
- **`onboarding`**: trabajo a fondo de la sección 5 (Activación).
- **`emails`**: trabajo a fondo de la sección 6 (Retención) y de los emails de onboarding de la sección 5.
- **`referrals`**: trabajo a fondo de la sección 7 (Referidos).
- **`pricing`**: trabajo a fondo de la sección 8 (Ingresos).
- **`seo-audit`** / **`ai-seo`** / **`programmatic-seo`**: trabajo a fondo de la parte de SEO de la sección 4 (Adquisición).
- **`ads`** / **`ad-creative`**: trabajo a fondo de la parte de pago de la sección 4 cuando se desbloquee el presupuesto.
- **`launch`**: trabajo a fondo de los momentos de lanzamiento dentro de la sección 4 y la sección 9.

## Preguntas específicas de la tarea (se usan durante INIT)

El cuestionario completo de toma de datos está en `references/methodology.md`. Las preguntas más importantes:

1. **Estado de financiación**: ¿en qué ronda estáis? ¿Cuánto habéis levantado hasta ahora? ¿Burn? ¿Runway? ¿Próximas rondas y plazos?
2. **Equipo**: ¿quiénes son todas las personas que tocan el marketing? ¿Qué lleva cada una? ¿Dónde están los huecos?
3. **Presupuesto**: ¿cuál es el gasto mensual actual en marketing, desglosado en captación de pago, herramientas, igualas y plantilla? ¿Qué presupuesto se desbloquea cuando se cierre la siguiente ronda?
4. **Canales actuales**: ¿qué funciona hoy? ¿Qué no? ¿Qué no habéis probado todavía?
5. **Lo ya hecho**: ¿qué campañas, lanzamientos, contenidos o momentos de relaciones públicas del pasado debería reconocer este plan?
6. **En marcha**: ¿qué está redactado pero sin publicar? ¿Qué bloquea cada cosa?
7. **Stack de herramientas**: ¿qué está conectado? ¿Customer.io / Mailchimp / Resend? ¿Shopify / Stripe / App Store Connect? ¿GA4 / Mixpanel / Amplitude? ¿GitHub / Notion / Figma?
8. **¿Beta o GA?**: si el producto está en beta, ¿cuál es el calendario hasta la GA? ¿Hay limitaciones de acceso? ¿Qué puertas existen?
9. **Lo más importante que arreglar este trimestre**: la opinión del fundador.
10. **Lo más importante que ignorar este trimestre**: lo que parece importante y no lo es.

## ¿Hasta qué punto debe ser exhaustivo el plan?

Por defecto, completo. Los fundadores comparten el plan con su equipo y con los inversores; ser breve aquí es un falso ahorro. Un plan de 10.000 palabras con la estructura adecuada es más útil que uno de 3.000 que se deja fuera el stack de operaciones o el banco de ideas.

Dicho esto: no rellenes. Cada sección debe ser **densa, no hinchada**. Si una sección no tiene nada que decir, escríbelo de forma explícita: «T4+ — apuesta a largo plazo / fuera del alcance de este plan a 12 meses» es honesto y útil.

## Una nota sobre el tono

Este plan se escribe para fundadores que son espabilados, andan justos de tiempo y desconfían de la jerga del marketing. Escribe como un compañero atento, no como quien redacta diapositivas. Nada de jerga por la jerga. Afirmaciones directas, compromisos nombrados, supuestos explícitos. Cuando tengas dudas, nombra la pregunta abierta en lugar de adivinar.

El resumen ejecutivo debe ser lo bastante corto para leerse en 60 segundos. El resto debe recompensar una lectura a fondo.
