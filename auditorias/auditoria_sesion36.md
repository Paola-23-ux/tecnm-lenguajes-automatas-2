# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más se me complicó fue **que el mismo operador tiene dos
> saltos distintos**: `<` es `jl` con signo pero `jb` sin signo, y si no
> distingo el flag que se mira genero código que compara mal los
> números negativos. Me lo pasé con la tabla: `jl, jle, jg, jge` de un
> lado y `jb, jbe, ja, jae` del otro, y `je`/`jne` son iguales para los
> dos casos porque la igualdad no depende del signo.
> Otro detalle: en `evaluar_salto` tengo que devolver **1 o 0** como las
> banderas de `cmp`, no un `long` cualquiera — si hago `return a < b;`
> eso ya es 1/0 en C, pero si me equivoco de operador me regresa falso
> y lo más feo es que el harness lo vería como FALLA silenciosa.
> Y el borde: un operador desconocido tiene que dar `nop` en
> `salto_para` y **falso (0)** en `evaluar_salto`, nada de "aprovechar"
> para asumir `<`. También `NULL` hay que checarlo o se colga
> comparando.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 36 sobre comparaciones y saltos
condicionales en x86-64. Después de emitir un `cmp` tengo que elegir el
salto correcto según si los operandos se tratan con signo o sin él, y
también necesito evaluar la comparación como lo haría la CPU. Compilo en
C11 con GCC con -Wall -Wextra -Werror y sin bibliotecas fuera del
estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo la etapa de
generación de código de un compilador.

Especificación: Las dos funciones con la firma EXACTA de api_sesion36.h,
sin main():
  const char *salto_para(const char *operador, int con_signo);
  int evaluar_salto(const char *operador, long a, long b);

salto_para():
 - Operadores válidos: <, <=, >, >=, == y !=.
 - Con signo: "<" -> "jl", "<=" -> "jle", ">" -> "jg", ">=" -> "jge".
 - Sin signo: "<" -> "jb", "<=" -> "jbe", ">" -> "ja", ">=" -> "jae".
 - Igualdad y diferencia NO cambian: "==" -> "je", "!=" -> "jne"
   (con_signo no influye).
 - Operador desconocido (o NULL) -> "nop".

evaluar_salto():
 - Devuelve 1 si la comparación es verdadera, 0 si no, igual que las
   banderas de cmp: ("<", 3, 5) -> 1, (">=", 5, 5) -> 1,
   ("!=", 7, 7) -> 0.
 - Operador desconocido o NULL -> 0 (comparación desconocida: falso).

Output: Solo las dos funciones en C99, sin main(), complejidad O(1), para
pegar en ia_sesion36_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion36_c.c - Fase 2: El Científico */
#include "api_sesion36.h"
#include <string.h>

static int es_igual(const char *a, const char *b) {
    return (a != NULL) && (strcmp(a, b) == 0);
}

const char *salto_para(const char *operador, int con_signo) {
    if (es_igual(operador, "==")) { return "je"; }
    if (es_igual(operador, "!=")) { return "jne"; }

    if (con_signo) {
        if (es_igual(operador, "<"))  { return "jl"; }
        if (es_igual(operador, "<=")) { return "jle"; }
        if (es_igual(operador, ">"))  { return "jg"; }
        if (es_igual(operador, ">=")) { return "jge"; }
    } else {
        if (es_igual(operador, "<"))  { return "jb"; }
        if (es_igual(operador, "<=")) { return "jbe"; }
        if (es_igual(operador, ">"))  { return "ja"; }
        if (es_igual(operador, ">=")) { return "jae"; }
    }

    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    if (es_igual(operador, "<"))  { return (a <  b) ? 1 : 0; }
    if (es_igual(operador, "<=")) { return (a <= b) ? 1 : 0; }
    if (es_igual(operador, ">"))  { return (a >  b) ? 1 : 0; }
    if (es_igual(operador, ">=")) { return (a >= b) ? 1 : 0; }
    if (es_igual(operador, "==")) { return (a == b) ? 1 : 0; }
    if (es_igual(operador, "!=")) { return (a != b) ? 1 : 0; }
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **usaba `jl`/`jle`/`jg`/`jge`
> aunque `con_signo` fuera 0**, o sea ignoraba por completo la bandera:
> con `salto_para("<", 0)` me regresaba `jl` en vez de `jb` (caso 2
> FALLA).  También le faltó el `!=`: en `salto_para` no lo contemplaba y
> me devolvía `nop`, y en `evaluar_salto("!=", 7, 7)` me daba 1 en vez
> de 0 porque comparaba al revés (caso 6 FALLA).
> **Cómo lo detecté:** leí el criterio *"con signo se usan jl, jle, jg y
> jge; sin signo, jb, jbe, ja y jae; igualdad y diferencia no cambian"*
> y armé la tabla a mano antes de programar: 6 operadores × 2 modos.
> Verifiqué los 6 casos del harness trazándolos: `<` con signo → `jl`,
> sin signo → `jb`, `==` → `je` siempre; `3 < 5` → 1, `5 >= 5` → 1,
> `7 != 7` → 0. También probé `salto_para("?", 1)` → `"nop"` y
> `evaluar_salto(NULL, 1, 2)` → `0`.
> **Corrección:** saqué `je` y `jne` **antes** del `if (con_signo)`
> (porque no dependen del signo), puse los dos ramos completos de
> operadores relacionales, agregué el helper `es_igual` que también checa
> `NULL` (evita el segfault de `strcmp` con puntero nulo) y en
> `evaluar_salto` cada rama devuelve explícitamente `1` o `0` con el
> `return 0` final para los desconocidos.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion36_c.c artesano_sesion36_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion36_c.c ia_sesion36_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

---
**Firma digital:** Paola-23-ux
