---
name: app-onboarding
description: Diseña flujos de bienvenida y activación que resuelven la Paradoja del Onboarding, maximizan la personalización progresiva y llevan al usuario rápido a su Momento Aha!.
---

# App Onboarding Skill

> **Objetivo:** Convertir instalaciones nuevas en usuarios activados que comprenden el valor real de la app antes de enfrentar un registro obligatorio o un paywall.

## 1. La Paradoja del Onboarding
- **Si pides demasiado (registro, permisos, tarjeta) antes de mostrar valor:** El usuario abandona por desconfianza o pereza.
- **Si regalas todo sin pedir interacción ni compromiso:** El usuario no siente inversión personal, no entiende la propuesta y no vuelve.
- **La Solución:** **Personalización progresiva + Valor tangible previo al compromiso.**

## 2. Arquitectura Ideal del Flujo

1. **Promesa de Valor (1 pantalla):** Título claro enfocado en el *resultado* (no en la función técnica) + visual atractivo.
2. **Preguntas de Personalización (1 concepto por pantalla):**
   - Preguntar objetivos, nivel actual, obstáculos o preferencias.
   - Mantener una barra de progreso superior visible.
   - Usar botones grandes de selección rápida en lugar de teclados siempre que sea posible.
3. **El "Momento Huella Dactilar" (*Fingerprint Moment*):**
   - Una pantalla intermedia de transición ("Creando tu plan personalizado...") que sintetice las respuestas del usuario.
   - Mostrar una **vista previa personalizada** de lo que la app hará por él (ej. su rutina, su diagnóstico, su meta proyectada). Esto dispara el *efecto de dotación* (el usuario ya invirtió esfuerzo y quiere conservar su resultado).
4. **Permisos Contextuales:**
   - Nunca lanzar el popup nativo de notificaciones o ubicación en frío. Mostrar primero una pantalla explicativa propia ("Te avisaremos a las X para mantener tu racha").
5. **Activación / Paywall:**
   - Presentar la cuenta o la suscripción *después* de que el usuario ya vio su resultado personalizado.

## 3. Antipatrones (Qué Evitar)
- Carruseles genéricos de 3-4 slides que nadie lee y todos deslizan en 2 segundos.
- Pedir crear cuenta (email + contraseña) en la primera pantalla sin opción de explorar.
- Hacer preguntas que luego no cambian en nada la experiencia dentro de la app.
- Mostrar un muro de texto explicando cada botón antes de dejar probar el producto.

## 4. Checklist de Auditoría
- [ ] ¿Cada pantalla de onboarding tiene una sola pregunta o idea principal?
- [ ] ¿El usuario interactúa activamente (toca, elige, configura) en los primeros 10 segundos?
- [ ] ¿Las respuestas del usuario alteran realmente el resultado o la pantalla inicial?
- [ ] ¿Existe una vista previa personalizada antes del registro o paywall?
- [ ] ¿La barra de progreso da sensación de avance rápido y bajo esfuerzo?