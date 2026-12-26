# Inmigración Italiana en Los Quirquinchos

Informe interactivo del **Museo de Los Quirquinchos** (Departamento Caseros, Santa Fe, Argentina) sobre las familias inmigrantes que se instalaron en el pueblo y en sus colonias: Terrazón, Hansen, La Flor, Colonia Catalana y Pueblo Baumann.

- **Investigación:** Pamela Galluser
- **Análisis y desarrollo:** Nicolás Montechiari

## Contenido

Regiones, pueblos y barcos de origen, años de llegada, familias y parentescos, otras colectividades, fuentes de la investigación, galería de fotos y el padrón completo con un buscador por apellido.

## Fuentes

Censo Nacional de 1895, actas eclesiásticas de la iglesia local (1919–1945), libro histórico y archivo fotográfico del cementerio, entrevistas a familiares, MyHeritage, FamilySearch, registros escolares y prensa local.

## Cómo actualizar

1. Reemplazar el CSV `AA_Inmigrantes que  llegaron a Los Quirquinchos.xlsx - Inmigrantes.csv`. El nombre tiene dos espacios entre "que" y "llegaron".
2. Abrir `Inmigracion Italiana en Argentina.Rmd` en RStudio y apretar **Knit**. Esto genera `index.html`.
3. Subir los cambios a GitHub (commit + push). La página se actualiza sola.

Paquetes de R necesarios: `tidyverse`, `sf`, `DT`, `leaflet`, `rnaturalearth`, `plotly`, `visNetwork`, `colorspace`, `jsonlite`.

¿Tenés datos o fotos de tu familia? Acercalos al Museo de Los Quirquinchos.
