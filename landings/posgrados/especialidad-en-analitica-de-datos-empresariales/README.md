# Especialidad en Analítica de Datos Empresariales

Clon de la landing **Especialidad en Educación Inicial y Media Superior** para Marketing Cloud.
Tarea ClickUp: `1dfq9k6813g` — "Clonar LP Especialidad".

## Origen

- Cloud Page clonada: https://mkt-admisiones.tecmilenio.mx/posgrados-especialidad-en-educacion-inicial-y-media-superior
- CSS compartido: `https://mkt-admisiones.tecmilenio.mx/posgrados-css`

## Archivos

- `integrations/sfmc-block.html` — el HTML que va a Cloud Pages (CSS absoluto).
- `index.html` — el mismo HTML apuntando al CSS del repo, para la preview.

## Como se resolvio el CSS

El `<body>` lleva **dos** clases: la de la landing original, de la que hereda
las 638 lineas de maquetacion, y la propia, que en el CSS solo redefine la foto
del hero. Por eso el apendice de CSS son 6 lineas y no 6 bloques duplicados.

```html
<body class="lp-especialidad-en-educacion-inicial-y-media-superior lp-especialidad-en-analitica-de-datos-empresariales">
```

Foto del hero (la de la maestria hermana, ya publicada en el CDN):
`https://image.admisiones.tecmilenio.mx/lib/fe2811747364057b7d1d70/m/1/f6a8f379-225c-442a-af18-1b657ecd84ff.jpg`

## Pendiente de Tecmilenio / Marketing

1. **Codigo de programa del formulario.** El HTML trae
   `programa=CAMBIAR_CODIGO_DE_PROGRAMA` a proposito, para que no se publique
   mandando leads al programa de Educacion Inicial (`EEIM_B24`). Revisar tambien
   `form_id`, `origen` y `detalle_de_origen`.
2. **Copy del programa.** Quedo el de la landing original, marcado en el HTML
   con `PENDIENTE COPY`: el parrafo del hero, el de "Que hace un(a)
   especialista", y el Plan de Estudios completo (5 bimestres con certificados
   de educacion inicial). Tambien el PDF de "Descarga Plan".
3. **Foto del hero**, si Marketing quiere una propia en vez de la de la maestria.
