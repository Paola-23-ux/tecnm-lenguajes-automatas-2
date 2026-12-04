# Guion por integrante · Hito 3 — comandos y preguntas trampa

> **Nota:** documento de estudio para la defensa del Hito 3. Provisional: se
> ajusta o retira cuando el hito quede entregado y aceptado.

Guion de respaldo para la demo del Hito 3 (TAC y optimización). Cada
integrante sabe **qué ejecutar** y **qué responder** si el docente lo cuestiona.
Práctica previa: `verificar-windows.ps1` (esperado: Windows 20/20),
`python tests\run.py --hito3` (esperado: 15/15) y `python tests\run.py`
(esperado: 20/20).

---

## 0. Preparar la PC de la demo

Desde PowerShell, dentro de `proyecto_integrador/`:

```powershell
gcc -std=c11 -Wall -Wextra -Werror -O2 -o lenguajito.exe src\*.c
Copy-Item lenguajito.exe lenguajito -Force
python tests\run.py --hito3        # 15/15
.\verificar-windows.ps1            # 20/20
```

En Linux / GitHub Codespaces:

```bash
cd proyecto_integrador
make && make test-hito3   # 15/15
make test                 # 20/20 + propias + DCE
```

**Plan B si la PC falla:** el CI verde en GitHub Actions desde el celular.

---

## 1. Ingrid — Plegado de constantes (folding) · 1 minuto

**Comandos:**

```powershell
.\lenguajito.exe tests\tac\01_folding.lj --tac
```
Entrada: `print((2 * 3 + 4) / 2);` → Salida: `print 10`

```powershell
echo print(2 * 3 + 4); > demo1.lj
.\lenguajito.exe demo1.lj --tac
# → print 10
```

**Qué decir:**

- El TAC es **código de tres direcciones**: cada instrucción tiene a lo sumo
  tres partes (destino, operando izquierdo, operando derecho), con temporales
  (`_t0`, `_t1`, ...) y etiquetas (`L1`, `L2`, ...). Es el paso intermedio
  entre el AST y el ensamblador del Hito 4.
- **Plegado de constantes:** si una subexpresión es constante, el compilador
  la calcula en el momento. `2 * 3 + 4` no genera `_t0 = 2 * 3; _t1 = _t0 + 4`
  (eso sería el "antes" conceptual), sino `print 10` directo — el "después".
- Está implementado en `tac.c`, función `expresion()`: cuando la subexpresión
  es constante (`constante()` de `util.c`), se emite un **literal** en vez de
  una operación entre temporales.
- **Las variables NO se reemplazan por constantes** y las condiciones con sus
  saltos se conservan: solo se pliegan subexpresiones 100% constantes.

**Preguntas típicas:**

- *¿Dónde está el plegado?* → `src/tac.c`, en `expresion()`, usando
  `constante()` de `src/util.c`.
- *¿Por qué `print 10` y no `print _t0`?* → porque `2 * 3 + 4` no depende de
  ninguna variable: todo se resuelve en tiempo de compilación.
- *¿Se puede plegar `x * 1`?* → No en esta implementación: `x` no es constante,
  la operación se conserva (plegado conservador, sin reglas algebraicas).

---

## 2. Jonathan — TAC de flujo: if/else y while · 1 minuto

**Comandos:**

```powershell
.\lenguajito.exe tests\validos\03_if.lj --tac
.\lenguajito.exe tests\validos\08_anidado.lj --tac
```

**Qué decir:**

- **Selección** (`if/else`): se evalúa la condición en un temporal, luego
  `ifFalso _t0 goto L1` salta si el temporal vale 0; si no, se ejecuta la rama
  verdadera y un `goto L2` salta al fin; en `L1:` viene la rama falsa.
- **Iteración** (`while`): etiqueta de **inicio** (condición), `ifFalso` al
  **fin**, cuerpo, `goto` al inicio, etiqueta de fin.
- **Temporales únicos:** cada resultado intermedio recibe `_t0`, `_t1`, ...
  sin repetirse (la función `temporal()` verifica que el nombre no exista).
- Las **variables del programa** van con su nombre (`x`, `i`, `j`); los
  temporales solo aparecen para valores intermedios.
- En el while anidado (`08_anidado.lj`) se ven `_t0` a `_t4` y las etiquetas
  `L1..L4` — cada ciclo tiene las suyas.

**Ejemplo de salida (if):**

```text
x = 5
_t0 = x > 3
ifFalso _t0 goto L1
print 1
goto L2
L1:
print 0
L2:
```

**Preguntas típicas:**

- *¿Qué significa `ifFalso`?* → salta a la etiqueta si el operando vale 0
  (la condición es falsa).
- *¿Y si la condición es verdadera?* → no salta: cae a la siguiente
  instrucción (la rama verdadera) y termina con `goto` al fin.
- *¿Quién crea las etiquetas?* → `sentencias()` en `tac.c`, con un contador
  (`etiquetas`) que garantiza que no se repitan.
- *¿Qué pasa con el `else`?* → genera etiqueta extra: una para la rama falsa
  y otra para el fin; sin `else` solo hace falta la de fin.
- *¿Se conserva la precedencia?* → Sí: el AST ya la codifica, el TAC la
  respeta tal cual.

---

## 3. Josue — Eliminación de código muerto (DCE) y verificación · 1 minuto

**Comandos:**

```powershell
python tests\run.py --hito3        # → Hito 3: 15/15
python tests\run.py                # → todos: 20/20
python pruebas\run.py              # → Propias: 32/32 (incluye el harness DCE)
.\verificar-windows.ps1            # → Windows: 20/20
```

**Qué decir:**

- **DCE (eliminación de código muerto):** una instrucción que calcula un
  temporal que **nadie consume** es inútil: se marca `vivo = 0` y no se
  emite al ensamblador. Es una **pasada independiente** (`optimizar_tac()`).
- El harness `pruebas/dce.c` lo prueba directamente:
  1. Crea dos temporales encadenados que **no usa** ninguna impresión →
     ambos se eliminan.
  2. Después conecta la impresión al segundo temporal → **ambos se
     conservan** (porque ahora hay dependencia).
- Verificación: `make test-hito3` (15/15) y `make test` completo (20/20 más
  las 32 propias); el CI de GitHub Actions pasa en Linux con sanitizer
  (`-fsanitize=address,undefined`).

**Preguntas típicas:**

- *¿Cómo sabe qué es código muerto?* → marca como vivas las instrucciones
  cuyo destino se usa (directa o indirectamente) por una salida u otra
  viva; el resto queda `vivo = 0`.
- *¿Qué pasa con `_t0 = 2 * 3` si nadie lo usa?* → se elimina; si algo lo
  usa (una impresión, un salto), se conserva.
- *¿Por qué es seguro eliminarlo?* → porque no tiene efectos observables:
  no imprime ni altera variables.
- *¿Las dos optimizaciones se aplican juntas?* → El plegado ocurre al
  generar; el DCE es una pasada posterior sobre las instrucciones.

---

## 4. Preguntas generales (cualquiera de los tres debe responder)

- **¿Qué es el TAC y por qué existe?**
  > "Es código de tres direcciones: un intermediario entre el AST y el
  > ensamblador. Cada instrucción tiene destino y a lo sumo dos operandos,
  > con temporales y etiquetas. Facilita optimizar (plegado, DCE) antes de
  > bajar a máquina (Hito 4)."

- **¿Cuáles son las dos optimizaciones del hito?**
  > "**Plegado de constantes** (subexpresiones constantes se calculan al
  > compilar: `2*3+4` → `print 10`) y **eliminación de código muerto**
  > (temporales que nadie consume no se emiten)."

- **¿Cuántas funciones hay ahora?**
  > "**61** en 11 archivos `.c`: parser 13, tac 11, semántica 8, util 8,
  > lexer 6, interpretar 5, ast 4, codegen 3, main 2, compilador 1."

- **¿Qué cambió respecto al Hito 2?**
  > "Ya no solo analizamos: **generamos** código intermedio. Se agregó la
  > generación de TAC para todas las construcciones y las dos pasadas de
  > optimización. El parser y la semántica no cambiaron."

- **¿Qué sigue?** → Hito 4: backend real (ensamblador → ELF), `--asm` con
  `readelf` y el binario final.

- **¿Quién hizo qué?** → Ver la tabla de `docs/entrega_hito3.md` y el README;
  cada integrante explica cualquier parte que aparezca ahí.

---

## 5. Los dos programas de la demo (antes/después)

Documentados en [optimizacion.md](optimizacion.md). Los dos se ejecutan con
`--tac` en vivo:

| # | Entrada | "Antes" (conceptual) | Salida real de `--tac` |
| :--- | :--- | :--- | :--- |
| 1 | `print(2 * 3 + 4);` | `_t0 = 2 * 3` / `_t1 = _t0 + 4` / `print _t1` | `print 10` |
| 2 | `int x=1; if(x<3){print(2*4);}else{print(7-2);}` | `_t1 = 2 * 4` / `print _t1` ... | `print 8` y `print 5` plegados |

---

## 6. Antes de presentar (checklist del equipo)

1. `verificar-windows.ps1` en verde (20/20) y `python tests\run.py --hito3`
   (15/15) en la PC de la demo.
2. Los tres ensayaron su minuto en voz alta.
3. Cada quien sabe responder **todas** las preguntas de la sección 4.
4. Actions verde a la mano en el celular (plan B).
5. Tags: `v0.3-hito3` debe apuntar al commit final cuando se acepte la
   entrega (hoy apunta a un commit viejo — pendiente del equipo).
