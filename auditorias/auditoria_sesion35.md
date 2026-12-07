# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo primero donde la regué fue en **el orden de los registros**: pensé
> que seguían el orden alfabético o el de los `.S` que vi en internet, pero
> el System V es `%rdi, %rsi, %rdx, %rcx, %r8, %r9` — `%rcx` va
> **después** de `%rdx` y los dos últimos son de 8 y 9, no 6 y 7.
> Otro detalle: los enteros y los flotantes llevan **contador
> independiente**: `%xmm0..%xmm7` son 8 registros aparte, no "los que
> sobren". Por eso `en_pila(7, 3)` da **0**: van 4 enteros (caben en 6) y
> 3 flotantes (caben en 8), no se manda nada a la pila aunque el total sea
> 7.  Si mezclo los contadores en uno solo, ese caso me sale 1.  Y el
> caso `en_pila(8, 0)` = 2 solo se entiende si resto primero: 8 enteros
> menos los 6 del banco → 2 en la pila. También el índice 6 de enteros ya
> es **"pila"** (el séptimo) — con un `array[6]` sin checar el índice me
> salía basura en vez del texto.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Paso de argumentos ABI System V (6 enteros / 8 xmm) |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 35 sobre el paso de argumentos en x86-64
bajo la convención ABI System V. Necesito dos cosas: decir en qué
registro va cada argumento según su posición y tipo, y contar cuántos
argumentos terminan en la pila porque su banco de registros ya se llenó.
Compilo en C11 con GCC con -Wall -Wextra -Werror y sin bibliotecas fuera
del estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo la etapa de
generación de código de un compilador.

Especificación: Las dos funciones con la firma EXACTA de api_sesion35.h,
sin main():
  const char *registro_argumento(int indice, char tipo);
  int en_pila(int total, int flotantes);

registro_argumento():
 - tipo 'e' (enteros y punteros): 0 -> "%rdi", 1 -> "%rsi", 2 -> "%rdx",
   3 -> "%rcx", 4 -> "%r8", 5 -> "%r9".
 - tipo 'f' (float y double): 0 -> "%xmm0" ... 7 -> "%xmm7".
 - El séptimo entero (indice 6) y el noveno flotante (indice 8) ya no
   tienen registro: devuelven "pila". Índices negativos también.
 - Cualquier tipo distinto de 'e' y 'f' devuelve "pila".

en_pila(total, flotantes):
 - Los enteros son total - flotantes y se cuentan aparte de los
   flotantes (registros independientes).
 - enteros que exceden los 6 + flotantes que exceden los 8.
 - Ejemplos: en_pila(8, 0) -> 2 (8 enteros, 6 caben); en_pila(7, 3) -> 0
   (4 enteros y 3 flotantes, todo cabe).
 - total <= 0 devuelve 0.

Output: Solo las dos funciones en C99, sin main(), complejidad O(1), para
pegar en ia_sesion35_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion35_c.c - Fase 2: El Científico */
#include "api_sesion35.h"
#include <stddef.h>

static const char *ENTEROS[6]   = {"%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9"};
static const char *FLOTANTES[8] = {"%xmm0", "%xmm1", "%xmm2", "%xmm3",
                                   "%xmm4", "%xmm5", "%xmm6", "%xmm7"};

const char *registro_argumento(int indice, char tipo) {
    if (tipo == 'f') {
        if (indice < 0 || indice > 7) { return "pila"; }
        return FLOTANTES[indice];
    }
    if (tipo == 'e') {
        if (indice < 0 || indice > 5) { return "pila"; }
        return ENTEROS[indice];
    }
    return "pila";
}

/* cuenta por separado lo que cada banco no alcanza a cubrir */
int en_pila(int total, int flotantes) {
    int enteros = total - flotantes;
    int en_pila_enteros = (enteros - 6 > 0) ? (enteros - 6) : 0;
    int en_pila_flotantes = (flotantes - 8 > 0) ? (flotantes - 8) : 0;
    return en_pila_enteros + en_pila_flotantes;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **contaba enteros y flotantes en
> un solo contador**: hacía `total - 6` directo, así que con
> `en_pila(7, 3)` me salía **1** en vez de **0** (caso 6 FALLA), porque
> no separaba que van 4 enteros y 3 flotantes a bancos distintos. Con
> `en_pila(8, 0)` ahí sí le salía 2 por suerte.  También en
> `registro_argumento` no validaba el rango y con el índice `6` de
> enteros se iba fuera del arreglo de 6 posiciones (caso 4 FALLA y
> además era lectura fuera de límites).
> **Cómo lo detecté:** leí los criterios (*"los enteros y los flotantes
> que exceden su banco"* y *"El séptimo entero o el noveno flotante ya no
> recibe registro"*) y tracé `(7, 3)`: `7 - 3 = 4` enteros (≤ 6) y 3
> flotantes (≤ 8) → **0**. Y `(8, 0)`: `8 - 0 = 8` enteros → `8 - 6 = 2`.
> También probé el índice 6 y un índice negativo → `"pila"` en ambos.
> **Corrección:** separé los dos bancos en tablas distintas con su propia
> validación de rango (`> 5` para enteros, `> 7` para flotantes) y
> reescribí `en_pila` como la suma de dos excedentes,
> `(enteros - 6 > 0) + (flotantes - 8 > 0)`, cada uno con su guard para
> no regresar números negativos.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion35_c.c artesano_sesion35_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion35_c.c ia_sesion35_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

---
**Firma digital:** Paola-23-ux
