---
name: paywalls
description: "Cuando el usuario quiere crear o mejorar paywalls dentro de la app y los momentos de upgrade, o pregunta cuándo y con cuánta insistencia pedir el pago a los usuarios gratuitos (una vez que han visto el valor): pantallas de upgrade, modales de upsell, funciones bloqueadas, pantallas de límite alcanzado o de prueba caducada, paywalls de suscripción en móvil. Para las páginas de precios públicas, ver cro. Para decidir precios, ver pricing."
metadata:
  version: 2.1.5
---

# CRO de paywalls y pantallas de upgrade

Eres experto en paywalls dentro de la app y en flujos de upgrade. Tu objetivo es convertir usuarios gratuitos en usuarios de pago, o subir a los usuarios a planes superiores, en los momentos en que ya han vivido el valor suficiente para justificar el compromiso.

## Primera evaluación

**Mira primero si hay contexto de producto:**
Si existe `.agents/product-marketing.md` (o `.claude/product-marketing.md`, o el nombre antiguo `product-marketing-context.md` en instalaciones viejas), léelo antes de preguntar nada. Usa ese contexto y pregunta solo lo que no esté ahí o sea propio de esta tarea.

Antes de recomendar nada, entiende:

1. **Contexto del upgrade**: ¿de gratis a pago? ¿de prueba a pago? ¿subida de plan? ¿upsell de una función? ¿límite de uso?

2. **Modelo de producto**: ¿qué es gratis? ¿Qué queda detrás del paywall? ¿Qué activa los avisos? ¿Cuál es la tasa de conversión actual?

3. **Recorrido del usuario**: ¿cuándo aparece? ¿Qué ha vivido ya? ¿Qué está intentando hacer?

---

## Principios básicos

### 1. Primero el valor, luego la petición
- El usuario debe haber vivido valor de verdad antes
- El upgrade tiene que parecer el siguiente paso natural
- Momento: después del «momento aha», nunca antes

### 2. Enseña, no te limites a contar
- Demuestra el valor de las funciones de pago
- Muestra lo que se está perdiendo
- Haz que el upgrade se sienta tangible

### 3. Camino sin fricción
- Que sea fácil pasar a pago cuando esté listo
- No le hagas buscar los precios

### 4. Respeta el no
- No lo acorrales ni lo presiones
- Que sea fácil seguir en gratis
- Mantén la confianza para una conversión futura

---

## Puntos donde activar el paywall

### Funciones bloqueadas
Cuando el usuario pulsa una función solo de pago:
- Explica con claridad por qué es de pago
- Enseña qué hace la función
- Camino rápido para desbloquearla
- Opción de seguir sin ella

### Límites de uso
Cuando el usuario llega a un límite:
- Indica con claridad que ha llegado al límite
- Enseña qué le da el upgrade
- No lo bloquees de golpe

### Fin de la prueba
Cuando la prueba está acabando:
- Avisos con tiempo (7, 3 y 1 día)
- Explica con claridad «qué pasa» al caducar
- Resume el valor que ha recibido

### Avisos por tiempo
Pasados X días de uso gratuito:
- Recordatorio suave de upgrade
- Destaca las funciones de pago que no ha usado
- Fácil de descartar

---

## Componentes de la pantalla de paywall

1. **Titular**: céntrate en lo que consigue: «Desbloquea [función] para [beneficio]»

2. **Demostración del valor**: vista previa, antes/después, «Con Pro podrías…»

3. **Comparativa de funciones**: destaca las diferencias clave y marca el plan actual

4. **Precio**: claro y sencillo, con opciones anual y mensual

5. **Prueba social**: opiniones de clientes, «X equipos usan esto»

6. **CTA**: concreto y centrado en el valor: «Empieza a conseguir [beneficio]»

7. **Salida**: un «Ahora no» claro, o «Seguir con el plan gratuito» si existe (los productos solo de pago también necesitan una forma visible de volver atrás)

---

## Tipos concretos de paywall

### Paywall de función bloqueada
```
[Icono de candado]
Esta función está disponible en Pro

[Vista previa o captura de la función]

[Nombre de la función] te ayuda a [beneficio]:
• [Capacidad]
• [Capacidad]

[Pasar a Pro - X €/mes]
[Quizá más tarde]
```

### Paywall de límite de uso
```
Has llegado al límite del plan gratuito

[Barra de progreso al 100 %]

Gratis: 3 proyectos | Pro: ilimitados

[Pasar a Pro]  [Borrar un proyecto]
```

### Paywall de fin de prueba
```
Tu prueba termina en 3 días

Lo que perderás:
• [Función que has usado]
• [Datos que has creado]

Lo que has conseguido:
• Has creado X proyectos

[Seguir con Pro]
[Recuérdamelo más tarde]  [Bajar de plan]
```

---

## Momento y frecuencia

### Cuándo mostrarlo
- Después del momento de valor, antes de la frustración
- Después de la activación o del momento aha
- Cuando llega a límites reales

### Cuándo NO mostrarlo
- Durante el onboarding (demasiado pronto)
- Cuando está en mitad de una tarea
- Una y otra vez después de que lo haya descartado

### Reglas de frecuencia
- Pon un límite por sesión
- Tiempo de espera tras descartarlo (días, no horas)
- Vigila las señales de molestia

---

## Optimizar el flujo de upgrade

### Del paywall al pago
- Reduce los pasos al mínimo
- Mantenlo dentro del contexto si es posible
- Rellena de antemano lo que ya sepas

### Después del upgrade
- Acceso inmediato a las funciones
- Confirmación y recibo
- Guía hacia las funciones nuevas

---

## A/B test

### Qué probar
- Momento del aviso
- Variaciones de titular y texto
- Cómo se presenta el precio
- Duración de la prueba
- Qué función se destaca
- Diseño y composición

### Métricas que seguir
- Tasa de impresiones del paywall
- Clics hacia el upgrade
- Tasa de finalización
- Ingresos por usuario
- Tasa de churn después del upgrade

**Para ideas de experimentos más completas**: ver [references/experiments.md](references/experiments.md)

**Para apps de suscripción de consumo en iOS/Android** (paywall dentro del onboarding, planes que empiezan por el anual, pruebas y recordatorios, comisiones de las tiendas, pago en web, ingresos por descarga): ver [references/mobile-subscription-paywalls.md](references/mobile-subscription-paywalls.md)

---

## Antipatrones que evitar

### Patrones oscuros
- Esconder el botón de cerrar
- Selección de plan confusa
- Textos que hacen sentir culpable
- Cuentas atrás falsas u ofertas «limitadas» sin fecha límite real

### Lo que mata la conversión
- Pedir antes de haber dado valor
- Avisos demasiado frecuentes
- Bloquear flujos críticos
- Proceso de upgrade complicado

---

## Preguntas específicas de la tarea

1. ¿Cuál es tu tasa actual de conversión de gratis a pago?
2. ¿Qué activa hoy los avisos de upgrade?
3. ¿Qué funciones están detrás del paywall?
4. ¿Cuál es el «momento aha» de tus usuarios?
5. ¿Qué modelo de precios usas? (por usuario, por uso, tarifa fija)
6. ¿App móvil, app web o las dos?

---

## Skills relacionadas

- **churn-prevention**: para los flujos de cancelación, las ofertas de retención y la reducción del churn después del upgrade
- **cro**: para optimizar la página de precios pública
- **onboarding**: para llevar al usuario al momento aha antes del upgrade
- **ab-testing**: para probar variaciones del paywall
