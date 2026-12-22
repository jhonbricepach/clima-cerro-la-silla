# Clima Cerro La Silla

Meteograma de cinco días para el cerro La Silla (29,25° S · 70,74° O · 2294 m),
al estilo de los meteogramas de toda la vida.

Una sola página, sin dependencias y sin nada que compilar: `index.html` y la lámina
de iconos, `iconos.webp`.

## Qué muestra

**El meteograma**, en tres franjas:

| Franja | Qué trae |
|---|---|
| Temperatura | la curva, las bandas de color de fondo, la máxima y la mínima de cada día, y el icono del tiempo arriba |
| Nubes y lluvia | la nubosidad por altura, de 0 a 14 km, y las barras de precipitación en mm |
| Viento | la velocidad en celeste, las rachas en gris y la dirección en flechas |

Las bandas de color de la primera franja son **escala absoluta**: el verde oscuro
quiere decir frío y el naranja calor, siempre los mismos grados. Antes el color se
estiraba entre la mínima y la máxima de la semana, así que el mismo verde significaba
13 grados un día y 24 otro, que es justo lo que uno no quiere de un color.

El **eje de alturas no es lineal**: 0, 1,5, 3,5, 6, 9 y 14 km repartidos parejo en
pantalla, como en los meteogramas clásicos. Los primeros kilómetros, que es donde pasa
casi todo y donde está el cerro, valen más. Por eso la franja marrón ocupa casi un
tercio de la caja y no una rayita.

Las bandas amarillas son las horas de luz; las azul oscuro con estrellas, la noche (con nubes sobre el 50 % las
estrellas de arriba se apagan). La línea roja
punteada es el momento actual y avanza sola. La franja marrón de la segunda
caja es el propio cerro, a 2294 m dentro de esos 14 km.

Abajo hay una marca en **cada hora**, y el número en todas las que entren sin
pisarse: cada tres horas en pantalla angosta, cada una si sobra ancho. El número
va en el borde de la hora, no en el centro de su columna, para que el «00» quede
justo sobre la raya que parte los días.

### Claro y oscuro

Sigue el modo del celular o del computador, y el botón de arriba lo cambia y lo recuerda.
Los colores del gráfico están en `TEMAS`; los de la página, en las variables de CSS.

### Los iconos

Uno cada cinco a ocho horas, y los cortes se ponen **donde cambia el cielo**, no a horas
fijas: así cada icono queda encima de la nube dibujada que le toca. El dibujo, los iconos
y el "nubes %" del texto salen de la misma tabla (`tablaNubes`). De la lluvia, la nieve y
el viento manda la hora más intensa del tramo, no el promedio. Arriba va el cielo; sobre el cerro, lo que cae y, si no cae nada, el viento.

| Qué | Cortes |
|---|---|
| Lluvia (mm/h) | débil desde 0,1 · moderada desde 2,5 · fuerte desde 7,6 |
| Nieve | si es el 70 % o más de lo que cae; fuerte desde 1 cm/h · aguanieve entre 25 y 70 % |
| Tormenta posible | código 95 o más en algún modelo, o precipitación con CAPE de 300 J/kg o más |
| Granizo · lluvia helada | códigos 96 y 99 · códigos 56, 57, 66 y 67 |
| Racha (km/h) | brisa · viento desde 20 · manga desde 40 · manga estirada desde 60 |
| Cielo (% de nubes) | 10 · 50 · 75, los mismos cortes de los grises; cubierto se oscurece solo si hay nube baja o media |
| Temperatura | copo a 0° o menos · termómetro azul hasta 3° · rojo desde 30° |

De noche el icono lleva **la luna en la fase de esa fecha** (`fase`, fórmula corta de
Meeus) y delante la nube, la lluvia, la nieve o la tormenta que toque. `lunas.webp` trae la
luna llena, la nueva y las nubes sueltas; la página las junta. La luz va como se ve desde
el hemisferio sur: creciente a la izquierda, menguante a la derecha. Con techo bajo
cerrado no se dibuja la luna, y si a esa hora está bajo el horizonte el icono va sin ella.

Cuando la luna está arriba con luz de día va una segunda, más chica, al lado del sol
(`armaLunasDia`), salvo con 75 % o más de nubes.

La franja **sol**, arriba, da la salida, las horas de luz y la puesta de cada día (Open-Meteo,
los mismos datos que pintan el día y la noche). Es luz de día, no sol sin nubes.

La franja **luna**, debajo, va desde que sale hasta que se esconde, también de día
(`lunaAlt`, serie corta del Astronomical Almanac). Nueve salidas y puestas de diciembre de
2026 y enero de 2027 dieron lo mismo que el Observatorio Naval de EE.UU., con 1 minuto de
diferencia como máximo. Es con horizonte plano: los cerros pueden taparla unos minutos.

La cantidad de gotas o copos, su velocidad y su inclinación también salen de los mm y
del viento de cada hora. La silueta del cerro es un dibujo.

### Lluvia, nieve, chubascos y tormentas

Se probó repitiendo dos temporales reales con lo que decían los modelos esos días.

- **Nieve.** Del 16 al 19 de julio de 2026 los modelos decían casi solo lluvia. En 134 horas
  con precipitación de ese invierno estuvieron 1,4 °C sobre el termómetro de ESO. Ahora la
  parte de nieve sale de la temperatura del bulbo húmedo (Wang et al. 2019) restando 1 °C:
  coincide en el 89 % de las horas con la que da esa fórmula usando lo que midió ESO; el dato
  directo de los modelos, en el 67 %. ESO no mide si cae lluvia o nieve: es una deducción.
- **Tormenta posible.** ECMWF no dio ningún código de tormenta en todo 2026. Se usa además la
  energía del aire (CAPE). Con ese corte habría 18 días con aviso entre enero y diciembre de
  2026. No hay registro de rayos con qué comprobarlo.
- **Chubascos.** ECMWF no los separa: la proporción sale de GFS y CMA.
- **Barras:** de abajo arriba, chubascos en turquesa, lluvia en azul y nieve en blanco.

### Las nubes

Se usan solo ECMWF y GFS. Contra 189 horas de fotos del satélite sobre el cerro (14 al
21 de diciembre de 2026), la nubosidad de CMA casi no tiene relación con la real
(correlación 0,07; ECMWF 0,55 y GFS 0,47) y al promediarla dejaba todo lavado.

Cuánta nube hay lo dice la cobertura de cada piso (baja, media, alta). A qué altura va,
los niveles de presión de 850 a 150 hPa: cada nube queda en los kilómetros que marca el
modelo, y el nivel más cargado lleva el porcentaje del piso.

El campo se calcula **píxel por píxel**: primero el valor, interpolado suave entre
una hora y la siguiente y entre una altura y la otra, y recién al final se corta
en los cinco escalones de siempre (10-25 %, 25-50 %, 50-75 %, 75-90 %, 90-100 %).
Cortar al final y no antes es lo que da el borde limpio y curvo en vez de una
cuadrícula.

Sobre el meteograma se mueven los iconos, lo que cae, el relleno de las nubes, las
flechas y unas motas que corren por la curva del viento. Las curvas, las barras y la
forma de las nubes están donde dicen los datos y no se mueven de ahí.

**Más abajo, lo medido y lo visto.** A la izquierda, lo que marca ahora mismo la
estación de ESO en el cerro: temperatura, humedad, punto de rocío, presión,
pirgeómetro, altura del Sol y seeing del DIMM. El viento no va ahí porque ya está
en el meteograma. A la derecha, un recuadro de 222 km de lado con la imagen del
satélite GOES-19, con los círculos de 30 y 100 km alrededor del cerro.

### Cómo llegan esos dos

La **estación** no se puede leer directo desde el navegador: el servidor de ESO no
manda la cabecera CORS que el navegador exige, y además se cae a ratos. Se prueban
tres caminos, cada uno con su plazo, para que un servidor mudo no deje la página
colgada: la rama `datos` del repo `lasilla-3d`, donde una tarea deja la lectura
cada diez minutos; el monitor del cerro a través de un lector público; y el
archivo científico de ESO, que vive en otro servidor y trae lo básico. Si el dato
queda viejo, la página dice cuánto hace.

El **satélite** viene del CDN de NOAA/NESDIS (STAR). Se usa el producto GEOCOLOR
porque de día es color real y de noche cambia solo a infrarrojo, con las luces de
los pueblos: así el recuadro sirve a cualquier hora. NOAA no entrega una grilla de
latitud y longitud sino la proyección del satélite, y no publica dónde cae el
recorte; la geometría se midió ajustando una elipse al borde del globo en la
imagen y se comprobó contra la línea de costa. Con eso cada cuadro se endereza al
recuadro del cerro. La imagen pesa unos 4 MB, así que no se baja hasta que esa
parte de la página asoma en pantalla.

### La temperatura de ahora es la del cerro

La curva es la de los modelos. Cerca de la hora actual se corre para que pase por lo que
marca la estación de ESO (el punto blanco), y ese ajuste se apaga en unas 5 horas.

Ojo con los días siguientes: comparando 7638 horas del archivo de ESO, de diciembre de
2025 a diciembre de 2026, el pronóstico se equivoca 2,5 °C en promedio, casi siempre por
2 o 3 °C de más en la tarde y de menos en la madrugada. Se probó corregirlo con una tabla
por mes y hora (bajaba el error a 1,1 °C, commit `c6d4b73`), pero la curva perdía la forma
que se quería y se dejó la del modelo.

### ¿Llegan nubes al cerro?

Al lado de la foto va la probabilidad de que haya nubes sobre el cerro (15 km a la
redonda) cada media hora, hasta tres horas después de la última foto, y por qué lado
vienen.

1. Se bajan tres fotos infrarrojas de GOES-19 separadas media hora.
2. Es nube lo que está al menos 10 °C más frío que el suelo despejado de ese punto a
   esa hora. Ese suelo está en `fondo.png` y cambia con la estación: hay que rehacerlo cada
   cierto tiempo con `python tools/fondo.py` (necesita numpy y pillow).
3. Se busca el corrimiento que mejor hace calzar una foto con la siguiente.
4. Para cada hora se mira qué hay hoy en el lugar desde donde vendría esa nube, y se
   mezcla con la nubosidad del pronóstico, que pesa más cuanto más lejos se mira.

Comprobado con 375 momentos del 14 al 21 de diciembre de 2026. Error cuadrático medio
de la parte de fotos (menos es mejor), contra suponer que todo sigue igual:

| | 30 min | 1 h | 2 h | 3 h |
|---|---|---|---|---|
| Fotos | 0,09 | 0,12 | 0,16 | 0,20 |
| «Sigue igual» | 0,13 | 0,17 | 0,23 | 0,29 |

El rumbo difirió 4° (mediana) del viento a 250 hPa del modelo GFS. Es una sola semana
de verano: en invierno habría que repetir la prueba. No anticipa nubes que se forman
en el lugar y casi no ve las nubes bajas, que están a la temperatura del suelo.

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
