# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más se me complicó fue **saber hasta dónde borrar**: no basta con
> matar lo que sigue al `GOTO`, hay que seguir saltándolo hasta encontrar
> una **etiqueta** (la línea que termina en `:`), porque esa es la única
> forma de volver a entrar. Mi primer intento borraba hasta el final del
> arreglo y se comía el `L1:` y lo que venía después (el caso 2 me salía
> con `l[2]` vacío).  
> Otro detalle: el **compactado es en el mismo arreglo** — escribo cada
> instrucción que sobrevive en `lineas[w]` con un puntero de escritura `w`
> que va más atrás que el de lectura `i`; al final devuelvo `w`, no `n`.
> Si no, el caso 1 me regresaba 5 en vez de 4.  
> Y con la lista vacía (`n = 0`) no se puede entrar al bucle ni tocar
> `lineas`, o se sale del arreglo.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Análisis de flujo tras retornos y gotos |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 29 de optimización de compiladores (Dead Code
Elimination). Recibo un arreglo de hasta n instrucciones TAC en `char
lineas[][64]` y debo compactarlo EN EL MISMO arreglo descartando lo que
nunca se ejecuta, devolviendo cuántas instrucciones quedaron. Compilo en C11
con GCC con -Wall -Wextra -Werror y sin bibliotecas fuera del estándar.

Rol: Que me ayudes como ingeniero de compiladores escribiendo el paso de
eliminación de código muerto del optimizador.

Especificación: La función con la firma EXACTA de api_sesion29.h, sin
main():
  int eliminar_muerto(char lineas[][64], int n);
Reglas:
 - Se recorre con dos punteros: lectura i y escritura w (w <= i); cada
   instrucción que sobrevive se copia a lineas[w] y avanza w.
 - Una línea que termina en ":" es una etiqueta: SIEMPRE es alcanzable, se
   conserva y CANCELA el estado muerto (vuelvo a copiar desde ahí).
 - Al encontrar "GOTO ..." o "RETURN" (prefijo de la línea) se conserva
   esa instrucción y a partir de ahí todo queda MUERTO: se descarta lo que
   sigue hasta la próxima etiqueta.
 - Las etiquetas y las instrucciones alcanzables conservan su orden
   original.
 - Si n <= 0 o lineas es NULL devuelve 0 sin leer nada fuera del arreglo.
 - Devuelve w (las instrucciones que quedaron): 0 para lista vacía.

Output: Solo la función en C99, sin main(), complejidad O(n), lista para
pegar en ia_sesion29_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion29_c.c - Fase 2: El Científico */
#include "api_sesion29.h"
#include <stdio.h>
#include <string.h>

static int es_etiqueta(const char *s) {
    size_t len = strlen(s);
    return (len > 0 && s[len - 1] == ':');
}

static int es_salto(const char *s) {
    return (strncmp(s, "GOTO", 4) == 0) || (strncmp(s, "RETURN", 6) == 0);
}

int eliminar_muerto(char lineas[][64], int n) {
    if (lineas == NULL || n <= 0) { return 0; }

    int w = 0;              /* puntero de escritura (compacta) */
    int muerto = 0;         /* ¿venimos de un GOTO/RETURN sin etiqueta? */

    for (int i = 0; i < n; i++) {
        const char *s = lineas[i];

        if (es_etiqueta(s)) { muerto = 0; }   /* toda etiqueta es viva */
        if (muerto)        { continue; }      /* se descarta */

        if (w != i) {
            memcpy(lineas[w], s, strlen(s) + 1);  /* filas distintas */
        }
        w++;

        if (es_salto(s)) { muerto = 1; }      /* GOTO/RETURN: lo que sigue cae */
    }
    return w;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Eliminación de bloques inalcanzables

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Salida literal del harness (6/6 OK)
```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **marcaba muerto hasta el final del
> arreglo** sin buscar la etiqueta que reanuda el flujo: con
> `{_t0 = 1, GOTO L1, _t1 = 2, L1:, _t2 = 3}` me devolvía `2` en vez de `4`
> y en `l[2]` ya no quedaba `L1:` (casos 1 y 2 FALLA). Con `RETURN` pasaba
> lo mismo (casos 3 y 4).  
> **Cómo lo detecté:** leí el criterio *"Una etiqueta termina en dos puntos
> y siempre es alcanzable: corta la zona muerta"* y tracé el caso 1 a mano:
> `i=0` copia, `i=1` GOTO copia y activa la zona muerta, `i=2` se descarta,
> `i=3` es `L1:` que **reactiva** el flujo y se copia en `w=2`, `i=4` se
> copia → total `4`. También probé `n = 0` → `0` sin tocar memoria.  
> **Corrección:** agregué la bandera `muerto` que solo se limpia cuando la
> línea termina en `:`, hice el compactado con `w != i` antes de copiar y
> dejé el guard `n <= 0 → return 0` al inicio.  Además, al compilar con
> `-Wall -Wextra -Werror` el `gcc` me marcó `argument 4 may overlap
> destination object` en el `snprintf` (GCC no puede garantizar que origen y
> destino sean distintos), así que cambié esa copia por
> `memcpy(lineas[w], s, strlen(s) + 1)`, que sí es segura porque `w` y `i`
> son filas distintas del arreglo. Con eso compiló limpio y salió 6/6.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion29_c.c artesano_sesion29_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion29_c.c ia_sesion29_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

---
**Firma digital:** Paola-23-ux
