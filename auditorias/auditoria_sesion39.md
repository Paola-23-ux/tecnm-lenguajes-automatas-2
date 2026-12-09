# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más se me complicó fue **el redondeo hacia arriba de los
> bloques de arena**: con división entera `32000 / 4096` me salía `7`
> y el caso esperaba `8`, porque aunque sobren 320 bytes, esos 320
> necesitan **un bloque completo** (la arena no presta pedazos). El
> truco `ceil` sin `math.h` es `(necesidad + bloque - 1) / bloque`,
> pero ojo con que `objetos * tamano` se puede desbordar en `int` con
> entradas grandes — lo pasé a `long`.  
> En `fugas_en_log` el borde fue **"f" solo**: hay 0 reservas y 1
> liberación, eso no es una fuga sino una bitácora **inconsistente** y
> hay que responder `-1`. Si cuento solo `m - f` sin
> checar, el caso 6 me daría -1 "por suerte" pero con `"f f m"` también
> saldría -1 aunque lo correcto sea rechazar por liberar algo que nunca
> existió. Y un token inválido (`"x"`) tiene que rechazar toda la
> bitácora, no contarse como 0.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 39 sobre inspección de tiempos y fugas de
memoria. Necesito dos cosas: calcular cuántos bloques de arena pide un
programa que reserva muchos objetos pequeños, y auditar una bitácora de
malloc/free para saber si queda memoria viva. Compilo en C11 con GCC con
-Wall -Wextra -Werror y sin bibliotecas fuera del estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo el depurador
de memoria de un compilador.

Especificación: Las dos funciones con la firma EXACTA de api_sesion39.h,
sin main():
  int bloques_arena(int objetos, int tamano, int bloque);
  int fugas_en_log(const char *log);

bloques_arena():
 - Cada bloque se llena antes de pedir el siguiente y se reserva el
   bloque COMPLETO aunque sobre espacio: es ceil(objetos * tamano /
   bloque), redondeo hacia arriba.
 - Si no hay objetos devuelve 0 (no se reserva nada).
 - Ejemplos: (1000, 32, 4096) -> 8, (10, 32, 1024) -> 1, (0, 32, 4096) -> 0.

fugas_en_log():
 - Tokens separados por espacios: "m" reserva, "f" libera; cualquier
   otro token invalida la bitacora.
 - Devuelve -1 si hay mas liberaciones que reservas o un token invalido.
 - Devuelve el saldo m - f: 0 = equilibrada, > 0 = fugas vivas.
 - Ejemplos: "m f" -> 0, "m m f" -> 1, "f" -> -1.

Output: Solo las dos funciones en C99, sin main(), complejidad O(n), para
pegar en ia_sesion39_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion39_c.c - Fase 2: El Científico */
#include "api_sesion39.h"
#include <stddef.h>
#include <string.h>

/* una sola cuenta "viva": sube en cada m, baja en cada f y si baja
   de cero la bitacora es inconsistente */
int bloques_arena(int objetos, int tamano, int bloque) {
    if (tamano <= 0 || objetos <= 0 || bloque <= 0) {
        return (objetos <= 0) ? 0 : -1;
    }

    long bytes = (long)objetos * (long)tamano;
    return (int)((bytes + (long)bloque - 1) / (long)bloque);
}

int fugas_en_log(const char *log) {
    if (log == NULL) {
        return -1;
    }

    int vivas = 0;
    const char *p = log;

    for (;;) {
        while (*p == ' ') { p++; }
        if (*p == '\0') { break; }

        if (*p == 'm' && (p[1] == ' ' || p[1] == '\0')) {
            vivas++;
        } else if (*p == 'f' && (p[1] == ' ' || p[1] == '\0')) {
            vivas--;
            if (vivas < 0) {
                return -1;         /* libero sin reservar antes */
            }
        } else {
            return -1;             /* token invalido */
        }
        p++;
    }
    return vivas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **usaba división entera
> directa** (`objetos * tamano / bloque`): con `(1000, 32, 4096)` le
> salía **7** en vez de **8** (caso 1 FALLA) porque se le olvidó el
> redondeo hacia arriba — esos 320 bytes que sobran caben solo si se
> pide un bloque más. Con `(10, 32, 1024)` le salía 0 en vez de 1
> (caso 2 FALLA), casi el peor caso: el programa creería que no necesita
> arena.
> También en `fugas_en_log` **no checaba la inconsistencia**: con `"f"`
> hacía `0 - 1 = -1` y coincidía por casualidad, pero con `"f f m"`
> regresaba -1 como "fuga" cuando en realidad es bitácora inválida; y un
> token raro (`"x"`) lo tomaba como 0 en vez de rechazar.
> **Cómo lo detecté:** leí los criterios (*"redondeo hacia arriba y no
> reserva bloques cuando no hay objetos"* y *"más liberaciones que
> reservas o un token inválido → -1"*) y tracé los 6 casos a mano:
> `32000 / 4096 = 7 con resto → 8`; `320 / 1024 = 0 con resto → 1`;
> objetos 0 → 0; `"m f"` → 0; `"m m f"` → 1; `"f"` → liberación sin
> reserva → -1. También probé `"x"` → -1 y `""` → 0.
> **Corrección:** `bloques_arena` pasó a usar la fórmula `(bytes +
> bloque - 1) / bloque` con `long` para que no se desborde el producto,
> y las guardas `objetos <= 0 → 0` / entradas inválidas → -1. En
> `fugas_en_log` implementé una **sola cuenta "viva"**: sube con `m`,
> baja con `f` y si baja de cero devuelve `-1` de inmediato (liberó sin
> reservar), cualquier token distinto de `m`/`f` de un solo carácter
> devuelve `-1`, y al final devuelve el saldo (0 equilibrada, > 0 fuga).

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion39_c.c artesano_sesion39_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion39_c.c ia_sesion39_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

---

**Firma digital:** Paola-23-ux
