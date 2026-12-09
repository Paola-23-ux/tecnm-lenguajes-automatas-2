# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador `as` y enlazador `gcc`  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más se me complicó fue **el recorte de 8 bits del código de
> salida**: pensé en hacer `retorno % 256` y con `42` y `256` me salía
> bien, pero con `-1` me regresaba **-1** en vez de 255 — en C el `%` de
> negativos conserva el signo y el SO no hace eso, el SO solo mira los
> últimos 8 bits (`-1` en complemento a dos es `11111111` → 255).  
> Para `simbolos_sin_resolver` el borde fue **separar los tokens
> bien**: `"printf:U malloc:U main:T"` tiene 3 tokens pero solo 2 acaban
> en `:U`; si busco `":U"` a ciegas con `strstr` cuento mal cuando hay
> espacios dobles o la cadena empieza con espacio. También `""` tiene que
> dar 0 sin que el puntero se me salga del final de la cadena.  
> Y un detalle tonto: un token como `"U"` solo o `":U"` al final sin
> nada antes — el `largo >= 2` es lo que evita contar basura.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 38 sobre el ensamblador as y el enlazador
gcc. Necesito dos cosas: reproducir el código de salida que el sistema
operativo le entrega al invocar un programa (el $? de la terminal) y
contar los símbolos indefinidos de la tabla que produce nm antes de
enlazar. Compilo en C11 con GCC con -Wall -Wextra -Werror y sin
bibliotecas fuera del estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo las utilidades
de enlazado de un toolchain.

Especificación: Las dos funciones con la firma EXACTA de api_sesion38.h,
sin main():
  int codigo_salida(int retorno_main);
  int simbolos_sin_resolver(const char *tabla);

codigo_salida():
 - Devuelve retorno_main & 0xFF: se recortan a 8 bits sin signo.
 - Ejemplos: 42 -> 42, 256 -> 0, -1 -> 255 (no -1: el SO lee los
   últimos 8 bits en complemento a dos).

simbolos_sin_resolver():
 - La tabla es una cadena de tokens separados por espacios; cada token
   termina en ":U" (indefinido) o ":T" (definido).
 - Solo se cuentan los tokens terminados EXACTAMENTE en ":U".
 - Tabla vacía -> 0; "main:T" -> 0; "printf:U malloc:U main:T" -> 2.
 - NULL -> 0 (o el valor que consideres seguro, nunca crash).

Output: Solo las dos funciones en C99, sin main(), complejidad O(n), para
pegar en ia_sesion38_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion38_c.c - Fase 2: El Científico */
#include "api_sesion38.h"
#include <stddef.h>
#include <string.h>

/* recorta a 8 bits: para negativos el cast a unsigned deja los bits
   en complemento a dos, que es exactamente lo que ve el SO */
int codigo_salida(int retorno_main) {
    unsigned int bits = (unsigned int)retorno_main;
    return (int)(bits & 0xFFu);
}

static int termina_en_u(const char *ini, const char *fin) {
    int len = (int)(fin - ini);
    return len >= 2 && strncmp(fin - 2, ":U", 2) == 0;
}

int simbolos_sin_resolver(const char *tabla) {
    if (tabla == NULL) {
        return 0;
    }

    int cuenta = 0;
    const char *p = tabla;

    while (*p != '\0') {
        while (*p == ' ') { p++; }              /* espacios de mas */
        const char *ini = p;
        while (*p != '\0' && *p != ' ') { p++; }
        if (p > ini && termina_en_u(ini, p)) {
            cuenta++;
        }
    }
    return cuenta;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **hacía `retorno % 256` en entero
> con signo**: con `42` y `256` pasaba, pero con `-1` me regresaba
> `-1` en vez de `255` (caso 3 FALLA). En C el resto de un negativo
> conserva el signo, mientras que el SO solo recorta a 8 bits sin
> signo.
> También **contaba los `:U` con `strstr` sobre toda la cadena**, sin
> respetar los límites de token: con `"printf:U malloc:U main:T"`
> a veces cuadra por accidente, pero un token como `"x:U:U"` o
> espacios dobles le desbalanzaban el conteo, y con la cadena vacía
> le quedaba un puntero al final intentando leer.
> **Cómo lo detecté:** tracé los 6 casos a mano antes de confiar:
> `42 → 42`, `256 → 0` (256 en binario es `1 0000 0000`, sobran 16
> bits → 0), `-1 → 255` (todos los bits encendidos → `1111 1111`). Para
> la tabla conté token por token: `"printf:U"` ✅, `"malloc:U"` ✅,
> `"main:T"` ❌ → 2; `""` → 0; `"main:T"` → 0. También probé un token
> `"U"` suelto y un `NULL`.
> **Corrección:** `codigo_salida` pasó a hacer `((unsigned int)retorno)
> & 0xFFu` — el cast a `unsigned` deja los bits en complemento a dos y
> la máscara se queda solo con los 8 que lee el SO. Y `simbolos_sin_resolver`
> la reescribí con **recorrido manual de tokens**: salto espacios, marco
> `ini`, avanzo hasta el siguiente espacio o el `\0` y solo cuento si el
> token mide ≥ 2 y sus dos últimos caracteres son `:U`, con `NULL` → 0.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion38_c.c artesano_sesion38_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion38_c.c ia_sesion38_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

---

**Firma digital:** Paola-23-ux
