# Entrega técnica · Hito 3

Equipo: Ingrid Paola Dzul Segovia, Jonathan Uriel Che Castillo y Josue Efrain Martin Pool.
Repositorio: https://github.com/josue6martin/tecnm-lenguajes-automatas-2
Fecha de preparación: 2026-11-05. Última verificación: 2026-12-01.
Tag previsto: `v0.3-hito3` (pendiente de aceptación del equipo).

## Alcance y pruebas

TAC y optimización. Consultar README, diseno.md y optimizacion.md.
Comando oficial: `make test-hito3`. Pruebas propias: `make test-propias`.
Evidencia Linux: 15/15 en [CI run 28](https://github.com/josue6martin/tecnm-lenguajes-automatas-2/actions/runs/45434346889)
sobre `5f30935` (2026-11-24); el workflow completo corre `make test-hito1`
a `test-hito4`, `make test` y sanitizer de memoria.
No se atribuye a una sesión anterior ni se declara una presentación realizada.

Verificación local en Windows (2026-12-01, gcc 16.2.0 WinLibs 64 bits):
compilación limpia con `-std=c11 -Wall -Wextra -Werror -O2`;
`test-hito3` 15/15, `test` completo 20/20, pruebas propias 32/32
(incluye el harness `pruebas/dce.c`) y `verificar-windows.ps1` 20/20.
Los dos programas de la demo (`optimizacion.md`) producen la salida `--tac`
documentada: `print 10` y `print 8`/`print 5` plegados.

DoD del Hito 3: `--tac` cubre expresiones, asignaciones, `if/else`, `while` y
`print` con temporales únicos (`_t0`, `_t1`, ...); plegado de constantes
verificado con `tests/tac/01_folding.lj`; eliminación de código muerto
verificada con `pruebas/dce.c`. Faltan la demo de 3 minutos, el cierre por el
equipo y el tag.

## Reparto

La tabla de README propone áreas de revisión para los tres integrantes.
La implementación inicial fue generada con IA a solicitud de Josue.
Revisión humana, commits individuales y aceptación: pendientes del equipo.

## Bitácora C-R-E-O

| Contexto | Rol | Especificación | Output y auditoría |
| :--- | :--- | :--- | :--- |
| Solicitud de completar el proyecto integrador del fork | Asistente de programación | C11, libc, parser manual, gramática original, pruebas sin cambios | Código modular, pruebas y documentación; revisión humana pendiente |
| TAC y optimización | Implementador y verificador automático | Respetar interfaces, modos y códigos del curso | Compilación sin warnings y pruebas Windows descritas en validacion.md; verificar CI Linux |

Correcciones detectadas durante la implementación asistida: el modo exclusivo
`fopen("wx")` no funciona en el CRT antiguo de MinGW; se aisló una compatibilidad
local. Se corrigió la validación de literales positivos fuera de 32 bits.
Se preservó el contenido exacto de las pruebas descargadas. Se agregó análisis
conservador de asignación definida y una prueba específica de dependencias DCE.
Estas son correcciones del asistente; no una auditoría atribuida a los alumnos.

## Cierre por el equipo

- [ ] Leer y aceptar o corregir la implementación, anotando decisiones propias.
- [x] Ejecutar el comando oficial en CI y adjuntar el enlace a su salida.
- [x] Verificar el DoD en Windows (2026-12-01): 15/15 hito 3, 20/20 completo,
      32/32 propias con harness DCE y `verificar-windows.ps1` 20/20.
- [ ] Añadir aportaciones individuales verificables.
- [ ] Registrar avance real, commit y fecha.
- [ ] Ensayar la demo de 3 minutos (guion en `guion-por-integrante-hito3.md`).
- [ ] Crear y subir el tag cuando la entrega esté aceptada.

