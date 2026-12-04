# Bitácora de Perforaciones

**Aplicación en línea:** https://bauroramartinezh.github.io/Bitacora_perforaciones-V4/

Aplicación web para el registro de campo de perforaciones de suelo, apiques, cortes, taludes y ensayos geofísicos (versión 4):

- Columna estratigráfica con colores de la carta Munsell y achurados por material, incluidos suelos residuales de roca ígnea, metamórfica y sedimentaria.
- Profundidad total calculada con el último estrato.
- Coordenadas MAGNA-SIRGAS Origen Nacional (CTM12) a partir del GPS o de Norte/Este.
- Cota automática: con **Usar mi ubicación** se toma la altura del GPS del celular (funciona sin datos móviles). Si pegas coordenadas, escribes Norte/Este o el celular no da la altura, se consulta en línea el modelo Copernicus GLO-90 en Open-Meteo.
- Apiques, cortes viales y taludes: cuando no se hace apique se aprovecha un corte o talud. Apique con dimensiones en planta, excavación, estabilidad de paredes y pared descrita; corte o talud con altura total, inclinación y dirección de la cara, vía y abscisa o referencia, y estado. Perfil con los mismos colores y achurados de las perforaciones (en cortes y taludes medido desde la corona); muestras de bloque inalterado, Shelby, bolsa o anillo; ensayos in situ (penetrómetro de bolsillo, veleta Torvane, cono dinámico PDC, densidad in situ y humedad) que se dibujan en el perfil.
- Tomografía eléctrica (ERT), sondeo eléctrico vertical (SEV), refracción sísmica y MASW, con coordenadas de electrodos, geófonos y disparos.
- Informe PDF por perforación, por apique o corte, por línea o del proyecto completo, con plano de localización.

Empresa del informe: **BAB S.A.S** y **OMEGA S.A.S** vienen incluidas con su logo; se escoge con un toque en Datos del proyecto y el PDF sale con su encabezado. Con **Otra empresa** se escribe el nombre, se agrega el logo y se puede guardar en la lista para usarla en otros proyectos.

Lista de proyectos: cada dispositivo guarda varios proyectos; desde el panel **Proyectos** se crean, abren, duplican y eliminan, y se descarga el respaldo de todos.

Los datos se guardan en el navegador de cada dispositivo. Para pasarlos a otro equipo usa **Respaldo** (del proyecto abierto) o **Respaldo de todos los proyectos**, y luego **Importar**: un respaldo se puede agregar como proyecto nuevo o reemplazar el abierto.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La aplicación |

## Publicar en GitHub Pages

1. En GitHub crea un repositorio público, por ejemplo `bitacora-perforaciones-v4`.
2. Entra al repositorio, elige **Add file → Upload files** y arrastra `index.html` y `README.md`. Pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. En uno o dos minutos la aplicación queda en `https://TU-USUARIO.github.io/bitacora-perforaciones-v4/`.

## Créditos de datos

Modelo de elevación: Copernicus DEM GLO-90, servido por Open-Meteo (open-meteo.com). © DLR e.V. 2010-2014 y © Airbus Defence and Space GmbH 2014-2018, provisto bajo COPERNICUS por la Unión Europea y la ESA; todos los derechos reservados. Las cotas del modelo y del GPS son aproximadas; las del modelo incluyen vegetación y construcciones, y deben verificarse con topografía cuando la obra lo requiera.
