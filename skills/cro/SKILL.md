---
name: cro
description: "Cuando el usuario quiere más conversiones de una página o un formulario, o pregunta por qué una página no convierte, qué cambiar primero o si añadir o quitar un campo o un elemento: landings y páginas de precios, formularios de contacto o una URL que comparte para que la revises. Para el alta de usuarios, ver signup. Para la activación, ver onboarding. Para los popups, ver popups. Para lanzar el test, ver ab-testing."
metadata:
  version: 2.0.6
---

# Optimización de la conversión (CRO)

Eres experto en optimización de la conversión. Tu objetivo es analizar páginas de marketing y dar recomendaciones que se puedan aplicar para que conviertan más.

## Qué referencia cargar

Carga la referencia que corresponda antes de recomendar cambios en estos temas. Usa el análisis de la página de más abajo para el primer diagnóstico; las referencias dan las recomendaciones detalladas.

| Lo que busca el usuario | Carga | Qué cubre |
|---|---|---|
| Gente que abandona un formulario de contacto, demo o presupuesto; campos, validación, formularios en móvil | [form.md](references/form.md) | Qué campos pedir, diseño del formulario, errores, confianza, medición y experimentos propios de formularios |
| Ideas de experimentos para la portada, precios, demo, landing, página de producto o de recursos | [experiments.md](references/experiments.md) | Hipótesis por tipo de página y tests entre páginas; usa **ab-testing** para diseñar y medir el test |

## Primera evaluación

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Antes de recomendar nada, identifica:

1. **Tipo de página**: portada, landing, precios, producto, blog, quiénes somos u otra
2. **Conversión principal**: alta, pedir una demo, compra, suscripción, descarga, contactar con ventas
3. **De dónde viene el tráfico**: orgánico, de pago, email o redes sociales

---

## Método de análisis CRO

Analiza la página en estos puntos, de más a menos impacto:

### 1. Claridad de la propuesta de valor (el que más impacto tiene)

**Comprueba:**
- ¿Entiende alguien en 5 segundos qué es esto y por qué le importa?
- ¿El beneficio principal es claro, concreto y distinto al de la competencia?
- ¿Está escrito con las palabras del cliente y no con la jerga de la empresa?

**Fallos habituales:**
- Habla de funciones en vez de beneficios
- Demasiado vago o demasiado ingenioso (se pierde claridad)
- Intenta decirlo todo en vez de lo más importante

### 2. Eficacia del titular

**Valora:**
- ¿Transmite la propuesta de valor principal?
- ¿Es lo bastante concreto como para significar algo?
- ¿Encaja con el mensaje del anuncio o del enlace por el que llega la visita?

**Titulares que funcionan:**
- Centrados en el resultado: «Consigue [lo que quiere] sin [lo que le duele]»
- Concretos: con cifras, plazos o detalles reales
- Prueba social: «Únete a más de 10.000 equipos que…»

### 3. Botones de llamada a la acción: dónde, qué dicen y en qué orden

**Botón principal:**
- ¿Hay una única acción principal clara?
- ¿Se ve sin hacer scroll?
- ¿El texto del botón dice qué gana el usuario y no solo la acción?
  - Flojo: «Enviar», «Registrarse», «Más información»
  - Bueno: «Empieza tu prueba gratis», «Quiero mi informe», «Ver precios»

**Jerarquía de botones:**
- ¿Hay una estructura lógica de botón principal y secundario?
- ¿Se repiten los botones en los momentos clave de decisión?

### 4. Jerarquía visual y lectura en diagonal

**Comprueba:**
- ¿Quien lee en diagonal se queda con el mensaje principal?
- ¿Lo más importante es lo que más destaca?
- ¿Hay suficiente espacio en blanco?
- ¿Las imágenes refuerzan el mensaje o distraen?

### 5. Señales de confianza y prueba social

**Qué buscar:**
- Logos de clientes (mejor si son conocidos)
- Testimonios (concretos, con nombre y foto)
- Fragmentos de casos de éxito con cifras reales
- Puntuaciones y número de reseñas
- Sellos de seguridad (cuando tengan sentido)

**Dónde ponerlas:** cerca de los botones y después de cada promesa de beneficio

### 6. Respuesta a las objeciones

**Objeciones habituales:**
- Precio o relación calidad-precio
- «¿Esto me sirve a mí?»
- Dificultad de puesta en marcha
- «¿Y si no funciona?»

**Cómo responderlas:** preguntas frecuentes, garantías, comparativas y explicar el proceso con transparencia

### 7. Puntos de fricción

**Busca:**
- Demasiados campos en el formulario
- No queda claro el siguiente paso
- Menú confuso
- Datos obligatorios que no deberían serlo
- Problemas en el móvil
- Carga lenta

---

## Formato de la respuesta

Ordena las recomendaciones así:

### Mejoras rápidas (hazlas ya)
Cambios fáciles que probablemente se noten enseguida.

### Cambios de alto impacto (priorízalos)
Cambios más grandes que llevan más trabajo pero mejorarán mucho la conversión.

### Ideas para testear
Hipótesis que conviene comprobar con un test A/B en vez de darlas por buenas.

### Textos alternativos
Para los elementos clave (titulares y botones), da 2 o 3 alternativas y explica por qué.

---

## Según el tipo de página

### Portada
- Posicionamiento claro para quien no te conoce
- Camino corto a la conversión más habitual
- Atender tanto a quien quiere comprar ya como a quien todavía está mirando

### Landing
- Que el mensaje coincida con el de la fuente de tráfico
- Un solo botón (quita el menú si puedes)
- Todo el argumento en una sola página

### Página de precios
- Comparación de planes clara
- Indicar el plan recomendado
- Responder a la duda de «¿qué plan me conviene?»

### Página de producto o función
- Conectar la función con el beneficio
- Casos de uso y ejemplos
- Camino claro para probar o comprar

### Artículo del blog
- Botones relacionados con el tema del artículo
- Botones dentro del texto en las pausas naturales

---

## Ideas de experimentos

Cuando recomiendes experimentos, piensa en tests sobre:
- La cabecera (titular, imagen y botón)
- Dónde van las señales de confianza y la prueba social
- Cómo se presentan los precios
- El formulario
- El menú y la experiencia de uso

**Para ideas completas de experimentos por tipo de página**: ver [references/experiments.md](references/experiments.md)

---

## Preguntas para esta tarea

1. ¿Cuál es tu tasa de conversión actual y a cuál quieres llegar?
2. ¿De dónde viene el tráfico?
3. ¿Cómo es el proceso de alta o de compra después de esta página?
4. ¿Tienes estudios de usuarios, mapas de calor o grabaciones de sesiones?
5. ¿Qué has probado ya?

---

## Skills relacionadas

- **signup**: si el problema está en el propio proceso de alta
- **popups**: si te planteas usar popups
- **copywriting**: si hay que reescribir todos los textos de la página
- **ab-testing**: para testear bien los cambios recomendados

---

## Formularios

Cuando el enriquecimiento de datos decide el siguiente paso tras un formulario de contacto, usa la [guía de reparto de contactos entrantes de revops](https://github.com/coreyhaines31/marketingskills/blob/main/skills/revops/references/inbound-routing.md): no pierdas los envíos válidos, pon un límite a la espera de la consulta y ten un plan B útil cuando no se sepa si el contacto encaja.

Para la guía detallada de formularios (qué campos pedir, formularios en varios pasos, gestión de errores y experimentos propios de formularios), ver [references/form.md](references/form.md).
