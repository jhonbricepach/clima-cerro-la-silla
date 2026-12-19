# Clima Cerro La Silla

Meteograma de cinco días para el cerro La Silla (29,25° S · 70,74° O · 2294 m),
al estilo de los meteogramas de toda la vida, con el cielo del momento animado
arriba.

Una sola página, sin dependencias y sin nada que compilar: `index.html` y nada más.

## Qué muestra

**Arriba, el cielo de ahora.** No es un adorno suelto: el sol y la luna van por su
arco según el amanecer y el ocaso reales del día, las nubes derivan hacia donde
sopla el viento y a la velocidad que sopla, son más y más densas cuanta más
nubosidad hay, y la lluvia o la nieve caen solo si de verdad está cayendo algo.

**Abajo, el meteograma**, en tres franjas:

| Franja | Qué trae |
|---|---|
| Temperatura | la curva, las bandas verdes de fondo, la máxima y la mínima de cada día, y el icono del tiempo |
| Nubes y lluvia | la nubosidad por altura, de 0 a 14 km, y las barras de precipitación en mm |
| Viento | la velocidad en celeste, las rachas en gris y la dirección en flechas |

Las bandas amarillas son las horas de luz; las blancas, la noche. La línea roja
punteada es el momento actual y avanza sola. La franja marrón de la segunda
caja es el propio cerro, a 2294 m dentro de esos 14 km.

Sobre el meteograma se mueven un reflejo en la curva, unas gotas dentro de las
barras y un temblor en las flechas. Eso **es adorno**: las curvas, las barras y
las flechas están donde dicen los datos y no se mueven de ahí.

## De dónde salen los datos

De [Open-Meteo](https://open-meteo.com/), promediando tres modelos: ECMWF IFS
(0,25°), GFS y CMA GRAPES. Se piden en una sola llamada y vienen con el nombre
del modelo pegado a cada variable.

Dos cosas no se promedian:

- **El código del tiempo**, porque no es un número sino una etiqueta. El promedio
  entre «despejado» (0) y «tormenta» (95) daría «niebla» (48), que no es ni lo
  uno ni lo otro. Se toma el del primer modelo.
- **La dirección del viento**, porque es un ángulo. El promedio recto entre 350°
  y 10° da 180°, justo al revés. Se promedian las componentes del vector.

Si la llamada a los tres modelos falla, se pide el modelo único de Open-Meteo.
Los datos se refrescan solos cada media hora.

## En el celular

El meteograma es ancho a propósito: en pantalla chica se arrastra de lado, y al
abrir queda a la vista la hora actual. La escala de la izquierda va encima y no
se mueve, para que no te quedes mirando curvas sin saber de cuánto son.

## Correr esto en tu máquina

No hace falta servidor, pero conviene uno para que el navegador no bloquee la
llamada a Open-Meteo:

```
python -m http.server 8801
```

Y abrir <http://localhost:8801/>.
