---
name: premium-ui-polish
description: Eleva el acabado visual de una app (espaciado, radios de esquina, tipografía, jerarquía y estados de sistema) para transmitir confianza y justificar un precio premium.
---

# Premium UI Polish Skill

> **Objetivo:** Eliminar la apariencia de "app genérica o hecha a las apuradas" (muy común en prototipos creados con IA) aplicando rigor visual que genere confianza inmediata.

## 1. Los 5 Detalles que Separan una UI Amateur de una Premium

### A. Radios de Esquina Concéntricos
- Cuando un elemento con esquinas redondeadas está dentro de una tarjeta redondeada, el radio interno debe calcularse como:
  $$R_{interno} = R_{externo} - Padding$$
  *(Ejemplo: si la tarjeta tiene `border-radius: 24px` y un `padding: 8px`, el elemento interno debe usar `16px`).*

### B. Sistema de Espaciado Matemático
- Usar una escala estricta (múltiplos de **4px** u **8px**: `4, 8, 12, 16, 24, 32, 48`).
- Priorizar el espacio en blanco (*breathing room*) sobre los bordes y líneas divisoras. Si puedes separar dos bloques con espacio en lugar de una línea gris, usa espacio.

### C. Jerarquía Tipográfica Clara
- Limitar a 1 o 2 familias tipográficas.
- Crear contraste claro combinando **peso y opacidad** (ej. títulos en `Bold` al 100% de opacidad; subtítulos en `Regular/Medium` al 60–70% de opacidad).
- Ajustar ligeramente negativo el *letter-spacing* en títulos grandes para un aspecto más sólido y editorial.

### D. Paleta Controlada y Superficies
- 1 color de acento principal reservado para acciones clave y estados activos.
- El resto de la UI debe apoyarse en neutros bien calibrados con capas sutiles de elevación (en lugar de sombras negras pesadas o bordes duros).

### E. Estados del Sistema Completos
- Nunca dejar sin diseñar: **Skeleton loaders** (carga), **Empty states** (sin datos todavía con un CTA claro) y **Error states** (mensaje humano + botón de reintentar).

## 2. Antipatrones (Qué Evitar)
- Sombras oscuras y difusas excesivas que "ensucian" la interfaz.
- Abusar de gradientes y múltiples colores brillantes compitiendo por atención.
- Textos pegados a los bordes laterales o a los botones.

## 3. Checklist de Pulido Visual
- [ ] ¿Todos los paddings y márgenes respetan una escala consistente (4/8pt)?
- [ ] ¿Las esquinas internas y externas son proporcionales?
- [ ] ¿El ojo identifica en 1 segundo cuál es el elemento y la acción principal de cada pantalla?
- [ ] ¿Los estados vacíos, de carga y de error mantienen el mismo estándar visual?