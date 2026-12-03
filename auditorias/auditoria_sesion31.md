# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo primero que me falló fue **el orden de los operandos en x86-64**:
> pensé que era igual que en TAC, pero en AT&T el formato es
> `operación fuente, destino`, o sea `addq %rax, %rbx` significa
> `%rbx = %rbx + %rax`. Eso no afecta la suma pero sí la **resta**: con
> `subq` el orden lo cambia todo.  
> Otro detalle: los nombres de los mnemónicos son `addq`, `subq`, `imulq`
> con la **q** de 64 bits — sin la `q` el ensamblador no reconoce la
> versión que queremos (y el caso 1 esperaba exactamente `addq`, sin
> espacios ni prefijos).  
> En `ejecutar_tac` casi la cago con el **signo**: usé `atoi` a medias y
> con `10 - 25` me salía `10` porque tomaba solo el primer número; hay que
> leer los dos literales **con signo** y aplicar la operación del cuádruplo.
> Y un operador desconocido tiene que devolver `nop`, no cualquier cosa.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Aritmética de 64 bits y mnemónicos AT&T |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 31 de introducción al ensamblador x86-64.
Necesito dos cosas: traducir el operador de un cuádruplo TAC a su mnemónico
AT&T de 64 bits y ejecutar un cuádruplo con la semántica de la CPU.
Compilo en C11 con GCC con -Wall -Wextra -Werror y sin bibliotecas fuera
del estándar.

Rol: Que me ayudes como ingeniero de sistemas que está escribiendo la
etapa de generación de código de un compilador para x86-64.

Especificación: Dos funciones con la firma EXACTA de api_sesion31.h, sin
main():
  const char *mnemonico(char op);
  long ejecutar_tac(const char *tac);

mnemonico():
 - '+' -> "addq", '-' -> "subq", '*' -> "imulq".
 - Cualquier otro operador (incluido '?') -> "nop".
 - Sin prefijos ni sufijos extra: exactamente el mnemónico AT&T.

ejecutar_tac():
 - El cuádruplo tiene la forma "tN = A op B" donde A y B son literales
   decimales CON signo (ejemplos: "t0 = 4 + 5" -> 9,
   "t1 = 10 - 25" -> -15, "t2 = 7 * 6" -> 42).
 - Lee los dos operandos completos (strtol, no atoi a medias) y aplica la
   operación: +, -, * y también / con cuidado de no dividir entre cero.
 - Un cuádruplo mal formado (no coincide el formato, operador desconocido,
   puntero NULL) devuelve 0.

Output: Solo las dos funciones en C99, sin main(), complejidad O(1) por
cuádruplo, para pegar en ia_sesion31_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion31_c.c - Fase 2: El Científico */
#include "api_sesion31.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default:  return "nop";
    }
}

/* devuelve 1 y llena v si s es un entero completo con signo */
static int leer_entero(const char *s, long *v) {
    if (s == NULL || *s == '\0') { return 0; }
    char *fin = NULL;
    long x = strtol(s, &fin, 10);
    if (fin == s || *fin != '\0') { return 0; }
    *v = x;
    return 1;
}

long ejecutar_tac(const char *tac) {
    if (tac == NULL) { return 0; }

    char destino[32], igual[8], op1[32], operador[8], op2[32];
    int n = sscanf(tac, "%31s %7s %31s %7s %31s",
                   destino, igual, op1, operador, op2);
    if (n != 5) { return 0; }                       /* mal formado */
    if (strcmp(igual, "=") != 0) { return 0; }
    if (strlen(operador) != 1) { return 0; }

    long a, b;
    if (!leer_entero(op1, &a) || !leer_entero(op2, &b)) { return 0; }

    switch (operador[0]) {
        case '+': return a + b;
        case '-': return a - b;
        case '*': return a * b;
        case '/': return (b == 0) ? 0 : a / b;
        default:  return 0;
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo de mnemónicos y ejecución de cuádruplos

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida literal del harness (6/6 OK)
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió usaba `sscanf` con `%d` para los
> operandos **sin validar que llegara hasta el final del texto**: con
> `"t1 = 10 - 25"` leía `10` y `25` bien, pero con un cuádruplo pegado
> como `"t0 = 4 + 5basura"` aceptaba basura como si nada, y con `NULL`
> se colgaba. Además no chequeaba que el campo del operador midiera
> exactamente 1 carácter, así que `"t0 = 4 ++ 5"` leía raro.  
> **Cómo lo detecté:** leí el criterio *"Un cuádruplo mal formado vale
> cero"* y probé a mano `ejecutar_tac(NULL)`, `ejecutar_tac("")` y
> `ejecutar_tac("t0 = 4 + 5basura")` — todos tenían que dar `0`. También
> verifiqué el caso 5 (`10 - 25 = -15`): ahí el signo negativo del
> resultado depende de restar bien los dos literales.  
> **Corrección:** usé `strtol` con verificación de `fin` (el texto se lee
> **entero** o se rechaza), comparo `igual == "="` y
> `strlen(operador) == 1` antes de operar, y el guard `tac == NULL → 0`
> está al inicio. `mnemonico` quedó con `switch` devolviendo exactamente
> `addq`/`subq`/`imulq` y `nop` por defecto.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion31_c.c artesano_sesion31_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion31_c.c ia_sesion31_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

---
**Firma digital:** Paola-23-ux
