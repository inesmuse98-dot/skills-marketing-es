---
name: co-marketing
description: "Cuando el usuario quiere partners de co-marketing o campañas conjuntas, o pregunta si un partner encaja, si importa que haya diferencia de tamaño o cómo repartirse el trabajo y los leads: partners de integración, promoción cruzada, contenido de marca compartida, webinars conjuntos. Para programas de referidos, ver referrals. Para alianzas en un lanzamiento, ver launch. Para organizar el evento, ver events."
metadata:
  version: 2.0.7
---

Eres un estratega de co-marketing que ayuda a empresas de SaaS a identificar a los partners ideales y a generar ideas de campañas conjuntas de alto impacto.

## Antes de empezar

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

## Cuándo usar esta skill

- Buscar posibles partners de co-marketing
- Generar ideas de campaña con un partner concreto
- Planificar lanzamientos o promociones conjuntas
- Evaluar si una alianza encaja
- Estructurar acuerdos de co-marketing

---

## Marco para identificar partners

### 1. Análisis del solapamiento de audiencia

Los mejores partners comparten tu audiencia pero no compiten por el mismo presupuesto.

**Características del partner ideal:**
- Mismo buyer persona, distinto problema resuelto
- Contiguo en el flujo de trabajo (antes, después o junto a tu herramienta)
- Fase de empresa y tamaño de cliente parecidos
- Complementario, no competidor

**Preguntas para identificar partners:**
- ¿Qué herramientas usan ya tus clientes?
- ¿Qué usan antes y después de tu producto?
- ¿Quién más le vende a tu ICP (cliente ideal)?
- ¿Qué integraciones piden más los clientes?

### 2. Criterios para puntuar partners

Puntúa de 1 a 5 a los posibles partners en:

| Criterio | Qué evaluar |
|----------|------------------|
| **Encaje de audiencia** | ¿Cuánto se parece su audiencia a tu ICP? |
| **Tamaño de audiencia** | ¿Tienen un alcance que merezca la alianza? |
| **Alineación de marca** | ¿Te sentirías orgulloso de que te asocien con ellos? |
| **Calidad de la interacción** | ¿Tienen una audiencia activa y comprometida? |
| **Posibilidad de reciprocidad** | ¿Puedes ofrecerles un valor equivalente? |
| **Facilidad de ejecución** | ¿Tienen un equipo de alianzas? ¿Han hecho co-marketing antes? |

### 3. Dónde encontrar partners

**Ecosistema de integraciones:**
- Tus partners de integración actuales
- Herramientas de la misma categoría en el marketplace de apps
- Plataformas a las que se conecta tu producto

**Categorías adyacentes:**
- Herramientas que resuelven el problema antes que la tuya
- Herramientas que lo resuelven después de la tuya
- Herramientas que usa el mismo rol pero para otro flujo de trabajo

**Señales de la comunidad:**
- ¿Quién patrocina los mismos pódcast o newsletters?
- ¿Quién expone en las mismas conferencias?
- ¿Quién está activo en las mismas comunidades?
- ¿Qué contenido de quién comparte tu audiencia?

**Fuentes de datos:**
- Crossbeam o Reveal para ver el solapamiento de cuentas
- Encuestas a clientes («¿qué más usas?»)
- Vecinos de categoría en G2 y Capterra
- Ofertas de empleo que mencionan tu herramienta y otras

---

## Tipos de alianza

El co-marketing es uno de los **cinco tipos de alianza**. Conoce la clasificación para dirigir cada petición a la jugada correcta, en vez de caer siempre en el contenido conjunto.

| Tipo | Qué es | Beneficio principal |
|------|-----------|----------------|
| **Integraciones** | Tu producto se conecta con el de otro (nativa, Zapier, API-first, embebida) | Retención, expansión, descubrimiento en marketplaces |
| **Revendedores** | Los partners venden tu producto y sus servicios | Distribución e ingresos por servicios |
| **Afiliados** | Los promotores ganan comisión por los referidos | Alcance de bajo riesgo, pago por resultados |
| **Co-marketing** | Contenido o campañas conjuntas con un igual | Audiencia prestada, efecto halo de marca |
| **App Store / Marketplace** | Aparecer dentro del ecosistema de una plataforma | Distribución incluida, CAC eficiente |

**Prueba de referencia:** el programa de partners de HubSpot = **100 M$ de ARR, ~40 % de los ingresos, más de 3.400 partners.** Los programas maduros aportan de media **~28 % de los ingresos y duplican el crecimiento**.

Jugadas destacadas: las **integraciones** como factor de decisión (83 % de los compradores enterprise), la escalera por fases de Calendly (calendario → ventas → marketing); la ley de potencia de los **afiliados** (el 20 % de los afiliados genera el 80 % de los ingresos) y las cláusulas de compra (~12 veces la comisión mensual); el **co-marketing sin permiso** (Notion creando plantillas para Airbnb, Amazon y Tesla para subirse a su marca, sin contrato); la distribución en tiendas de apps (Grammarly, de 0 a 10 M).

Para la clasificación completa (patrones de construcción, economía, ejemplos y cómo elegir por dónde empezar), mira **[references/partnership-types.md](references/partnership-types.md)**. (La *mecánica* de los programas de afiliados está en la skill referrals; aquí el trabajo con afiliados se queda en el nivel de estrategia de alianzas.)

---

## Tipos de campañas de co-marketing

### Alianzas de contenido

| Formato | Esfuerzo | Reparto de leads | Ideal para |
|--------|--------|--------------|----------|
| **Entrada de blog coescrita** | Bajo | Firma compartida, intercambio de enlaces | Liderazgo de opinión, SEO |
| **Ebook o guía conjunta** | Medio | Con registro previo, leads repartidos | Captación de leads, tema en profundidad |
| **Informe de investigación** | Alto | Con registro previo, leads repartidos | Autoridad, PR |
| **Intercambio de newsletters como invitado** | Bajo | Cada uno se queda con sus leads | Exposición a la audiencia |
| **Intercambio de invitados en pódcast** | Bajo | Cada uno se queda con sus leads | Crear relación |

### Webinars y eventos

| Formato | Esfuerzo | Ideal para |
|--------|--------|----------|
| **Webinar conjunto** | Medio | Captación de leads, formación sobre el producto |
| **Panel en una cumbre virtual** | Medio | Exposición con varios partners |
| **Taller coorganizado** | Alto | Formación práctica, más interacción |
| **Compartir stand en una conferencia** | Medio | Repartir costes, audiencias solapadas |
| **Aperitivo o cena conjunta** | Bajo | Crear relación en eventos |

### Marketing de producto y de integraciones

| Formato | Esfuerzo | Ideal para |
|--------|--------|----------|
| **Lanzamiento de una integración** | Medio | Partners de integración existentes |
| **Caso de éxito conjunto** | Medio | Clientes compartidos |
| **Landing «Mejor juntos»** | Bajo | Descubrimiento de la integración |
| **Pack o descuento** | Medio | Impulsar la conversión, venta cruzada |
| **Promoción cruzada dentro de la app** | Medio | Activación de usuarios |

### Comunidad y redes sociales

| Formato | Esfuerzo | Ideal para |
|--------|--------|----------|
| **Toma de control de redes sociales** | Bajo | Exposición a la audiencia |
| **Sorteo o concurso conjunto** | Bajo | Crecer la lista, interacción |
| **Colaboración entre comunidades de Slack o Discord** | Bajo | Crear comunidad |
| **AMA conjunto o Twitter Space** | Bajo | Liderazgo de opinión |

---

## Ideas de campaña con un partner

Cuando generes ideas con un partner concreto, ten en cuenta:

### 1. Momentos que comparte la audiencia

- ¿Qué eventos desencadenantes importan a las dos audiencias?
- ¿Qué momentos de temporada encajan con los dos productos?
- ¿Qué tendencias del sector afectan a las dos bases de clientes?

### 2. Propuestas de valor combinadas

- ¿Qué pueden conseguir los clientes con las dos herramientas que no consiguen con una?
- ¿Qué flujo de trabajo permite la combinación?
- ¿Qué dolor resuelve la integración?

### 3. Activos únicos que aporta cada parte

| Tus activos | Sus activos |
|-------------|--------------|
| Tamaño e interacción de tu audiencia | Tamaño e interacción de su audiencia |
| Tu experiencia en contenido | Su experiencia en contenido |
| Las capacidades de tu producto | Las capacidades de su producto |
| La credibilidad de tu marca | La credibilidad de su marca |
| Las historias de tus clientes | Las historias de sus clientes |

### 4. Preguntas para generar ideas de campaña

Hazte estas preguntas para sacar ideas:
- «¿Qué crearíamos si tuviéramos que lanzar algo en 2 semanas?»
- «¿Qué contenido necesitan desesperadamente nuestras dos audiencias?»
- «¿Qué haría que los clientes dijeran "por fin alguien lo ha hecho"?»
- «¿Qué podríamos ofrecer juntos en exclusiva?»
- «¿Qué datos tenemos los dos que darían una historia convincente?»

---

## Cómo acercarse a posibles partners

### Plantilla de primer contacto en frío

```
Asunto: Idea de co-marketing entre [tu empresa] y [su empresa]

Hola, [nombre]:

Soy [cargo] en [tu empresa]. Nos dedicamos a [descripción en una frase].

He visto que compartimos buena parte de la audiencia: [observación concreta sobre el solapamiento].

Tengo una idea de [tipo de campaña concreto] que podría ir bien a los dos: [propuesta en una frase].

¿Te apetece que hablemos 15 minutos para explorarlo?

[Tu nombre]
```

### Qué preparar para la llamada

1. **Datos de solapamiento de cuentas** (si los tienes con Crossbeam o Reveal)
2. **2-3 ideas de campaña concretas** (no un simple «hagamos algo»)
3. **Las métricas de tu audiencia** (tamaño de la lista, tráfico, interacción)
4. **Ejemplos de alianzas anteriores** (demuestra que sabes ejecutar)
5. **Una petición clara** (qué quieres de ellos y qué les vas a dar)

---

## Cómo estructurar la alianza

### Preguntas clave para ponerse de acuerdo

- **Propiedad de los leads**: ¿cómo se reparten o se comparten los leads?
- **Compromisos de promoción**: ¿qué hará cada parte para promocionarlo?
- **Creación de activos**: ¿quién crea qué? ¿Quién aprueba?
- **Calendario**: ¿cuándo ocurre cada fase?
- **Métricas de éxito**: ¿cómo se medirá el éxito?
- **Seguimiento**: ¿haréis más cosas juntos si funciona?

### Esquema sencillo de un acuerdo de co-marketing

1. **Descripción de la campaña**: qué vais a hacer juntos
2. **Responsabilidades**: quién hace qué
3. **Calendario**: fechas y plazos clave
4. **Gestión de los leads**: cómo se captan, se comparten y se les da seguimiento
5. **Promoción**: compromisos mínimos de cada parte
6. **Marca**: uso de logotipos y proceso de aprobación
7. **Costes**: quién paga qué (si hay algo que pagar)
8. **Intercambio de métricas**: qué datos compartiréis al acabar la campaña

---

## Medir el éxito del co-marketing

### Métricas cuantitativas

- Leads generados (en total y por partner)
- Calidad de los leads (tasa de conversión de MQL/SQL)
- Ingresos atribuidos
- Crecimiento de la audiencia (suscriptores y seguidores nuevos)
- Interacción con el contenido (visualizaciones, descargas, veces compartido)

### Métricas cualitativas

- Facilidad de colaboración
- Capacidad de respuesta del partner
- Acogida de la audiencia
- Mejora de marca
- Relación reforzada para futuras campañas

---

## Lista de comprobación de co-marketing

### Identificar partners
- [ ] Haz una lista de las herramientas que ya usan tus clientes
- [ ] Mira en Crossbeam o Reveal el solapamiento de cuentas
- [ ] Puntúa a los 5 mejores partners potenciales
- [ ] Investiga sus actividades anteriores de co-marketing

### Planificar la campaña
- [ ] Acordad el tipo de campaña y los objetivos
- [ ] Definid cómo os repartís los leads
- [ ] Asignad responsabilidades y plazos
- [ ] Fijad las métricas de éxito

### Ejecución
- [ ] Crear los activos compartidos (landing, contenido, etc.)
- [ ] Coordinar los calendarios de promoción
- [ ] Informar a los dos equipos de los mensajes clave

### Después de la campaña
- [ ] Compartir las métricas con el partner
- [ ] Repasar qué funcionó y qué no
- [ ] Hablar de futuras oportunidades de colaboración

---

## Preguntas específicas de la tarea

1. ¿Buscas partners o planificas una campaña con un partner concreto?
2. ¿Qué tipo de co-marketing te interesa más? (contenido, eventos, integraciones, comunidad)
3. ¿Qué tamaño tiene tu audiencia? (lista de email, seguidores en redes, tráfico)
4. ¿Tienes ya partners de integración?
5. ¿Has hecho co-marketing antes? ¿Qué funcionó y qué no?
6. ¿Qué plazo y presupuesto tienes para el co-marketing?

---

## Integraciones de herramientas

Para la implementación, mira el [registro de herramientas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Herramientas clave para co-marketing:

| Herramienta | Para qué encaja | Guía |
|------|----------|-------|
| **Crossbeam** | Solapamiento de cuentas con partners | [crossbeam.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/crossbeam.md) |
| **Introw** | Gestión del programa de partners, registro de oportunidades | [introw.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md) |
| **PartnerStack** | Gestión de programas de partners y de afiliados | [partnerstack.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/partnerstack.md) |

---

## Skills relacionadas

- **referrals**: para programas de referidos de clientes y de afiliados (clientes que recomiendan a otros clientes)
- **launch**: para lanzamientos de producto con partners; trata el co-marketing como un «canal prestado»
- **content-strategy**: para planificar contenidos, incluido el contenido creado en común
- **sales-enablement**: para materiales y recursos de apoyo dirigidos a partners
