# Panel PREVIJOB

Plataforma visual de acceso a las herramientas de PREVIJOB. Pensada para que el equipo abra cada aplicación sin tener que buscar el enlace.

Web publicada: https://panel-previjob.onrender.com

## Cómo añadir una herramienta o una carpeta

1. Abre `index.html` y localiza el array `TOOLS` (al final del archivo, dentro de `<script>`).
2. Añade un objeto:

- Enlace: `{ id, name, href, icon, color }`
- Carpeta (para agrupar cursos u otras herramientas): `{ id, name, icon, color, items: [ ... ] }`. Las carpetas se abren en `#id`. Puedes anidar más carpetas dentro de `items`.
- Sin enlace todavía: el mismo objeto, sin `href` ni `items`. Se mostrará como «Próximamente».

Ejemplo de curso dentro de una carpeta:

```js
{
  id: "ruido",
  name: "Curso de ruido",
  href: "https://cursos-prl-previjob.onrender.com/ruido-prl/",
  icon: "ruido",
  color: "linear-gradient(160deg,#0f7b6c,#14b8a6)"
}
```

3. El campo `icon` debe ser una clave de `ICONS`. Las que ya existen son `formacion` (birrete), `documento`, `bombilla`, `tecnicos` (caja de herramientas), `ruido` (altavoz) `registro` (portapapeles con firma), `tomadatos` (cámara) , `gamificacion` (mando de juego), `escape` (puerta de salida), `lugares` (edificio de trabajo), `cocina` (gorro de chef), `fuego` (llama), `escudo` (escudo), `escalera` (escalera de mano), `coche` (coche), `auxilios` (botiquín), `acoso` (bocadillo de alerta), `emergencia` (señal de salida), `quimicos` (matraz), `terror` (fantasma), `balanza` (balanza de justicia) y `cae` (dos empresas conectadas). Para un icono nuevo, añade su SVG en `ICONS` con la misma clave.
4. Guarda, haz commit y `git push` a `main`. Render actualiza la web solo.

No pongas contraseñas en este repositorio ni en la página.

## Contraseña en un icono

Un icono puede pedir una contraseña antes de abrir la herramienta (ahora la usa «Toma de datos»).

1. En lugar de `href`, pon la dirección en `url`.
2. Añade `pinHash` con el SHA-256 de la contraseña, nunca la contraseña en claro: `echo -n 1234 | sha256sum`.
3. Para cambiarla, sustituye el `pinHash` por el nuevo. Para quitarla, borra `pinHash` y vuelve a usar `href`.

Al acertarla, no se vuelve a pedir hasta cerrar el navegador (sessionStorage).

Importante: es solo una barrera ligera en el navegador, para que no entre nadie por despiste desde el panel. No protege la aplicación: quien tenga la dirección directa puede abrirla, y un PIN de 4 cifras se puede adivinar.
