# TT6 · R1 para S2400

Sintetizador de seis operadores. FBavg permite elegir entre la muestra anterior y la media de dos muestras en la realimentación del operador 6.

[Compilación e instalación](../README.md) · [Mediciones R1](TT6-resultados.txt)

## Prueba de escucha

1. Empieza con Gain a −12 dB y volumen de escucha bajo. Pon Algo en 10 (AdditiveAll), Lvl1 a Lvl5 a cero, Rat6 a 1, Lvl6 a 0,8, Sust a 0,8 y OpMode en 0 (FM). Toca una nota sostenida.
2. Sube Feedbk desde cero hasta 0,5 y después hasta 1. Compara FBavg apagado y encendido en la página 8. Apagado usa la muestra anterior del operador 6. Encendido usa la media de las dos anteriores y suele suavizar los agudos.
3. Repite con OpMode 1 (Ring) y 2 (Fold). En Ring, algunos ajustes alcanzaron el límite de salida incluso a −6 dB. Baja Gain si hace falta. Ring conserva la portadora al sumar uno a la modulación de amplitud.
4. Prueba acordes y secuencias con muchos mensajes MIDI. El instrumento sigue teniendo ocho voces. La lectura de eventos recorre directamente el bloque LV2 y conserva el orden y la posición temporal de los mensajes.

## Panel

| Página | A | B | C | D |
|---|---|---|---|---|
| 1 | Algo | Rat1 | Lvl1 | Dec1 |
| 2 | Rat2 | Lvl2 | Dec2 | Rat3 |
| 3 | Lvl3 | Dec3 | Rat4 | Lvl4 |
| 4 | Dec4 | Rat5 | Lvl5 | Dec5 |
| 5 | Rat6 | Lvl6 | Dec6 | Attack |
| 6 | Sust | Rel | Feedbk | OpMode |
| 7 | Cutoff | Reso | LFOrat | LFOdep |
| 8 | Drive | Gain | Vel | FBavg |

## Diseño y comprobaciones

TT6 es un sintetizador propio de seis operadores. La ruta de realimentación es independiente por voz y funciona en los 16 algoritmos y los tres modos. Fan3 mantiene como portadoras los operadores 2 a 6 y el operador 1 modula 2, 3 y 4. Esto corrige la descripción de la versión anterior conservando la mezcla. Los 31 mandos originales mantienen sus índices. FBavg ocupa el puerto 34 y viene apagado.

Dos compilaciones idénticas para Linux ARM64. En QEMU a 48 kHz se compararon 4096 muestras por canal de la nota MIDI 81 con Rat6 a 2, Lvl6 a 0,8 y Sust a 0,85. Con Feedbk a cero hubo cancelación exacta frente al binario anterior en las 48 combinaciones de algoritmo y modo. Con 0,5 y 1 cambió el audio en todas. Para Feedbk a 1, la energía media desde 12 kHz respecto al total pasó de 51,5 % a 41,6 % en FM, de 44,7 % a 1,0 % en Ring y de 30,8 % a 3,0 % en Fold al activar FBavg. Son resultados de este ajuste concreto. En Ring el pico llegó a 1 con ambas variantes.

A 44,1 y 48 kHz se probaron bloques con 255, 256 y 257 eventos, con inicio y fin de nota en la última posición de bloques sucesivos. La primera muestra audible apareció una muestra después del inicio MIDI y todas las notas se extinguieron. También se comprobó el fallo de reserva de memoria y el reintento con una copia instrumentada.

En [el registro de medidas](TT6-resultados.txt) cada línea ALGO recoge modo, algoritmo, Feedbk, pico y proporción de energía alta con una muestra, seguidos de pico y proporción con FBavg activo. La referencia usada en la comparación fue TT6.so con SHA-256 dc2204c3ce4be3cd582f7db1060b80bd7d57c8312615a1544acb733178860a64.

Falta comprobar el panel, la escucha y el consumo de CPU en la S2400 física.

Código base [TTplugs/TT6](https://github.com/TTplugs/TT6/tree/9d6c8c880eeadd8e8af432bf0ea4228f316c9df8).
