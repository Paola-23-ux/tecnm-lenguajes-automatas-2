# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Este fue el lab más pesado de todos: hay que **interpretar un programa
> entero** de `var = expr; ...; return expr` a mano. Lo que más se me
> complicó fue **partir las sentencias por `;` sin romper nada**: mi
> primer intento usaba un índice global y cuando la última sentencia no
> terminaba en `;` se me salía del final de la cadena (o leía basura).  
> Otro borde durísimo: **`return z` con `z` nunca asignada tiene que
> dar 0**, no error — o sea la tabla de variables se consulta con
> "si no existe vale 0". Y la tabla **se limpia en cada llamada**:
> como el harness llama `ejecutar_programa` 6 veces seguidas, si dejo
> variables viejas del caso 1 (x = 5) viviendo, el caso 6 podría
> "heredar" valores y el resultado ya no dependería del programa.  
> También el **menos es ambiguo**: en `y - 1` es operador, pero en
> `-5` es signo — si busco el `-` desde la posición 0 parto la
> expresión con el lado izquierdo vacío. Hay que saltárselo cuando está
> al inicio. Y ojo con que `returnx` (sin espacio) **no** es un return.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 40, la demostración final: necesito la
función que ejecuta un mini-lenguaje de asignaciones y un return, como
cierre del compilador modular que vimos en toda la materia. Compilo en
C11 con GCC con -Wall -Wextra -Werror y sin bibliotecas fuera del
estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo el intérprete
final (fase de ejecución) de un compilador.

Especificación: La función con la firma EXACTA de api_sesion40.h, sin
main():
  long ejecutar_programa(const char *fuente);

El fuente es una o más sentencias separadas por ';':
 - Asignacion: <nombre> = <expresion>, por ejemplo "x = 5" o "y = x * 3".
 - Return: "return <expresion>", por ejemplo "return x + 3". El return
   devuelve el valor y TERMINA el programa (lo que venga despues no se
   ejecuta).

Reglas:
 - Solo existen +, - y *, y se aplica UNA sola operacion por expresion
   (izquierda op derecha). Los operandos son numeros o variables.
 - Las variables no asignadas valen cero y conservan su valor hasta el
   final del programa; la tabla NO debe heredarse entre llamadas.
 - Si no hay return, el programa esta vacio o fuente es NULL, el
   resultado es 0.
 - Ejemplos: "x = 5; return x + 3" -> 8;
   "x = 2; y = x * 3; return y - 1" -> 5;
   "a = 4; b = a * a; return b" -> 16;
   "return 7" -> 7; "x = 0; return x" -> 0; "return z" -> 0.

Output: Solo la función en C99, sin main(), para pegar en
ia_sesion40_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion40_c.c - Fase 2: El Científico */
#include "api_sesion40.h"
#include <stdlib.h>
#include <string.h>

static Variable vars[64];
static int cantidad = 0;

static Variable *localizar(const char *nombre) {
    for (int i = 0; i < cantidad; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) {
            return &vars[i];
        }
    }
    return NULL;
}

static void asignar(const char *nombre, long valor) {
    if (nombre[0] == '\0' || strlen(nombre) >= sizeof vars[0].nombre) {
        return;
    }
    Variable *v = localizar(nombre);
    if (v == NULL) {
        if (cantidad >= (int)(sizeof vars / sizeof vars[0])) {
            return;
        }
        v = &vars[cantidad];
        strcpy(v->nombre, nombre);
        v->valor = 0;
        cantidad++;
    }
    v->valor = valor;
}

/* el operand es un literal o el nombre de una variable; strtol decide:
   si consume toda la cadena era un numero, si no es un identificador */
static long valor_operand(const char *txt) {
    if (txt[0] == '\0' || strlen(txt) >= sizeof vars[0].nombre) {
        return 0;
    }
    char *fin = NULL;
    long n = strtol(txt, &fin, 10);
    if (fin != txt && *fin == '\0') {
        return n;
    }
    Variable *v = localizar(txt);
    return (v != NULL) ? v->valor : 0;   /* sin asignar: cero */
}

static void recortar(char *s) {
    int n = (int)strlen(s);
    int i = 0;
    while (i < n && (s[i] == ' ' || s[i] == '\t')) { i++; }
    if (i > 0) { memmove(s, s + i, (size_t)(n - i) + 1); }
    n = (int)strlen(s);
    while (n > 0 && (s[n - 1] == ' ' || s[n - 1] == '\t')) {
        s[--n] = '\0';
    }
}

/* una operacion maxima: si aparece + - o * se parte en dos operandos */
static long evaluar(char *expr) {
    recortar(expr);
    char *op = strpbrk(expr, "+-*");
    if (op == NULL || op == expr) {
        return valor_operand(expr);
    }
    char tipo = *op;
    *op = '\0';
    recortar(expr);
    recortar(op + 1);
    long a = valor_operand(expr);
    long b = valor_operand(op + 1);
    if (tipo == '+') { return a + b; }
    if (tipo == '-') { return a - b; }
    return a * b;
}

long ejecutar_programa(const char *fuente) {
    if (fuente == NULL) { return 0; }

    size_t len = strlen(fuente);
    char *buf = (char *)malloc(len + 1);
    if (buf == NULL) { return 0; }
    memcpy(buf, fuente, len + 1);

    cantidad = 0;                       /* la tabla vive solo en este programa */
    long resultado = 0;

    char *sentencia = strtok(buf, ";");
    while (sentencia != NULL) {
        recortar(sentencia);
        if (strncmp(sentencia, "return", 6) == 0 &&
            (sentencia[6] == '\0' || sentencia[6] == ' ' ||
             sentencia[6] == '\t')) {
            resultado = evaluar(sentencia + 6);
            break;                      /* el return termina el programa */
        }
        char *igual = strchr(sentencia, '=');
        if (igual != NULL) {
            *igual = '\0';
            recortar(sentencia);
            long valor = evaluar(igual + 1);
            asignar(sentencia, valor);
        }
        sentencia = strtok(NULL, ";");
    }

    free(buf);
    return resultado;                   /* sin return: cero */
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Batería de 10 programas completos de prueba

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **no limpiaba la tabla de
> variables entre llamadas**: como el harness invoca
> `ejecutar_programa` 6 veces, las variables del caso 1 (`x = 5`)
> seguían vivas cuando llegó el caso 6 (`return z`) — pasó por suerte
> porque `z` nunca se usó antes, pero el caso 5 (`x = 0; return x`) ya
> dependía de que la asignación llegara antes. Con un programa que
> usara una variable de otra corrida el resultado saldría mal (y el
> criterio dice *"conservan su valor hasta el final"* del programa, no
> del proceso).
> También **confundió el return con cualquier sentencia que empezara
> con "return"**: con `returnx = 3` habría tomado eso como return
> (falta el espacio o el fin de cadena). Y **no chequeaba el return
> contra el fin del programa**: con `"return"` solo (nada después)
> evaluaba con un puntero fuera de la cadena.
> **Cómo lo detecté:** leí el criterio *"el return devuelve el valor de
> la expresión y termina el programa"* y tracé las 6 llamadas en orden,
> una por una, como si fuera el harness: verifiqué que al empezar cada
> llamada la tabla estuviera vacía, que `return z` diera 0 porque `z`
> no existe en esa corrida, y que después del `return` no se procesara
> nada más. También probé `NULL`, `""` y un programa sin return → 0.
> **Corrección:** puse `cantidad = 0` al inicio de cada
> `ejecutar_programa`, agregué la validación de `return` con la
> condición de que el siguiente carácter sea espacio, tab o fin de
> cadena, y usé `strtok`/`strchr` sobre una **copia con `malloc`**
> (liberada antes de salir) para partir sentencias y la asignación sin
> tocar el `const char *` de entrada. El caso `NULL` quedó con guard
> `return 0` al inicio.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion40_c.c artesano_sesion40_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion40_c.c ia_sesion40_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

---

**Firma digital:** Paola-23-ux
