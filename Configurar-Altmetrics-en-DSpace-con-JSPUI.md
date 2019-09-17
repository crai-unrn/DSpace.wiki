### Altmetrics = las otras métricas 

Por altmetrics (alt-metrics) se conoce a un conjunto de métricas usadas para medir los diferentes impactos de la investigación más allá de las métricas tradicionales de la producción científica. Se trata de una serie de indicadores derivados en muchos casos de herramientas de la web social, que se generan a partir de las interacciones de los usuarios en los espacios web con los materiales generados por los investigadores.

Estas métricas han nacido para reflejar la influencia del trabajo científico dentro de los nuevos contextos digitales, sociales y de información. Incluyen por ejemplo las veces que se ha visto un ítem en un espacio web, se ha descargado, se ha referenciado en blogs y medios sociales como Facebook y Twitter, las veces que ha sido marcado como favorito o guardado entre las referencias de un gestor de bibliografía, como Mendeley.

Cada vez hay más revistas, bases de datos, catálogos y repositorios que incluyen información sobre las citas altmétricas que han recibido los artículos, además de las citas tradicionales. En muchos casos incluso comparan los resultados del artículo con la media obtenida por la categoría temática en la que se encuentra.

Fuente: [https://guiasbus.us.es/altmetrics](https://guiasbus.us.es/altmetrics)

Para configurar Altmetrics en DSpace, es necesario seguir estos pasos:
#### 1- Registrarnos en Altmetrics
Para registrar nuestro repositorio institucional, debemos enviar un mail a [support@altmetric.com](mailto:support@altmetric.com) especificando nuestro dominio. De esta manera, Altmetrics podrá conocernos.

Para más información ver:
[https://www.altmetric.com/products/free-tools/institutional-repository-badges/](https://www.altmetric.com/products/free-tools/institutional-repository-badges/)
#### 2- Agregar código en DSpace
En el archivo dspace/modules/jspui/src/main/webapp/display-item.jsp, debemos agregar el siguiente código:
```html
<!-- Altmetrics Settings -->
<!-- Para ocultar almetrics cuando no tiene menciones poner la propiedad data-hide-no-mentions="true" -->
<div class="altmetric-embed" data-badge-type="1" data-badge-popover="right" data-handle="<%= handle %>" style="display: inline;"></div>
<script type='text/javascript' src='https://d1bxh8uas1mnw7.cloudfront.net/assets/embed.js'></script>
```
Fuente: [http://api.altmetric.com/embeds.html](http://api.altmetric.com/embeds.html)
#### 3- Re-compilar el código
