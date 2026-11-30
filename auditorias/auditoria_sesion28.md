# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)

**Reto:** Plegado de constantes e identidades matemáticas.

> La principal dificultad fue identificar cuándo los operandos eran números enteros o variables. También fue necesario verificar el operador matemático y evitar las divisiones entre cero. Se utilizaron condiciones if y las funciones sscanf, strcmp y snprintf. Para completar esta implementación se utilizó asistencia de IA.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal

| Elemento C-R-E-O | Definición Técnica |
|---|---|
| Contexto (C) | Lenguaje C, compilador GCC y optimización de expresiones matemáticas. |
| Rol (R) | Ingeniero de software especializado en compiladores. |
| Especificación (E) | Implementar el plegado de constantes, simplificar identidades matemáticas y evitar divisiones entre cero. |
| Output (O) | Código funcional compatible con la API y el Test Harness. |

### 2.2 Prompt Estructurado

```text
Actúa como ingeniero de software especializado en
compiladores.

Implementa una función llamada plegar() en lenguaje C
que permita simplificar operaciones matemáticas entre
constantes.

Respeta la firma establecida en api_sesion28.h.
Utiliza switch y una función auxiliar para identificar
números enteros.

Simplifica las sumas, restas, multiplicaciones y
divisiones de constantes. Aplica la identidad x + 0
y evita realizar divisiones entre cero.

Conserva las expresiones que no puedan simplificarse.
Utiliza snprintf para almacenar el resultado.

El código debe ser compatible con el Test Harness
y no debe incluir una función main().
```

Este prompt es una reconstrucción estructurada de los
requerimientos utilizados durante la actividad.

---

## 3. Código Devuelto por el Modelo

```c
#include "api_sesion28.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static int es_entero(const char *texto, long *valor) {
    char *fin;
    *valor = strtol(texto, &fin, 10);
    return fin != texto && *fin == '\0';
}

void plegar(char *dst, int cap, const char *res,
            const char *op, const char *a, const char *b) {

    long x, y, resultado;
    int valido = 1;

    if (es_entero(a, &x) && es_entero(b, &y)) {
        switch (op[0]) {
            case '+':
                resultado = x + y;
                break;
            case '-':
                resultado = x - y;
                break;
            case '*':
                resultado = x * y;
                break;
            case '/':
                if (y != 0)
                    resultado = x / y;
                else
                    valido = 0;
                break;
            default:
                valido = 0;
        }

        if (valido) {
            snprintf(dst, cap, "%s = %ld", res, resultado);
            return;
        }
    }

    if (strcmp(op, "+") == 0 && strcmp(b, "0") == 0) {
        snprintf(dst, cap, "%s = %s", res, a);
    }
    else if (strcmp(op, "+") == 0 && strcmp(a, "0") == 0) {
        snprintf(dst, cap, "%s = %s", res, b);
    }
    else {
        snprintf(dst, cap, "%s = %s %s %s", res, a, op, b);
    }
}
```

### Análisis de complejidad

**Complejidad temporal: O(n).**

Depende de la longitud de las cadenas que se procesan
para identificar los operandos y generar el resultado.

**Complejidad espacial auxiliar: O(1).**

Se utiliza una cantidad fija de variables y no se
reserva memoria dinámica.

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)

**Pruebas ejecutadas:** Plegado de constantes e identidades.

- [x] Casos proporcionados superados correctamente.
- [ ] Ausencia de accesos fuera de límites verificada mediante herramientas especializadas.
- [x] Complejidad teórica revisada.
- [x] Compilación sin errores ni advertencias.

### 4.1 Pruebas del Artesano

**Comando de compilación y ejecución:**

```bash
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion28_c.c artesano_sesion28_c.c -o test_artesano && ./test_artesano
```

**Resultados obtenidos:**

```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===

Caso              Esperado          Obtenido          Resultado

[1] 3 + 5         _t0 = 8           _t0 = 8           OK
[2] 2 * 3         _t0 = 6           _t0 = 6           OK
[3] 7 - 10        _t0 = -3          _t0 = -3          OK
[4] x + 0         _t0 = x           _t0 = x           OK
[5] x + y         _t0 = x + y       _t0 = x + y       OK
[6] 10 / 0        _t0 = 10 / 0      _t0 = 10 / 0      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

### 4.2 Pruebas del Científico

**Comando de compilación y ejecución:**

```bash
!gcc -std=c11 -Wall -Wextra -Werror harness_sesion28_c.c ia_sesion28_c.c -o test_ia && ./test_ia
```

**Resultados obtenidos:**

```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===

Caso              Esperado          Obtenido          Resultado

[1] 3 + 5         _t0 = 8           _t0 = 8           OK
[2] 2 * 3         _t0 = 6           _t0 = 6           OK
[3] 7 - 10        _t0 = -3          _t0 = -3          OK
[4] x + 0         _t0 = x           _t0 = x           OK
[5] x + y         _t0 = x + y       _t0 = x + y       OK
[6] 10 / 0        _t0 = 10 / 0      _t0 = 10 / 0      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

### 4.3 Comparación de resultados

| Caso de prueba | Artesano | Científico |
|---|---|---|
| Suma de constantes | OK | OK |
| Multiplicación de constantes | OK | OK |
| Resta de constantes | OK | OK |
| Identidad x + 0 | OK | OK |
| Expresión con variables | OK | OK |
| División entre cero | OK | OK |
| Total de pruebas | 6/6 | 6/6 |
| Porcentaje de éxito | 100% | 100% |

### 4.4 Comparación de implementaciones

| Característica | Artesano | Científico |
|---|---|---|
| Estructura de control | if | switch |
| Conversión de números | sscanf | strtol |
| Tipo de dato | int | long |
| Funciones auxiliares | No utiliza | Utiliza es_entero() |
| Complejidad temporal | O(n) | O(n) |
| Complejidad espacial auxiliar | O(1) | O(1) |
| Pruebas superadas | 6/6 | 6/6 |

### Reporte Crítico

> Durante la ejecución del código del Científico se
> presentó un error debido a que el nombre del archivo
> no coincidía con el solicitado por el Test Harness.
> Este problema se solucionó cambiando el nombre del
> archivo a ia_sesion28_c.c.
>
> Después de realizar la corrección, ambas
> implementaciones superaron las seis pruebas.
>
> La diferencia principal es que el Artesano utiliza
> condiciones if y la función sscanf, mientras que
> el Científico utiliza switch, strtol y una función
> auxiliar para identificar números enteros.
>
> No se encontraron errores de lógica en las pruebas
> realizadas. Sin embargo, no se evaluaron posibles
> desbordamientos aritméticos con valores extremos.

---

**Firma digital:** Paola-23-ux
