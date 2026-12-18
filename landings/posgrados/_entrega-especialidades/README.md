# Entrega — 6 clones de LP Especialidad

Tarea ClickUp: `1dfq9k6813g` — "Clonar LP Especialidad".
Origen: https://mkt-admisiones.tecmilenio.mx/posgrados-especialidad-en-educacion-inicial-y-media-superior

## Que se entrega

1. **`apendice-posgrados-css.css`** — 6 reglas para pegar **al final** del CSS
   publicado (`mkt-admisiones.tecmilenio.mx/posgrados-css`).
2. **6 HTML** en `landings/posgrados/especialidad-en-*/integrations/sfmc-block.html`
   para crear las Cloud Pages.

## Por que solo 6 reglas de CSS

El bloque de la landing original son 638 lineas, y entre una especialidad y
otra lo unico que cambia de verdad es la **foto del hero**: comparando dos
especialidades publicadas, 44 de 51 reglas son identicas y el nombre de la
carrera no aparece en el CSS en ningun lado — vive solo en el HTML.

Por eso cada clon lleva DOS clases en el `<body>`: la de la landing original,
de la que hereda toda la maquetacion, y la suya, que solo redefine la foto.

```html
<body class="lp-especialidad-en-educacion-inicial-y-media-superior
             lp-especialidad-en-logistica">
```

## AVISO: no reemplazar el CSS publicado

| | Landings | Tamaño |
|---|---|---|
| Publicado (`posgrados-css`) | **40** | 1,044 KB |
| Este repo (`landings/css/posgrados/styles.css`) | 32 | 688 KB |

Hay landings que se construyeron directo en Marketing Cloud y nunca volvieron
al repo. Si se sube el archivo del repo encima del publicado, se pierden. Por
eso la entrega es un apendice que se **agrega**, no un archivo que reemplaza.

## Pendiente de Tecmilenio / Marketing

1. **Codigo de programa del formulario.** Los 6 HTML traen
   `programa=CAMBIAR_CODIGO_DE_PROGRAMA` a proposito. Se dejo el hueco visible
   en vez del codigo de la landing original (`EEIM_B24`) para que no se
   publique mandando leads al programa equivocado. Revisar tambien `form_id`,
   `origen` y `detalle_de_origen`.
2. **Copy del programa.** La solicitud pedia "dejar toda la informacion igual",
   pero hay texto que es del programa, no del nombre, y quedaria describiendo
   Educacion Inicial bajo el titulo de otra especialidad. Esta marcado en los
   HTML con `PENDIENTE COPY`:
   - el parrafo del hero,
   - el parrafo de "Que hace un(a) especialista en...",
   - el **Plan de Estudios** completo (5 bimestres con certificados de
     educacion inicial) y el PDF de "Descarga Plan".
3. **Foto del hero.** Se uso la de la maestria hermana de cada especialidad, ya
   publicada en el CDN. Si Marketing quiere foto propia, se cambia una URL por
   linea en el apendice.

## Erratas del original que se corrigieron

- El `<meta name="description">` de la landing origen dice "Especialidad en
  Finanzas" (se clono de Finanzas y no se actualizo). En los 6 clones se
  escribio una descripcion propia.
- El `alt` de la foto vertical tambien decia "Especialidad en Finanzas".
- En el CSS publicado, `--hero-image` de la landing origen tiene una comilla
  huerfana — `url(https://...jpg")` — que invalida la variable; funciona por un
  valor de respaldo puesto mas abajo. Al traer el bloque a este repo se
  corrigio. En el publicado sigue igual: no se toco para no mover nada de lo
  que ya esta en linea.
- El `<meta name="ROBOTS" content="INDEX,FOLLOW">` del original se **reemplazo**
  por `noindex, nofollow`, no se agrego uno segundo.
