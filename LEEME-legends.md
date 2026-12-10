# Leyendas — qué sale de PokéAPI y qué está tocado

Todo lo de `legends-arceus/` y `legends-za/` viene de **PokeAPI/sprites** tal cual.
Aquí se anota lo que **no**, para que una resincronización no lo pise sin querer.

---

## Archivos ALIGERADOS a mano — 10-dic-2026

**jsDelivr no sirve ningún archivo de más de 20 MB.** Devuelve 403 con el texto
«File size exceeded the configured limit of 20 MB», así que esas casillas salían en
blanco en la app y el descargador las contaba como fallidas para siempre.

Esos archivos no pesaban por estar mal comprimidos, sino por **durar muchísimo**: un arte
normal tiene 34 fotogramas y unos 900 kB; estos tienen entre 645 y 756, o sea 21 a 25
segundos de animación. Bajar la calidad apenas servía (al 75 % solo quitaba un 28 %).

**Lo que se hizo: quitar UNO DE CADA CUATRO fotogramas y sumarle su retardo al que se
queda.** Así la animación dura exactamente lo mismo y va a la misma velocidad; solo pasa
de 30 a 22,5 imágenes por segundo. **No se recodifica nada**: `webpmux` saca cada
fotograma ya comprimido y lo vuelve a montar, así que los que quedan son byte a byte los
originales. Mismo lienzo de 512×512, misma paleta, misma transparencia.

| Archivo | Antes | Ahora | Fotogramas | Qué es |
|---|---|---|---|---|
| `legends-za/718.webp` | 25,0 MB | 18,7 MB | 756 → 567 | Zygarde al 50 % |
| `legends-za/shiny/718.webp` | 22,3 MB | 16,7 MB | 756 → 567 | Zygarde al 50 % variocolor |
| `legends-za/10321.webp` | 19,9 MB | 14,9 MB | 645 → 484 | Mega-Glimmora |
| `legends-za/shiny/10321.webp` | 20,2 MB | 15,2 MB | 645 → 484 | Mega-Glimmora variocolor |

El Mega-Glimmora normal **no fallaba** —se quedaba a una décima del corte, 19,9 de 20—,
pero se aligeró igual para que no se caiga al primer cambio y para que los dos vayan a la
misma fluidez.

### Cómo rehacerlo si vuelve a entrar un archivo grande

Con `webpmux`, sin recodificar. Las dos trampas que costaron encontrarlo:

1. **Las banderas de fotograma.** El formato es `+retardo+x+y+descarte+mezcla`, donde el
   descarte es `0` (ninguno) o `1` (fondo) y la mezcla es `+b` o `-b`. Si se escribe algo
   que no sea 0 o 1 en el descarte, webpmux no avisa y deja la **mezcla en «sí»** cuando
   el original la tiene en «no»: los fotogramas se superponen y el dibujo sale mal.
   No se ve en los bytes, solo al renderizar.
2. **El descarte hay que conservarlo.** `shiny/10321.webp` y `10321.webp` llevan el primer
   fotograma marcado para limpiar el lienzo (`background`) y el resto no. Da igual a la
   vista —el segundo fotograma ocupa el lienzo entero—, pero hay que respetarlo.

Para comprobar que no se perdió nada: `webpmux -get frame N` sobre el original y sobre el
nuevo y comparar los dos archivos byte a byte. Tienen que ser idénticos.

---

## Archivos que SOBRAN

La app nunca los pide. `legends-za/10119.webp` y `legends-za/shiny/10119.webp` son el
Zygarde al 50 % **otra vez**: PokéAPI lo tiene dos veces en su catálogo, una con la
habilidad Quiebraaura y otra con Hechizo Mudable, mismo dibujo. Son byte a byte el mismo
archivo que `718.webp` (mismo sha), y **siguen pesando 25 y 22,3 MB**. Se pueden borrar,
o aligerar igual que sus gemelos si algún día se usan.

Otros sobrantes conocidos, sin decidir: `legends-za/egg`, `10116`, `10118`, `10326` y
`716-active`.
