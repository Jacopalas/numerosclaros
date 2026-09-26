# Continuidad

## Ubicación local actualizada · 26/09/2026

Traslado autorizado completado a `productos/numerosclaros` dentro de la carpeta
Jacopalas. El enlace de la ruta anterior `numerosclaros` ya se retiró; usar la ubicación canónica.
Se conservaron los archivos, la rama, los commits y los cambios locales existentes.
No se desplegó ni modificó comportamiento del producto durante el traslado.

Abrir este proyecto desde su ubicación canónica. Las referencias operativas se
actualizaron y verificaron antes de retirar los enlaces temporales. El índice general está
en `INDICE.md` de Jacopalas y el registro en `~/Backups/reorganizacion-2026-09-26/`.
Las menciones anteriores a un traslado pendiente son antecedentes; los pendientes
de producto y las verificaciones históricas de abajo conservan sus propios límites.


## Preflight de reorganización · 2026-09-25

Calculadoras financieras para España, con lógica TypeScript, Web Components, web y generación de Google Sheets.

Rama `main`; commit `de1e10b`. El árbol estaba limpio al comenzar esta preparación; el tracking local indicaba `origin/main`, sin consultar aquí cambios remotos.

[README.md](README.md) describe 24 calculadoras agrupadas en universales, España y decisores. El árbol contiene `packages/core`, `packages/widgets`, demos, documentación de fórmulas y `sheets/create_sheets.py`. [package.json](package.json) declara un workspace privado con tareas de build y test; su existencia no acredita que el paquete esté publicado en npm.

El último commit, `de1e10b`, sustituyó emojis por SVG en calculadoras.html y demo.html. Los cambios anteriores añadieron material de Google Sheets y metadatos npm. Existe una configuración de GitHub Pages en [.github/workflows/pages.yml](.github/workflows/pages.yml). Se ha inspeccionado su presencia, sin consultar el resultado remoto del despliegue ni abrir la web.

Hay incoherencias documentales que afectan a la reanudación: el README mantiene las calculadoras como “en desarrollo” y el enlace para copiar la plantilla Sheets apunta a `#`. [sheets/INSTRUCTIONS.md](sheets/INSTRUCTIONS.md) documenta generación mediante OAuth y limitaciones de los cálculos. Los datos fiscales locales incluyen referencias a 2025–2026; esta revisión no valida su vigencia ni recomienda cifras financieras.

El siguiente paso propio es contrastar README, demos y paquetes para fijar qué está implementado, qué está publicado y cuál es la próxima entrega. Verificar una plantilla existente antes de crear otra evita duplicar recursos. La comprobación de npm, Pages o Google Sheets requiere una tarea posterior y no se deduce de botones, badges o archivos generados locales.

Se observaron dependencias y artefactos locales, además de archivos de autenticación por su nombre. No se abrió ni copió su contenido. Un futuro traslado debe conservar los recursos ignorados que sean necesarios, sin incluirlos en Git. La revisión central gestiona esa decisión. No se han instalado dependencias, recalculado hojas, ejecutado tests ni construido paquetes. Los defectos visuales citados en memorias antiguas de otros proyectos necesitarían reproducción actual antes de considerarlos abiertos.

### Verificación de esta preparación

Se revisaron archivos locales y metadatos disponibles. Solo se escribe continuidad; no se han movido carpetas, reparado Git, modificado producto, ejecutado builds o tests, ni hecho commit o push. La sincronización documental se coordina por separado en una rama remota de preparación, manteniendo main sin integrar estos cambios.
