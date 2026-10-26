# Técnico

**Responsable:** Enzo Simón (Dev Lead), con Pablo Queno como technical artist

## Stack

| Herramienta | Para qué |
|---|---|
| Unity 6 + URP | Motor; URP rinde bien en consolas, sobre todo en Switch |
| GitHub + Git LFS | Control de versiones; LFS para modelos y texturas |
| DOTween | Animaciones por código: estantes, puertas, UI, feedback |
| Cinemachine | Cámara en primera persona con opciones anti-mareo |
| Input System | Controles remapeables y soporte de joystick |
| Yarn Spinner | Diálogos de clientes según su memoria |
| Unity Localization | Textos preparados para traducción |
| ProBuilder | Blockout del local |

**Ramas:** `main` (estable) y `develop` (integración). Todo pull request lo revisa otra persona antes de entrar a `develop`.

## Prototipo

- **Tipo:** funcional en gray-box, sin arte final.
- **Qué valida:**
  1. Cortar el pelo en primera persona con mallas: que se sienta táctil y satisfactorio.
  2. Reacción y memoria del cliente: si el resultado no es lo que pidió, se enoja, y lo recuerda la próxima vez.
- **Criterio de éxito:** en un playtest, los jugadores entienden sin explicación que el cliente recuerda lo que pasó.

## Viabilidad técnica

| Feature | Complejidad | Riesgo |
|---|---|---|
| Pelo cortable y teñible con mallas | Alta | Alto: el mayor riesgo técnico; lo lidera Pablo |
| Memoria de clientes y boca a boca | Media | Medio: lógica sencilla, el riesgo es de balance |
| Diálogos dinámicos | Media | Medio: depende del volumen de líneas |
| Economía, empleados y ciclo día/noche | Media | Bajo: patrón conocido del género |
| Sucursales por menú | Baja | Bajo |
| Port a consolas | Alta | Medio: lo cubre Whitethorn; cuidamos el rendimiento desde URP |

**Sigue en riesgo después del prototipo:** la tintura (mezcla de color y daltonismo), la escala del sistema de diálogos y el rendimiento en Switch.
