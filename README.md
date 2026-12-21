# Rent-A-Hero No.1 — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/dreamcast/rent-a-hero-no-1)**.

La fiesta de bienvenida de la familia Yamada se queda sin comida. Al pedir la cena a domicilio, Taro recibe un regalo que le cambia la vida. El traje le da poderes de superhéroe, pero funciona con pilas y hay que pagar el alquiler. El parche adapta los diálogos, la entrada de nombres, los encargos, los objetos y el correo de la Creamcast a partir del juego japonés.

## Versión 1.0 · En revisión

[Descargar el parche XDELTA](https://github.com/johanderohan/rent-a-hero-no-1-traduccion-es/releases/download/v1.0/Rent-a-Hero-No1.ES.v1.0.xdelta)

- Primera traducción al castellano de Rent-A-Hero No.1 para Dreamcast a partir de la edición japonesa.
- Diálogos de los 42 escenarios, encargos, objetos, ayudas, menús y 184 correos.
- Teclado latino con eñes y tildes, rótulos interactivos y carteles de guardado en castellano.
- Cartelas de cierre y créditos traducidos, incluida la presentación hablada del héroe de alquiler.

## Cómo jugar

1. Parte de una copia propia del GD-ROM japonés HDR-0074 V1.009 en formato BIN/CUE. Conserva una copia intacta de los cuatro archivos.
2. Comprueba que la pista 3 tiene 1.185.760.800 bytes y que su MD5 coincide con el original indicado abajo.
3. Aplica el parche con xdelta3 a «Rent a Hero No.1 (Japan) (Track 3).bin». Guarda el resultado en otra carpeta.
4. Comprueba el MD5 del resultado y conserva el nombre exacto de la pista 3. Copia a esa carpeta el CUE y las pistas 1 y 2 sin modificarlos.
5. Abre el CUE de la nueva carpeta y elige «Nueva partida».

Con xdelta3, desde la carpeta que contiene el parche y los archivos originales, crea primero una carpeta llamada `castellano` y ejecuta este comando.

```sh
xdelta3 -d -s "Rent a Hero No.1 (Japan) (Track 3).bin" "Rent-a-Hero-No1.ES.v1.0.xdelta" "castellano/Rent a Hero No.1 (Japan) (Track 3).bin"
```

Ambas pistas 3 miden 1.185.760.800 bytes. El parche ocupa 4.181.187 bytes.

| Archivo | Algoritmo | Huella |
|---|---|---|
| Pista 3 original japonesa | MD5 | `1164dabac848e8a8ac3f5227c35d47d2` |
| Pista 3 traducida | MD5 | `020cae836e1cdbed56dbcd1256389df2` |
| Parche XDELTA v1.0 | SHA-256 | `91fdd491fb019e29667df2e0c0ffed7014a9c3c18fa1ef6715f9488f5296add2` |

## Pruebas

- Traducción directa del japonés de la edición HDR-0074 V1.009. No hace falta instalar ninguna otra traducción.
- Se han comprobado en el disco traducido 110.014 entradas de los 42 escenarios, correspondientes a 7.173 secuencias distintas, además de 184 correos y 1.908 textos de interfaz.
- En Flycast se ha iniciado una partida con un nombre con tilde y se han probado la fiesta, el pedido por teléfono, la transformación, el primer combate y la vuelta a la historia.
- Se han revisado la Creamcast, la lectura del correo y la aceptación del primer encargo de SECA. La partida guardada en A1 se ha recuperado tanto en la misma sesión como después de reiniciar el emulador.
- Las pruebas dirigidas en Flycast incluyen nueve diálogos largos y la secuencia completa de créditos. Se comprobaron los saltos de página, los 65 grupos de imágenes del cierre y los rótulos del pasaje hablado.
- Se ha repetido la construcción y se ha aplicado el XDELTA a la pista original. Ambos resultados coinciden byte a byte con la pista probada.

## Limitaciones

- La traducción y la revisión se han realizado con asistencia de IA, sin revisión humana independiente. No se ha completado una partida hasta el final ni se ha probado en una Dreamcast física.
- No se han recorrido todas las misiones, tiendas, variantes de los menús, minijuegos ni finales. La mayor parte del guion se ha comprobado mediante controles de estructura y formato.
- Las voces y las canciones se conservan en japonés. Dos cartelas traducen el pasaje hablado de la canción de los créditos. En Flycast, la primera aparece unos 1,5 segundos después de empezar la locución.
- Se conservan los nombres propios, las marcas, los avisos legales y parte de la rotulación del entorno. Pueden quedar textos gráficos en el idioma original.
- Se recomienda empezar una partida nueva. No se ha verificado la compatibilidad con partidas de la edición japonesa.

## Créditos

Traducción y adaptación de johanderohan con asistencia de IA. Se han usado glifos de Liberation Sans, Liberation Mono y Noto Sans. Los [avisos y licencias de las fuentes](https://github.com/johanderohan/rent-a-hero-no-1-traduccion-es/releases/download/v1.0/Licencias.zip) acompañan al parche.

Proyecto de aficionados sin relación oficial con SEGA. El juego y sus marcas pertenecen a sus titulares. La descarga contiene solo el parche y la documentación. Necesitas una copia propia del juego.
