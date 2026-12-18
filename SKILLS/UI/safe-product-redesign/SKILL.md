---
name: safe-product-redesign
description: Guía la evolución y rediseño de apps existentes protegiendo los hábitos de los usuarios fieles (power users) y evitando caídas de retención tras una actualización.
---

# Safe Product Redesign Skill

> **Objetivo:** Mejorar la estética, usabilidad o arquitectura de un producto existente sin romper la memoria muscular de quienes ya lo usan todos los días.

## 1. Principios de Rediseño Seguro

### A. Respeto a la Memoria Muscular
- Los usuarios recurrentes navegan casi sin mirar. Cambiar de lugar botones críticos (como el menú principal o la acción más frecuente) genera fricción y rechazo inmediato.
- Antes de mover un elemento clave, validar si la ganancia funcional justifica romper el hábito existente.

### B. Evolución Iterativa vs. Demolición Total
- Evitar rediseñar todo de golpe si no es estrictamente necesario. Mejorar flujos por capas (primero tipografía/colores, luego componentes clave, luego navegación si los datos lo respaldan).

### C. Conteo de Toques (*Tap Budget*)
- Los flujos más frecuentes de los usuarios leales nunca deberían requerir **más toques** después del rediseño que antes.

### D. Transición Guiada
- Si una función principal cambió de ubicación, mostrar un indicador visual breve y descartable (*tooltip* contextual) solo en la primera visita tras la actualización.

## 2. Checklist de Seguridad Pre-Lanzamiento
- [ ] ¿Los flujos principales conservan el mismo número de pasos o menos?
- [ ] ¿Se mantuvieron las posiciones lógicas de la navegación central?
- [ ] ¿Hay una guía breve (no invasiva) si algo importante cambió de lugar?
- [ ] ¿El rediseño resuelve problemas reales de usuarios o es solo un capricho estético?