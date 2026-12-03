# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC y Optimizador End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traducción de AST a TAC con plegado de constantes  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Este es el Hito 3 y se nota: hay que juntar lo de la sesión 22 (AST → TAC)
> con el plegado de constantes. Lo que más se me complicó fue **decidir qué
> regresar**: cada nodo tiene que devolver un *string* que es o un literal
> plegado (`"6"`, `"45"`) o un temporal (`"_t0"`), y solo si es temporal se
> emite línea. En mi primer intento emitía la línea del `2 * 3` antes de
> plegarla y me salía `_t0 = x + _t1` con una línea de más (caso 1).  
> Otro detalle: los **identidades** — `x + 0` no genera instrucción y el
> resultado es el literal `x`; `x * 1` igual; `x * 0` vale `0`. Si no las
> manejo, el caso 6 me emite una línea y el `resultado` sale `_t0` en vez
> de `x`.  
> Y la trampa gorda: **no se pliega la división entre cero** — ahí hay que
> dejar que la instrucción se emita y llegue al backend. También el contador
> de temporales es **uno solo para todo el árbol**, no uno por nivel.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Plegado de constantes y semántica de identidad |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 30 (Hito 3), generando TAC optimizado de punta a
punta desde un AST. Recibo la raíz de un árbol donde cada Nodo trae tipo
('N' número, 'V' variable, 'B' binario), operador, valor y punteros a
izq/der. Debo emitir SOLO las instrucciones necesarias (plegando
constantes), escribir en resultado el literal o temporal final, y devolver
el número de líneas. Compilo en C11 con GCC con -Wall -Wextra -Werror y sin
bibliotecas fuera del estándar.

Rol: Que me ayudes como ingeniero de compiladores escribiendo la etapa de
optimización (constant folding) integrada con la generación de TAC.

Especificación: La función con la firma EXACTA de api_sesion30.h, sin
main():
  int generar_tac_opt(const Nodo *raiz, char lineas[][64], int max,
                      char *resultado, int cap);
Reglas (recursión postorden, UN contador de temporales compartido):
 - Cada nodo devuelve una expresión: o un literal plegado ("6", "45") o un
   temporal ("_t0").
 - Hoja N o V: devuelve su valor, no emite línea.
 - Subárbol con las DOS hojas numéricas: se calcula en compilación, NO
   emite línea y devuelve el literal (ejemplo: 2 * 3 -> "6").
 - Identidades sin operación: x + 0 y 0 + x devuelven "x"; x * 1 y
   1 * x devuelven "x"; x * 0 y 0 * x devuelven "0".
 - NO se pliega una división entre cero: se emite la instrucción y que la
   vea el backend.
 - Operando mixto (variable con constante, o temporal): se emite UNA línea
   "_tK = izq op der" con snprintf de 64 y se devuelve "_tK".
 - resultado (con su cap) recibe el último valor: el literal plegado o el
   temporal final. Ejemplos: "x + 2 * 3" -> lineas[0] = "_t0 = x + 6" y
   resultado = "_t0"; (2+3)*(4+5) -> 0 líneas y resultado = "45".
 - Respeta max: nunca escribas más de max líneas. raiz NULL devuelve 0.

Output: Solo la función (más helpers) en C99, sin main(), para pegar en
ia_sesion30_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion30_c.c - Fase 2: El Científico */
#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static char buf[64];   /* un solo buffer: aqui viaja la expresion de cada nodo */

/* devuelve 1 y llena v si el texto es un entero completo */
static int es_entero(const char *s, long *v) {
    if (s == NULL || *s == '\0') { return 0; }
    char *fin = NULL;
    long x = strtol(s, &fin, 10);
    if (fin == s || *fin != '\0') { return 0; }
    if (v != NULL) { *v = x; }
    return 1;
}

static const char *traducir(const Nodo *n, char lineas[][64], int max,
                            int *nlineas, int *contador) {
    if (n == NULL) { return "0"; }

    if (n->tipo == 'N' || n->tipo == 'V') {
        snprintf(buf, sizeof buf, "%s", n->valor);
        return buf;
    }

    char izq[64], der[64];
    traducir(n->izq, lineas, max, nlineas, contador);
    snprintf(izq, sizeof izq, "%s", buf);
    traducir(n->der, lineas, max, nlineas, contador);
    snprintf(der, sizeof der, "%s", buf);

    long a, b;
    int na = es_entero(izq, &a);
    int nb = es_entero(der, &b);

    /* plegado: las dos hojas numéricas (nunca entre cero) */
    if (na && nb) {
        if (n->op == '/' && b == 0) { /* no se pliega: cae al backend */ }
        else {
            long r = 0;
            switch (n->op) {
                case '+': r = a + b; break;
                case '-': r = a - b; break;
                case '*': r = a * b; break;
                case '/': r = a / b; break;
                default:  r = 0;     break;
            }
            snprintf(buf, sizeof buf, "%ld", r);
            return buf;
        }
    }

    /* identidades */
    if (n->op == '+' && strcmp(der, "0") == 0) { snprintf(buf, sizeof buf, "%s", izq); return buf; }
    if (n->op == '+' && strcmp(izq, "0") == 0) { snprintf(buf, sizeof buf, "%s", der); return buf; }
    if (n->op == '*' && strcmp(der, "1") == 0) { snprintf(buf, sizeof buf, "%s", izq); return buf; }
    if (n->op == '*' && strcmp(izq, "1") == 0) { snprintf(buf, sizeof buf, "%s", der); return buf; }
    if (n->op == '*' && (strcmp(der, "0") == 0 || strcmp(izq, "0") == 0)) {
        snprintf(buf, sizeof buf, "0"); return buf;
    }

    /* operando mixto: hay que emitir la instrucción */
    if (*nlineas >= max) { return "_t?"; }
    char t[16];
    snprintf(t, sizeof t, "_t%d", (*contador)++);
    snprintf(lineas[*nlineas], 64, "%.10s = %.20s %c %.20s",
             t, izq, n->op, der);   /* precisiones: cabe en 64 sin truncar */
    (*nlineas)++;
    snprintf(buf, sizeof buf, "%s", t);
    return buf;
}

int generar_tac_opt(const Nodo *raiz, char lineas[][64], int max,
                    char *resultado, int cap) {
    if (resultado != NULL && cap > 0) { resultado[0] = '\0'; }
    if (raiz == NULL || lineas == NULL || max <= 0 || resultado == NULL || cap <= 0) {
        return 0;
    }
    int nlineas = 0, contador = 0;
    traducir(raiz, lineas, max, &nlineas, &contador);
    snprintf(resultado, (size_t)cap, "%s", buf);
    return nlineas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Expresiones anidadas con plegado de constantes

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida literal del harness (6/6 OK)
```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **emitía las dos líneas de `2 * 3` y
> `x + _t0`**, o sea no plegaba nada: el caso 1 esperaba `_t0 = x + 6` y me
> salía `_t0 = x + _t1` con `resultado = _t1`; y el caso 5 (`todo
> constante`) me regresaba `2` líneas y `resultado = _t2` en vez de `0` y
> `45` (casos 1, 4 y 5 FALLA). Además con `x + 0` emitía una línea en vez
> de devolver `x` (caso 6 FALLA).  
> **Cómo lo detecté:** leí los criterios (*"Un subárbol constante se
> sustituye por su valor y no genera instrucciones"* y *"las identidades
> x + 0, x * 1 y x * 0 se resuelven sin generar una operación"*) y tracé el
> caso 5 a mano: `(2+3)*(4+5)` → izq pliega a `5`, der a `9`, y la raíz
> pliega a `45` sin emitir nada. También verifiqué la regla *"No pliegues
> una división entre cero"*: ahí sí se emite la instrucción.  
> **Corrección:** hice que cada nodo **devuelva su expresión** (literal o
> temporal) y solo emita línea cuando hay un operando mixto; puse el pliegue
> antes de emitir, las identidades con `strcmp`, un **único contador de
> temporales** compartido en toda la recursión y el guard `*nlineas >= max`.  
> Ya con el `gcc -Wall -Wextra -Werror` me marcaron dos cosas más: los
> parámetros `resultado` y `cap` que le pasaba a `traducir` **no se usaban
> dentro** (`-Wunused-parameter`), así que los quité de esa función y los
> dejé solo en `generar_tac_opt`, que es donde de verdad se llena el
> resultado; y el `snprintf(lineas[...], 64, "%s = %s %c %s", ...)` me dio
> `format-truncation` porque GCC no puede probar que los operandos quepan en
> 64 bytes — lo resolví poniendo precisiones explícitas
> (`%.10s = %.20s %c %.20s`), que suman como máximo 56 caracteres y así
> compila limpio y sale 6/6.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion30_c.c artesano_sesion30_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion30_c.c ia_sesion30_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

---
**Firma digital:** Paola-23-ux
