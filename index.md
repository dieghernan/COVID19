---
title: "COVID-19 en España"
social_image: https://dieghernan.github.io/COVID19/assets/img/social-preview.jpg
social_image_alt: COVID-19 en España. Archivo de mapas y gráficos históricos de abril
  de 2020, con un mapa de municipios sobre fondo oscuro.
social_image_width: 1200
social_image_height: 630
social_image_type: image/jpeg
subtitle: "Archivo de visualizaciones históricas"
show_sidetoc: true
h_max: 3
header_image: "assets/img/header.png"
excerpt: Mapas y gráficos históricos sobre la COVID-19 en España. Proyecto sin actualizaciones.
project_links:
    - url: https://github.com/dieghernan/COVID19/
      icon: bi bi-github
      label: Ver en GitHub
output: 
  md_document:
    preserve_yaml: true
---

*Datos publicados el 9 de abril de 2020*

El proyecto
-----------

**Proyecto finalizado.** Los mapas y gráficos se conservan como archivo
histórico tras los cambios en el suministro de datos.
{: .callout-important role="note" aria-label="Importante"}

Proyecto de código abierto de visualización geográfica de la evolución de la
pandemia COVID-19 en España. Se proporcionan gráficos estáticos en
formato PNG (500 × 500 píxeles) y visualizaciones de evolución en formato
GIF. La página conserva mapas históricos y ya no se actualiza. El archivo de
imágenes PNG diarias se encuentra en [este
repositorio](https://github.com/dieghernan/COVID19/tree/master/assets/png).

[Consultar los datos históricos del repositorio](https://github.com/dieghernan/COVID19/tree/master/assets/data).

**Fuente de datos**

-   Datos oficiales proporcionados por el [Instituto de Salud Carlos III
    (ISCIII)](https://covid19.isciii.es/).
-   © EuroGeographics para los límites administrativos.
-   Datos de población extraídos mediante el paquete
    [**eurostat**](https://ropengov.github.io/eurostat/) (© Leo Lahti, Janne
    Huovari, Markus Kainu, Przemyslaw Biecek. Retrieval and analysis of
    Eurostat open data with the eurostat package. [R Journal
    9(1):385-392, 2017.](https://journal.r-project.org/archive/2017/RJ-2017-019/index.html))

**Licencia de uso**

El código y la documentación se distribuyen bajo la licencia [**MIT License**](https://github.com/dieghernan/COVID19/blob/master/LICENSE).

**Buzón de sugerencias**

Puedes comunicar errores del archivo mediante el
[buzón de sugerencias](https://github.com/dieghernan/COVID19/issues/new/choose).

Datos históricos
----------------
{: id="últimos-datos"}

### Casos por situación en España
{: id="total-casos-por-situación-en-españa"}

![Mapa histórico de casos de COVID-19 por comunidad autónoma, con recuperados, casos activos y fallecidos. La imagen muestra el 8 de abril de 2020.](./assets/CasosAct.png){: width="500" height="500" loading="lazy"}

### Hospitalizaciones por 100.000 habitantes
{: id="hospitalizados-por-100000-habitantes"}

![Mapa histórico de hospitalizaciones por 100.000 habitantes en España.](./assets/RatioHospAct.png){: width="500" height="500" loading="lazy"}

### Contagios en España

![Mapa histórico de contagios de COVID-19 en España.](./assets/ContagiosAct.png){: width="500" height="500" loading="lazy"}

### Fallecidos en España

![Mapa histórico de fallecimientos por COVID-19 en España.](./assets/FallecidosAct.png){: width="500" height="500" loading="lazy"}

Evolución
---------

Las animaciones muestran datos históricos. Para consultar imágenes fijas,
utiliza la [galería de mapas]({{ '/Galeria' | relative_url }}).

### Evolución de los casos en España
{: id="evolución-casos-en-españa"}

<details>
<summary>Animación de casos</summary>
<img src="./assets/Casos.gif" alt="Animación histórica de los casos de COVID-19 en España." width="500" height="500" loading="lazy">
</details>

### Evolución de las hospitalizaciones por 100.000 habitantes
{: id="evolución-hospitalizados-por-100000-habitantes"}

<details>
<summary>Animación de hospitalizaciones</summary>
<img src="./assets/RatioHosp.gif" alt="Animación histórica de hospitalizaciones por 100.000 habitantes en España." width="500" height="500" loading="lazy">
</details>

### Evolución de los contagios en España
{: id="evolución-contagios-en-españa"}

<details>
<summary>Animación de contagios</summary>
<img src="./assets/Contagios.gif" alt="Animación histórica de contagios de COVID-19 en España." width="500" height="500" loading="lazy">
</details>

### Evolución de los fallecimientos en España
{: id="evolución-fallecidos-en-españa"}

<details>
<summary>Animación de fallecimientos</summary>
<img src="./assets/Fallecidos.gif" alt="Animación histórica de fallecimientos por COVID-19 en España." width="500" height="500" loading="lazy">
</details>

------------------------------------------------------------------------

*Generado el {% include snippets/datetranslate.html date="22 de July de 2020" %} con* **RStudio**.
