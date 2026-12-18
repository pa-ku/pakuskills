---
name: mobile-animations
description: Diseña e implementa microinteracciones, splash screens, animaciones reactivas (Rive/Lottie) y transiciones con propósito para elevar la percepción de calidad de una app móvil.
---

# Mobile Animations Skill

> **Objetivo:** Transformar una interfaz estática y funcional en una experiencia táctil, viva y con respuesta inmediata, inspirada en los principios de diseño de producto de alto nivel (Spotify, Duolingo, Apple).

## 1. Filosofía Central
Una app sin movimiento se siente como una página web envuelta en un contenedor. Las animaciones no son decoración: son **lenguaje espacial, retroalimentación de estado y percepción de velocidad**.

## 2. Los 4 Pilares de Movimiento

### A. Splash Screens & Primer Fotograma
- **Transición continua:** El *splash screen* nunca debe hacer un corte brusco hacia el *Home* o el *Onboarding*. El logotipo o icono debe escalar, desplazarse o transformarse suavemente en un elemento real de la primera pantalla.
- **Velocidad percibida:** Mantener la secuencia total por debajo de `800ms - 1200ms`. Su función es enmascarar la carga inicial y establecer confianza inmediata.

### B. Mascotas y Estados Reactivos (Rive / State Machines)
- Usar máquinas de estado (ej. **Rive**) para que los elementos respondan en tiempo real al estado del usuario:
  - *Idle* (respiración sutil o parpadeo).
  - *Tracking* (mirada que sigue el dedo o el progreso del input).
  - *Success / Error* (celebración inmediata o sacudida empática).
- Las animaciones vectoriales basadas en estado pesan menos que videos/GIFs y permiten interacción bidireccional.

### C. Microinteracciones Funcionales
- **Feedback táctil + visual:** Cada botón principal debe combinar un ligero cambio de escala (`scale: 0.96 - 0.98`), cambio de opacidad o color y respuesta háptica (`Haptics.impactAsync` / `UIImpactFeedbackGenerator`).
- **Transiciones de contenedor (*Shared Element Transitions*):** Cuando el usuario toca una tarjeta, la tarjeta debe expandirse para convertirse en la pantalla de detalle, explicando visualmente *de dónde viene* y *a dónde va* la información.
- **Integración nativa:** Aprovechar patrones del sistema operativo (como *Dynamic Island*, *Live Activities* o gestos de deslizamiento con física de resorte / *spring*).

### D. Física de Resorte (*Spring Physics*)
- Evitar curvas lineales (`linear`) para elementos de interfaz.
- Utilizar física de resorte o curvas *ease-out* rápidas al inicio y suaves al frenar para imitar objetos del mundo real.

## 3. Antipatrones (Qué Evitar)
- Animaciones lentas que bloquean al usuario impidiéndole tocar la pantalla.
- Efectos de rebote exagerados en pantallas serias (finanzas, salud, formularios).
- Animar elementos decorativos sin aportar información de estado o jerarquía.
- Dejar *empty states* (pantallas vacías) o estados de carga con un spinner genérico en blanco.

## 4. Checklist de Implementación
- [ ] ¿El *splash screen* conecta visualmente con la primera pantalla?
- [ ] ¿Los botones principales tienen feedback visual (escala/color) y háptico?
- [ ] ¿Las transiciones entre pantallas mantienen coherencia espacial?
- [ ] ¿Los estados de éxito (completar tarea, racha, compra) tienen una micro-celebración?
- [ ] ¿Todas las animaciones corren a 60fps/120fps sin bloquear el hilo principal?

## 5. Instrucciones para el Agente
Al aplicar esta skill sobre una pantalla o flujo:
1. Identifica **los 3 puntos de mayor fricción o "frialdad"** en la UI actual.
2. Propón la microinteracción exacta (propiedad a animar, duración/física de resorte, disparador).
3. Sugiere si conviene resolverlo con código nativo/CSS, Lottie o una máquina de estado en Rive.