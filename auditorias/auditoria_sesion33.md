# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Register Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Ranuras de derrame y víctima de desalojo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo primero donde la regué fue en **restar de más**: pensé que había que
> reservar ranuras para todos los valores vivos (`12` ranuras con 8
> registros), pero solo se reservan los que **no caben**: `12 - 8 = 4`. Y
> si los vivos caben (`3 < 8`), la respuesta es **0**, no un número
> negativo — ahí tuve que poner el `if` antes de restar.  
> Otro detalle: la heurística de la víctima es **el próximo uso más
> lejano** (el que más tarda en volver), no el más cercano — si elijo al
> revés desalojo el valor que se iba a usar enseguida y pierdo rendimiento.
> Y en **empate** (`{2, 2, 2}`) gana el **índice menor** → `0`; si uso
> `>=` en la comparación me termina quedando el último índice y el caso 5
> FALLA.  
> Y el `NULL` o el arreglo vacío tienen que devolver **-1** (no hay
> víctima), sin desreferenciar nada.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Heurística Belady y dimensionado de pila |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 33 de register spilling. El backend necesita
saber cuántas ranuras de derrame reservar en el marco cuando hay más
valores vivos que registros, y a cuál valor tirar cuando la presión de
registros aprieta. Compilo en C11 con GCC con -Wall -Wextra -Werror y sin
bibliotecas fuera del estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo el asignador de
registros de un compilador (parte de spilling).

Especificación: Dos funciones con la firma EXACTA de api_sesion33.h, sin
main():
  int ranuras_derrame(int vivas, int registros);
  int victima_desalojo(const int *proximos, int n);

ranuras_derrame():
 - Si los valores vivos caben en los registros (vivas <= registros)
   devuelve 0 (no se reserva nada, nunca un número negativo).
 - Si no caben, devuelve la diferencia: vivas - registros
   (12 con 8 registros -> 4; 10 con 8 -> 2; 3 con 8 -> 0).
 - Si registros <= 0, todos los vivos se derraman (vivas > 0 ? vivas : 0).

victima_desalojo():
 - proximos[i] es en cuántas instrucciones se usa por última vez el valor
   i; la víctima es el valor con el PRÓXIMO USO MÁS LEJANO, o sea el que
   tiene el número más grande.
 - En EMPATE gana el índice MENOR (usar comparación estricta para no
   mover el índice).
 - Si proximos es NULL o n <= 0 no hay víctima: devuelve -1.

Output: Solo las dos funciones en C99, sin main(), complejidad O(n), para
pegar en ia_sesion33_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion33_c.c - Fase 2: El Científico */
#include "api_sesion33.h"
#include <stdio.h>
#include <string.h>

int ranuras_derrame(int vivas, int registros) {
    if (vivas <= 0) { return 0; }
    if (registros <= 0) { return vivas; }      /* no hay registros: todo cae */
    if (vivas <= registros) { return 0; }      /* caben: 0 ranuras          */
    return vivas - registros;                 /* solo los que NO caben     */
}

int victima_desalojo(const int *proximos, int n) {
    if (proximos == NULL || n <= 0) { return -1; }   /* sin víctima */

    int mejor = 0;                            /* empate: gana el índice menor */
    for (int i = 1; i < n; i++) {
        if (proximos[i] > proximos[mejor]) {  /* estricto: NO '>=' */
            mejor = i;
        }
    }
    return mejor;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Spilling y heurística de desalojo

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida literal del harness (6/6 OK)
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **desalojaba al valor con el próximo
> uso MÁS CERCANO** (el número más chico, o sea lo contrario de la
> heurística), así que con `{1, 9, 4}` me regresaba `0` en vez de `1` (caso
> 4 FALLA); y usaba `>=` en la comparación, con lo que en `{2, 2, 2}`
> terminaba en el índice `2` en vez de `0` (caso 5 FALLA). En
> `ranuras_derrame` hacía `vivas - registros` sin checar, así que con
> `3 < 8` me daba `-5` en vez de `0` (caso 3 FALLA).  
> **Cómo lo detecté:** leí los criterios (*"el valor con el próximo uso más
> lejano; ante empate gana el índice menor"* y *"si los valores vivos caben
> no se reserva ninguna ranura"*) y tracé los casos a mano: `{1, 9, 4}` →
> el máximo es `9` en la posición `1`; `{2, 2, 2}` → empate, se queda el
> `0`; `ranuras_derrame(3, 8)` → caben → `0`. También probé
> `victima_desalojo(NULL, 0)` → `-1`.  
> **Corrección:** invité la heurística (busco el **máximo** con `>` estricto
> para respetar el empate por índice menor), puse las guardas de
> `ranuras_derrame` antes de restar (`vivas <= registros → 0`,
> `registros <= 0 → vivas`) y dejé el `NULL`/`n <= 0 → -1` al inicio de
> `victima_desalojo`.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion33_c.c artesano_sesion33_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion33_c.c ia_sesion33_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

---
**Firma digital:** Paola-23-ux
