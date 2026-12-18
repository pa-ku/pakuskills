# Web Quality Audit Skill

Skill para agentes de código (por ejemplo, asistentes de desarrollo) que audita un sitio web y genera un checklist de edge cases con prioridades, evidencia y pasos de reproducción.

## Instalación

Copiá la carpeta `web-quality-audit-skill` al directorio de skills que utilice tu agente, o copiá el contenido de `SKILL.md` a la ubicación de skills del proyecto.

La skill se activa ante pedidos como:
- “Auditá este sitio antes de producción”.
- “Generá un checklist QA para esta app”.
- “Revisá los edge cases de este proyecto”.
- “Reauditá los bugs que corregimos”.

## Qué entrega

1. Resumen ejecutivo.
2. Hallazgos priorizados P0–P3.
3. Checklist por categorías, con estados verificables.
4. Plan de acción.
5. Cobertura real y limitaciones.

La skill distingue entre verificado, detectado en código, pendiente y no aplica. No inventa pruebas ni exige funcionalidades condicionales como PWA o pagos si el producto no las necesita.
