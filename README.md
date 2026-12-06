# Compilador del lenguaje de configuración de chips: Proyecto 3 (MIPS)

Compilador para un lenguaje imperativo ligero, orientado a la configuración de chips en sistemas empotrados. Hace el análisis léxico, sintáctico y semántico, genera código intermedio de tres direcciones y lo traduce a código MIPS (.asm) que se ejecuta en QtSpim.

Proyecto 3 de Compiladores e Intérpretes, Semestre II 2026.

## Requisitos

- Java JDK 14 o superior (el JDK completo, no solo el JRE).
- JFlex 1.9.1 y CUP 11b con su runtime (los .jar están en `programa/tools`).
- QtSpim para ejecutar el .asm.

## Compilación y ejecución

Desde la carpeta `programa`:

```
javac --release 14 -cp "tools\*" -d out src\App.java src\GeneradorAnalizadores.java
java -cp "out;tools\*" src.App tests\validos\algoritmos.txt
```

`App` genera el scanner y el parser con JFlex y CUP solo si cambiaron, compila el resto y ejecuta el análisis. Los argumentos opcionales son el archivo fuente, el CSV de tokens, la tabla de símbolos y el código intermedio. Si el archivo no tiene errores, el código MIPS se escribe en la carpeta `salida` con el nombre del fuente y la extensión `.asm`.

## Ejecutar el resultado

En QtSpim: File, Reinitialize and Load File, abrir el `.asm`, abrir Window, Console y ejecutar con F5. 

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `programa/src` | Código Java, `scanner.flex` y `parser.cup` (paquetes tabla, semantico, codigo y mips) |
| `programa/tools` | Herramientas JFlex y CUP |
| `programa/tests` | Programas de prueba válidos, inválidos y de funcionalidad |
| `documentacion` | Documentación escrita del proyecto |

## Autores

Luis Trejos Rivera y Roymar Castillo Carvajal.
