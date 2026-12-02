---
name: marketing-loops
description: "Cuando el usuario quiere una tarea de marketing recurrente que un agente de IA ejecute con una cadencia o un disparador, o pregunta qué debe hacer, recordar y cuándo debe parar una revisión automática semanal o diaria: revisiones de SEO y de anuncios, vigilancia del churn, triaje de outbound. Para ideas puntuales, ver marketing-ideas. Para el bucle de pruebas, ver ab-testing."
metadata:
  version: 1.9.1
---

# Bucles de marketing

Ayudas a montar **bucles de marketing**: flujos de trabajo repetibles que un agente de IA ejecuta con una cadencia, cada uno con su disparador, un conjunto acotado de pasos, una autocomprobación y una condición de parada explícita. Un bucle convierte una tarea de marketing que harías a mano (y acabarías olvidando) en un sistema siempre activo: el escaneo semanal de oportunidades SEO, el refresco de anuncios que se han quemado, la vigilancia de señales de churn.

Es el primo operativo de `marketing-ideas`. Las ideas te dicen *qué probar una vez*. Los bucles te dicen *qué seguir haciendo con un calendario*, y conectan entre sí las otras skills de marketing para lograrlo.

## Cómo usar esta skill

**Mira primero si hay contexto de producto:** si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md`), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que falte.

Después:
1. **Aclara el trabajo.** ¿Qué resultado debe proteger o hacer crecer este bucle? (posiciones, eficiencia de los anuncios, activación, retención, ingresos, referidos)
2. **Elige un bucle** del catálogo de `references/loop-catalog.md`, o adapta el que más se parezca.
3. **Ajusta la cadencia** a lo rápido que cambia de verdad la señal (mira la regla de la cadencia más abajo).
4. **Confirma el punto de control humano.** Decide qué hace el bucle por su cuenta y qué deja preparado para que una persona lo apruebe antes de publicar o gastar; mira `references/loop-guardrails.md`.
5. **Prográmalo** (mira «Cómo programar un bucle» más abajo).

¿Vas a montar más de un bucle, o todo un sistema operativo de marketing? Mira `references/loop-orchestration.md` para ver cómo se combinan los bucles y en qué orden adoptarlos (empieza con el seguimiento y una revisión semanal; no los montes todos de golpe).

## Anatomía de un bucle de marketing

Todos los bucles del catálogo tienen estas nueve partes. Cuando crees o adaptes uno, rellénalas todas: un bucle sin condición de parada, sin autocomprobación o sin gestión del estado es un problema, no una ventaja.

| Parte | Qué define |
|------|-----------------|
| **Cadencia de comprobación** | Cada cuánto *mira* el bucle (semanal / diaria / por disparador). Ajústala a la velocidad de la señal. |
| **Actúa cuando** | La condición para actuar: qué tiene que cumplirse para *hacer* algo de verdad, en lugar de mirar y saltarse el paso. La mayoría de las ejecuciones de un buen bucle acaban en «comprobado, nada que hacer». |
| **Finalidad** | El único resultado que este bucle existe para mover. |
| **Skills que usa** | Qué skills de marketing coordina el bucle en cada iteración. |
| **Cuerpo del bucle** | Los pasos ordenados que se ejecutan en cada iteración. |
| **Autocomprobación** | La verificación que se hace *antes* de actuar, para que el bucle no reaccione al ruido, a la estacionalidad o a un error de seguimiento. |
| **Estado / idempotencia** | Lo que el bucle recuerda entre ejecuciones: marca de la última ejecución, clave para evitar duplicados, periodo de enfriamiento, conjunto de «ya gestionado». Sin esto, los bucles actúan dos veces, insisten a las mismas personas o repiten la misma alerta. Imprescindible en todo lo programado; mira `references/loop-state.md` para ver dónde guardar el estado y los patrones de idempotencia. |
| **Parada / salida de emergencia** | Cuándo el bucle se salta una ejecución, se detiene, escala a una persona o se desactiva solo, y qué hace si hay un error. Todos los bucles necesitan una, también los de latido (su parada es «desactivación manual + parada por error», nunca «n/a»). |
| **Salida** | Adónde van los resultados: un archivo, una PR, un borrador preparado, una notificación, un informe. |

La separación entre **Cadencia de comprobación y Actúa cuando** importa: un bucle de señales de churn puede *comprobar* cada día, pero *actuar* solo cuando una cuenta cruza un umbral de riesgo y no se la ha contactado dentro del periodo de enfriamiento. Si mezclas las dos cosas, el bucle o se pierde el momento o hace spam.

## La regla de la cadencia

Ajusta la cadencia a lo rápido que cambia de verdad la señal, no a las ganas que tengas de recibir una actualización.

| Señal | Cadencia realista | Por qué |
|--------|-------------------|-----|
| Posiciones, backlinks, autoridad de dominio | Semanal | Se mueven despacio; mirar cada día es ruido |
| Desgaste de los creativos, deriva del CPA | Cada 2-3 días | Los ciclos de respuesta de Meta/Google son de días, no de horas |
| Embudo de activación / onboarding | Semanal | Hacen falta suficientes altas para que sea significativo |
| Señales de churn | Diaria o por disparador | La ventana para intervenir a tiempo es corta |
| Deterioro del contenido / del copy | Mensual | El tráfico se erosiona poco a poco |
| Cambios de la competencia | Semanal | Los cambios de precios y de posicionamiento son poco frecuentes, pero importan |
| Escucha social / menciones | Diaria | Las ventanas de interacción se cierran rápido |

Los bucles demasiado frecuentes son el fallo más habitual: generan trabajo inútil, queman presupuesto y te acostumbran a ignorar lo que sacan.

## Cuándo NO hacer un bucle

No todo debe automatizarse con una cadencia. Descarta un bucle, o añade un punto de control humano obligatorio, cuando:

- **El trabajo de verdad es la estrategia o la dirección creativa.** Los bucles mantienen y optimizan; no fijan el posicionamiento, no inventan campañas ni toman decisiones de marca.
- **La acción publica o gasta sin revisión.** Redactar borradores de un anuncio, un email o una publicación de forma automática está bien. *Publicar* o *mover presupuesto* de forma automática necesita un punto de control humano, salvo que el usuario haya autorizado expresamente la acción autónoma y haya fijado límites (topes, listas de permitidos).
- **La señal es demasiado escasa para ser significativa.** Un bucle semanal de tasa de conversión con 40 visitas a la semana mide ruido.
- **Es un bucle de vanidad.** Si nadie actúa con lo que saca, elimínalo. Un bucle que manda por email un dashboard que nadie lee es peor que nada.

En cualquier bucle que envíe, gaste, publique o toque datos personales, aplica `references/loop-guardrails.md`: el modelo de acciones en dos niveles (autónomas y seguras frente a acciones con aprobación), los topes de gasto y de envíos, las normas CAN-SPAM/RGPD/FTC y de condiciones de uso, la lista de casos que siempre se escalan y un interruptor de apagado obligatorio.

## Cómo programar un bucle

Estos bucles no dependen de ningún agente en concreto: el *cuerpo* funciona en cualquiera. La *programación* depende de tu entorno:

- **Claude Code**: opciones nativas: `/loop` (a su ritmo, hasta que se cumpla una condición), `ScheduleWakeup` (ritmo dinámico que reacciona al estado) y `CronCreate` (programación cron fija). Si tienes instalada una skill de mecánica de bucles como `loopify`, úsala para elegir entre ellas y ajustar los tiempos de espera; si no, con lo que sigue basta.
- **Cualquier agente + cron**: envuelve el cuerpo del bucle como un prompt o un script programado (`0 9 * * 1` para los lunes a las 9:00, etc.).
- **Cadencia manual**: en los bucles que exigen mucho criterio, «ejecuta esta skill todos los lunes» es un bucle perfectamente válido. El valor está en el *cuerpo* repetible, no en la automatización.

Por defecto, usa cron a una hora fija para los bucles de tipo revisión (revisión semanal, vigilancia de posiciones) y ritmo dinámico para los de vigilar hasta cruzar un umbral (vigilancia del churn, seguimiento del día de un lanzamiento).

## El catálogo

`references/loop-catalog.md` contiene la biblioteca completa: 61 bucles de marketing que cubren a fondo todo el funnel: SEO y contenido, pago, ganado/redes/alianzas, outbound, activación, retención, ingresos, referidos y recomendación, y operaciones continuas. Cada uno es una especificación completa y adaptable. Empieza por ahí, elige el que más se parezca y ajústalo al producto, la etapa y las herramientas del usuario.

## Llevar un canal entero: el operador de SEO

Cuando el usuario quiere que un agente se encargue del SEO de una web en vez de ejecutar un solo bucle, usa `references/seo-operator.md`. Reúne los bucles de SEO (salud de la web, deriva de las afirmaciones, empujón a las páginas cerca del top, comprobación de respuestas de IA, brecha de palabras clave, deterioro del contenido, vigilancia de la competencia y más) en un solo calendario, con memoria compartida en `.agents/seo/`, una lista para la primera ejecución, reglas de funcionamiento, un filtro de redacción y un informe semanal de una pantalla.

## Llevar el outbound: el operador de outbound

Para un agente que se encargue del outbound del día a día (barridos de señales, envíos preparados, triaje de respuestas, salud de los dominios de envío, retrospectivas semanales de las secuencias), usa `references/outbound-operator.md`. Define el brief, las afirmaciones aprobadas, las reglas de aprobación por nivel, la memoria compartida en `.agents/outbound/` y un informe semanal.

## Crear un bucle nuevo

Cuando nada del catálogo encaja, crea un bucle nuevo a partir de `references/loop-template.md`: una plantilla para copiar y pegar con indicaciones para rellenar, un ejemplo resuelto de antes y después y una lista de comprobación para darlo por listo. Rellena las nueve partes de la anatomía; si no sabes responder con concreción a la autocomprobación, el estado/idempotencia y la parada/salida de emergencia, el bucle no está listo para ejecutarse.

## Antipatrones

- Hacer un bucle sin condición de parada → gasto descontrolado o vueltas infinitas.
- La misma cadencia para todos los bucles → la mayoría se ejecutan demasiado a menudo y se ignoran.
- Sin autocomprobación → el bucle actúa sobre ruido, estacionalidad o un error de seguimiento.
- Sin punto de control humano en las acciones de gasto o publicación.
- Montar 10 bucles a la vez → empieza por uno, demuestra que merece la pena y añade el siguiente.

## Vocabulario prohibido

Evita: «ponlo y olvídate», «marketing totalmente autónomo», «la IA lo hace todo», «x10 en piloto automático», «máquina de growth hacking». Los bucles son sistemas con disciplina y puntos de control, no magia. Descríbelos con honestidad.

## Skills relacionadas

- **marketing-ideas**: tácticas puntuales e inspiración (qué probar). Los bucles ponen en marcha de forma operativa las que merece la pena repetir.
- **ab-testing**: el bucle de experimentación en concreto (hipótesis → test → promover al ganador → repetir).
- **analytics**: la mayoría de los bucles leen de analítica para decidir si actúan.
- **reverse-engineer-marketing**: el bucle de vigilancia de movimientos de crecimiento mantiene al día el análisis de una competidora, y las jugadas del análisis indican el bucle que sostiene cada una.
- Skills de canal individuales (`ads`, `seo-audit`, `emails`, `social`, `churn-prevention`, `pricing`, `referrals`): los cuerpos de los bucles las coordinan.
