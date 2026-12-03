# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Temporales a ranuras de pila y pool de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más se me complicó fue **la fórmula del desplazamiento**: es
> `-8 * (N + 1)`, o sea `t0 → -8`, `t1 → -16`, `t7 → -64`. Yo primero
> había hecho `-8 * N` y con `t0` me salía `0`, que es donde empieza la
> dirección de retorno — ahí meto el temporal encima de la pila equivocada.
> El `+ 1` es porque la ranura 0 la ocupa la dirección de retorno.  
> Otro detalle: **validar el nombre** — tiene que ser `t` seguido SOLO de
> dígitos; `"x"` devuelve `0`, pero también `"t"` solo o `"t1a"` o
> `"t1x"` tienen que valer `0`, no algo raro. Casi me voy con
> `atoi(temporal + 1)` que con `""` se porta mal.  
> Y en el pool de registros el orden es fijo `%rax, %rbx, %r10, %r11` (no
> se salta de `%rbx` a `%rcx`) y del índice 4 en adelante es `"ninguno"`
> — también con índices negativos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Asignación directa temporales-registros |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 32 de asignación de registros. El backend
necesita dos tablas: la ranura de pila de cada temporal (cada temporal tN
ocupa 8 bytes) y el pool de registros de trabajo con los que se carga,
opera y almacena. Compilo en C11 con GCC con -Wall -Wextra -Werror y sin
bibliotecas fuera del estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo el asignador de
registros de un compilador x86-64.

Especificación: Dos funciones con la firma EXACTA de api_sesion32.h, sin
main():
  int slot_temporal(const char *temporal);
  const char *registro_de_trabajo(int indice);

slot_temporal():
 - Cada temporal tN ocupa 8 bytes y su desplazamiento es -8 * (N + 1):
   t0 -> -8, t1 -> -16, t7 -> -64.
 - Un nombre inválido devuelve 0: NULL, no empieza por 't', no trae
   dígitos después de la 't', o trae algo que no sea dígito
   ("x" -> 0, "t" -> 0, "t1a" -> 0). Solo "t" + dígitos es válido.

registro_de_trabajo():
 - El pool, en orden, es: 0 -> "%rax", 1 -> "%rbx", 2 -> "%r10",
   3 -> "%r11".
 - Del índice 4 en adelante (y cualquier índice negativo) -> "ninguno".

Output: Solo las dos funciones en C99, sin main(), complejidad O(1), para
pegar en ia_sesion32_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion32_c.c - Fase 2: El Científico */
#include "api_sesion32.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int slot_temporal(const char *temporal) {
    if (temporal == NULL || temporal[0] != 't') { return 0; }
    if (temporal[1] == '\0') { return 0; }        /* solo la 't' */

    for (const char *p = temporal + 1; *p != '\0'; p++) {
        if (*p < '0' || *p > '9') { return 0; }   /* no es dígito */
    }

    long n = strtol(temporal + 1, NULL, 10);
    return (int)(-8 * (n + 1));                   /* ranura de 8 bytes */
}

const char *registro_de_trabajo(int indice) {
    switch (indice) {
        case 0:  return "%rax";
        case 1:  return "%rbx";
        case 2:  return "%r10";
        case 3:  return "%r11";
        default: return "ninguno";                /* >= 4 o negativo  */
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Desplazamientos y pool de registros

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida literal del harness (6/6 OK)
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió hacía `return -8 * (n + 1)` sin
> **validar el nombre**: con `"x"` hacía `atoi("x" + 1)` sobre un
> puntero fuera del texto esperado y devolvía `-8` en vez de `0` (caso 3
> FALLA), y con `NULL` se colgaba. También con `"t"` sin dígitos me daba
> `-8` en vez de `0`.  
> **Cómo lo detecté:** leí el criterio *"Un nombre que no sea t seguido de
> dígitos se considera inválido y vale cero"* y probé a mano `slot_temporal`
> con `"x"`, `"t"`, `"t1a"` y `NULL` — todos tenían que dar `0`. Para `t7`
> verifiqué la fórmula: `-8 * (7 + 1) = -64` (el `+ 1` porque la ranura 0
> es la dirección de retorno).  
> **Corrección:** puse guard al inicio (`NULL` o sin `'t'` → `0`), recorrí
> el nombre confirmando que todos los caracteres después de `t` son
> dígitos antes de llamar a `strtol`, y dejé `registro_de_trabajo` con
> `switch` donde el `default` cubre el índice `4` y los negativos con
> `"ninguno"`.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion32_c.c artesano_sesion32_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion32_c.c ia_sesion32_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

---
**Firma digital:** Paola-23-ux
