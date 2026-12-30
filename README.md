# TT6 · LV2 para S2400

Sintetizador de seis operadores. FBavg permite elegir entre la muestra anterior y la media de dos muestras en la realimentación del operador 6.

[Panel y prueba de escucha](docs/TT6.md) · [Mediciones R1](docs/TT6-resultados.txt)

> En los patches guardados con Feedbk distinto de cero, la realimentación cambia el sonido. Pon Feedbk a cero para recuperar el comportamiento anterior.

## Compilación e instalación

En Linux ARM64 con GNU Make, GCC, G++, pkg-config y las cabeceras de desarrollo LV2, ejecuta desde una copia limpia del repositorio

```sh
make -j1 all
```

Las carpetas `.lv2` se encuentran en la raíz del proyecto. Copia al directorio de plugins de la tarjeta la carpeta de cada plugin que quieras probar con su biblioteca `.so`, `manifest.ttl` y el otro archivo `.ttl`. Guarda la versión anterior fuera de la ruta de búsqueda para evitar duplicar la URI. Vuelve a escanear los plugins y empieza con el volumen bajo.

## Comprobaciones

Los binarios ARM64 de R1 se probaron en QEMU a 44,1 y 48 kHz. Las guías recogen los ajustes de escucha y las mediciones. Queda por comprobar el panel, el sonido y el consumo de CPU en la S2400 física.

## Algorithm list

```
00 Stack         op1 -> op2 -> op3 -> op4 -> op5 -> op6 (carrier)
01 DoubleStack   op1->op2->op3 (c)  +  op4->op5->op6 (c)
02 Triple2       (op1->op2 c) + (op3->op4 c) + (op5->op6 c)
03 YStack        (op1,op2) -> op3 -> op4 -> op5 -> op6 (c)
04 Branch        op1 -> {op2,op3,op4} all carriers, op5->op6 (c)
05 Fan3          op1 -> {op2,op3,op4}, ops 2..5 carriers
06 Diamond       (op1,op2)->op3, (op3,op4)->op5, ops 5,6 carriers
07 Pair3         (op1->op2 c) + (op3->op4 c) + op5 c + op6 c
08 PyramidA      op1 -> {op2,op3}, (op2,op3)->op4 -> op5 -> op6 (c)
09 PyramidB      op1->op3, op2->op4, (op3,op4)->op5 -> op6 (c)
10 AdditiveAll   6 carriers, no FM
11 OneMod5       op1 modulates ops 2..6 (all carriers)
12 TwoMod4       (op1,op2) modulate ops 3..6 (all carriers)
13 Bell          op1->op2 -> op3 c, op4->op5 c, op6 c
14 EPiano        (op1,op2)->op3 c, (op4,op5)->op6 c
15 Drone         6 carriers, op5 -> op6 (subtle)
```

## Starter patches

A few combinations that work well as starting points:

- **Plucked Tine**: ALGO=07, OP1 ratio=1.0 level=0.9 decay=1500,
  OP3 ratio=14.0 level=0.5 decay=300, OP_MODE=FM, SUSTAIN=0,
  FILTER_Cutoff=12000.

- **Bell**: ALGO=13, OP2 ratio=3.5 level=0.8 decay=2000,
  OP5 ratio=7.0 level=0.7 decay=1500, OP_MODE=FM, SUSTAIN=0,
  FILTER_Cutoff=18000.

- **Warm Pad**: ALGO=10 (additive), all OP levels 0.3-0.6, all decays >5000,
  SUSTAIN=0.7, ATTACK=400, RELEASE=1500, LFO_Rate=0.5, LFO_Depth=0.2.

- **Metallic Lead**: ALGO=11, OP1 ratio=4.99 level=0.6 decay=8000,
  OP_MODE=RingMod, FEEDBACK=0.3, FILTER_Cutoff=8000, FILTER_Res=0.4.

- **Wavefolded Bass**: ALGO=04, OP1 ratio=1.0 level=1.0 decay=8000,
  OP_MODE=WaveFold, OP2-OP4 ratios 0.5/1.0/1.5 levels 0.7/0.5/0.3,
  DRIVE=0.3, FILTER_Cutoff=2000.

## DX7 to TT6 converter

The converter has been moved to the standalone repository: https://github.com/TTplugs/TT6_Converter.

## License

GPL-2.0-only. See `LICENSE`.

[README de la versión anterior](https://github.com/TTplugs/TT6/blob/9d6c8c880eeadd8e8af432bf0ea4228f316c9df8/README.md)
