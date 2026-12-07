# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más se me complicó fue **de dónde sale el 16**: pensé que solo
> contaban las locales + `%rbp`, pero el `call` ya dejó 8 bytes de
> dirección de retorno, así que antes de restar N ya llevamos
> `16 + 8*k` (ret + rbp + los k registros callee-saved). De ahí sale la
> paridad: con **k par** N tiene que ser múltiplo de 16, con **k impar**
> N tiene que quedar en `8, 24, 40...`.
> Mi primer intento siempre redondeaba a múltiplo de 16 y con
> `marco_alineado(8, 1)` me salía 16 en vez de 8 (caso 4 FALLA).
> Otro detalle: N es el **mínimo** que cubre las locales — con
> `(0, 0)` la respuesta es 0, no 16; no hay que "aprovechar" para
> redondear de más. Y los negativos se rechazan con -1 **antes** de
> cualquier cálculo o el `while` nunca sale.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 34 sobre el marco de pila en x86-64. El
prólogo ya empujó %rbp y los k registros callee-saved antes de restar N a
%rsp, y necesito calcular esa N para que cubra las locales y deje %rsp
alineado a 16 bytes según la convención ABI System V. Compilo en C11 con
GCC con -Wall -Wextra -Werror y sin bibliotecas fuera del estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo el backend de un
compilador (la parte que arma el marco de la función).

Especificación: Las dos funciones con la firma EXACTA de api_sesion34.h,
sin main():
  int marco_alineado(int locales, int callee_saved);
  const char *epilogo(void);

marco_alineado():
 - El call deja 8 de dirección de retorno y el prólogo empujó %rbp (8) y
   k callee-saved: antes de restar N ya se llevan 16 + 8*k bytes.
 - N es el MENOR valor que cumpla dos cosas: cubre las locales (N >=
   locales) y deja %rsp en múltiplo de 16 después de restarse.
 - Por paridad de k: con k par N ≡ 0 (mod 16); con k impar N ≡ 8 (mod 16).
 - Ejemplos: (0,0) -> 0, (8,0) -> 16, (24,0) -> 32, (8,1) -> 8.
 - locales o callee_saved negativos se rechazan con -1.

epilogo():
 - Devuelve EXACTAMENTE "leave; ret", sin texto adicional ni saltos de
   línea.

Output: Solo las dos funciones en C99, sin main(), complejidad O(1), para
pegar en ia_sesion34_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion34_c.c - Fase 2: El Científico */
#include "api_sesion34.h"

/* bytes ya ocupados antes de restar N: ret(8) + rbp(8) + k callee-saved */
static int ocupado_antes(int callee_saved) {
    return 16 + 8 * callee_saved;
}

int marco_alineado(int locales, int callee_saved) {
    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    int base = ocupado_antes(callee_saved);
    int n = locales;

    /* residuo en [0,16): cuanto falta para volver a multiple de 16 */
    int residuo = (base - n) % 16;
    if (residuo < 0) {
        residuo += 16;
    }
    if (residuo != 0) {
        n += 16 - residuo;
    }
    return n;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **redondeaba siempre a múltiplo
> de 16 sin tomar en cuenta los callee-saved**: con `(8, 1)` me daba `16`
> y el caso esperaba `8` (caso 4 FALLA). Es que se olvidó de que con
> `k` registros empujados el residuo de `%rsp` es de 8 y no de 0, o sea
> con k par N ≡ 0 (mod 16) y con k impar N ≡ 8 (mod 16).
> También la primera versión **no checaba los negativos**: con
> `(-1, 0)` entraba al ciclo de redondeo con un valor negativo y no
> devolvía `-1` (caso 5 FALLA). Y con `(0, 0)` le daba `16` en vez de `0`
> porque redondeaba aunque las locales valieran 0 (caso 1 FALLA).
> **Cómo lo detecté:** leí los criterios (*"devuelve la N mínima que
> cubre las locales y deja %rsp en múltiplo de 16"*) y tracé `(8,1)` a
> mano: `16 + 8*1 = 24`, me faltan 0 para estar alineado y encima tiene
> que ser ≥ 8 → `8`. Y `(24,0)`: `16 - 24` deja residuo `8` → sube a
> `32`.
> **Corrección:** puse las guardas `locales < 0 || callee_saved < 0 → -1`
> al inicio, calculé el residuo con `(base - n) % 16` **normalizándolo a
> [0,16)** para que funcione aunque `n > base`, y arranco `n` desde
> `locales` para que nunca se quede debajo de lo que hay que cubrir.
> `epilogo()` quedó con el literal exacto `"leave; ret"`.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion34_c.c artesano_sesion34_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion34_c.c ia_sesion34_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

---
**Firma digital:** Paola-23-ux
