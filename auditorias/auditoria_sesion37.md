# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Ingrid Paola Dzul Segovia  
**Matrícula:** 24531350  
**Track:** [ C | Rust ]  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más se me complicó fue **la regla de "no escribir nada" cuando
> no cabe**: mi primer intento iba pegando línea por línea directo en
> `salida` y si el buffer se quedaba corto a la mitad dejaba el texto a
> medias (con el buffer de 16 bytes salía `.text` a medio escribir y el
> caso 6 FALLA porque además no regresaba -1).  
> La solución fue **dos pasadas**: primero calcular el tamaño exacto
> (`.text` + `.globl nombre` + `nombre:` + prólogo + `movq $ret, %rax` +
> `leave` + `ret`, cada uno con su `\n`) y solo si `cap` alcanza para eso
> más el `\0` final, escribir.  
> Otro detalle: el `\n` va **en cada pieza**, no solo al final — si se me
> olvida el salto tras `pushq %rbp`, el ensamblador `as` leería la
> siguiente instrucción pegada y el pipeline se rompería. Y el número del
> retorno puede ser negativo: sin manejar el signo a mano el `movq $-7, %rax`
> salía mal formado.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contexto: Estoy en la sesión 37, donde conecto el frontend con el TAC y
el backend: mi función tiene que generar el texto ensamblador de una
función completa. Compilo en C11 con GCC con -Wall -Wextra -Werror y sin
bibliotecas fuera del estándar.

Rol: Que me ayudes como ingeniero de sistemas escribiendo el backend de
un compilador (la parte que emite el .s).

Especificación: La función con la firma EXACTA de api_sesion37.h, sin
main():
  int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);

La salida debe contener, cada pieza en su propia línea terminada en \n:
  .text
  .globl <nombre>
  <nombre>:
  pushq %rbp
  movq %rsp, %rbp
  movq $<retorno>, %rax
  leave
  ret

Reglas:
 - Si nombre o salida es NULL, o si cap no alcanza para TODO el texto
   (más el '\0'), se devuelve -1 y NO se escribe ni un byte en salida
   (nada de salida a medias).
 - Si todo cabe, se escribe la función completa y se devuelve 0.
 - El retorno es un int que puede ser negativo.
 - Ejemplos: emitir_funcion("main", 7, b, 512) -> 0 con
   ".globl main", "pushq %rbp" y "movq $7, %rax" presentes;
   emitir_funcion(NULL, 7, b, 512) -> -1;
   emitir_funcion("main", 7, b, 16) -> -1.

Output: Solo la función en C99, sin main(), para pegar en
ia_sesion37_c.c.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion37_c.c - Fase 2: El Científico */
#include "api_sesion37.h"
#include <stddef.h>
#include <stdio.h>
#include <string.h>

/* arma la funcion completa en un buffer temporal y solo la copia si
 * entera (con su '\0') cabe en el destino: si no, no se toca salida. */
int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    char tmp[1024];
    int n;

    if (nombre == NULL || salida == NULL || cap <= 0) {
        return -1;
    }

    n = snprintf(tmp, sizeof tmp,
                 ".text\n"
                 ".globl %s\n"
                 "%s:\n"
                 "pushq %%rbp\n"
                 "movq %%rsp, %%rbp\n"
                 "movq $%d, %%rax\n"
                 "leave\n"
                 "ret\n",
                 nombre, nombre, retorno);

    if (n < 0 || (size_t)n + 1 > (size_t)cap) {
        return -1;                 /* buffer chico: nada se escribe */
    }

    memcpy(salida, tmp, (size_t)n + 1);
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera propuesta que me devolvió **escribía directo en `salida`
> sin validar el espacio antes**: con el buffer de 16 bytes iba pegando
> línea por línea, dejaba el texto cortado a la mitad y encima no
> regresaba `-1` (caso 6 FALLA). La cláusula *"si falta espacio no se
> escribe nada"* la pasó por alto por completo.
> También la primera versión **no checaba `nombre == NULL`**: con
> `emitir_funcion(NULL, ...)` se colgaba en `strlen(NULL)` en vez de
> devolver `-1` (caso 5 FALLA, y era además lectura con puntero nulo).
> **Cómo lo detecté:** leí el criterio *"Si falta espacio en el buffer o
> algún puntero es NULL, no se escribe nada y se devuelve -1"* y probé el
> caso extremo del buffer de 16 bytes a mano: el texto completo de
> `main` ocupa como 90 bytes, así que 16 jamás alcanza → tiene que ser
> `-1` sin tocar el buffer. También tracé `NULL` y verifiqué que el
> puntero de salida quedara intacto.
> **Corrección:** reescribí con un **buffer temporal de 1024 bytes**:
> primero se arma toda la función ahí con `snprintf`, se compara
> `(n + 1) > cap` y solo si cabe se hace un `memcpy` a `salida`. Así el
> destino nunca recibe datos parciales. Puse las guardas de `NULL` y
> `cap <= 0` al inicio, y el caso de la capacidad quedó validado contra
> la longitud real del texto, no contra un número fijo.

---

## 5. Corrida real desde Colab (evidencia)

Ejecutado en Google Colab con `gcc -std=c11 -Wall -Wextra -Werror`, sin
avisos ni errores de compilación.

**Fase 1 — El Artesano** (`!gcc ... harness_sesion37_c.c artesano_sesion37_c.c -o test_artesano && ./test_artesano`):
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

**Fase 2 — El Científico** (`!gcc ... harness_sesion37_c.c ia_sesion37_c.c -o test_ia && ./test_ia`):
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

---

**Firma digital:** Paola-23-ux
