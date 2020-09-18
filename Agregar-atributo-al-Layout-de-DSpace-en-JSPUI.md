## JSPUI Layout

La interfaz **JSPUI** se implementa utilizando Java Servlets que manejan la lógica empresarial y JavaServer Pages (JSP) que producen las páginas HTML enviadas a un usuario final. Dado que las JSP están mucho más cerca de HTML que del código Java, modificar la apariencia de DSpace es relativamente fácil.

Para hacerlo aún más fácil, DSpace le permite _sobrescribir_ las JSP incluidas en la distribución de origen con versiones modificadas. Estas nuevas versiones locales se almacenan en un lugar separado, impidiendo que se sobrescriban a la hora de actualizar la versión de DSpace.
Por lo tanto, debería ser posible cambiar drásticamente el aspecto de DSpace, para que se adapte a nuestra organización, cambiando el archivo de estilo CSS y las JSP de _diseño_.

> DSpace recomienda limitar las personalizaciones locales de estos archivos para facilitar futuras actualizaciones.

### Archivos a modificar

El _layout_ de cada página, es decir, los banners superior e inferior y la barra de navegación, están determinados por las JSP `/layout/header-*.jsp` y `/layout/footer-*.jsp`. Puede proporcionar versiones modificadas de estos (en `[DSpace-dir]/dspace/modules/jspui/src/main/webapp/layout`), o definir más estilos y aplicarlos a las páginas utilizando el atributo "style" del tag dspace:layout.

Para definir un nuevo atributo para este layout es necesario modificar los siguientes archivos:
* `dspace-jspui/src/main/java/org/dspace/app/webui/jsptag/LayoutTag.java`: Servlet de creación del layout.
* `dspace-jspui/src/main/webapp/WEB-INF/dspace-tags.tld`: definiciones de todos los tags del layout.

> Acordarse de copiar los archivos al modulo de jspui correspondiente. De esta forma, las modificaciones se encontrarían de forma "local".

### Ejemplo práctico

Supongamos que queremos agregar un jumbotron en el `header-default.jsp`. Dichi jumbotron contendrá el título de la página actual y un posible subtitulo (opcional). Actualmente, el archivo `dspace-tags.tld` no contiene la definición para el subtitulo del elemento.

#### Definir una variable para el dspace:layout

1. Agregamos el atributo subtitle al archivo `dspace-tags.tld`. De esta forma, ya estará declarado y no nos aparecerá ninguna advertencia o error al incluirlo posteriormente en el tag dspace:layout.

```xml
...
<tag>
    <name>layout</name>
    <tagclass>org.dspace.app.webui.jsptag.LayoutTag</tagclass>
    <info>Lays out an HTML page</info>

    ...

    <attribute>
      <name>subtitle</name>
      <required>false</required>
      <rtexprvalue>true</rtexprvalue>
    </attribute>
    
    ...

</tag>
...
```

2. Seguidamente, en el archivo LayoutTag, agregamos como variable privada el subtitulo (junto con un comentario) que deseamos meter en el jumbotron del header.

```java
/** subtitle: utilizado solo para añadir un jumbotron en el header */
private String subtitle;
```

3. En el mismo archivo, implementamos los métodos get y set de la nueva variable.

```java
/**
 * @return Returns the subtitle.
 */
public String getSubtitle()
{
    return subtitle;
}

/**
 * @param subtitle The subtitle to set.
 */
public void setSubtitle(String subtitle)
{
    this.subtitle = subtitle;
}
```

4. En el método `doStartTag()` preguntamos si el atributo subtitle que nos envían a través del dspace:layout esta vacío. Si es nulo, le seteamos el valor "off".

```java
// Set subtitle
if (subtitle != null) {
    request.setAttribute("dspace.layout.subtitle", subtitle);
} else {
    request.setAttribute("dspace.layout.subtitle", "off");
}
```

5. Por último, en el método `doEndTag()` inicializamos o reseteamos la variable creada (antes del `return EVAL_PAGE;`).

```java
subtitle = null;
```

#### Utilizar la variable

Cómo ejemplo utilizaremos el community-home. Si queremos hacer uso de la variable que creamos, sólo resta con ponerla en el tag dspace:layout

```jsp
<dspace:layout navbar="off" title="<%= name %>" subtitle="Página de inicio de la comunidad" feedData="<%= feedData %>">
```

Luego, en el header la atrapamos de la siguiente manera

```jsp
String subtitle = (String) request.getAttribute("dspace.layout.subtitle");
```

Y lo utilizamos para gererar o no el jumbotron

```jsp
<%  if (!subtitle.equals("off")) { %>
<section>
    <div class="jumbotron j-rid text-center">
	<h2><%=title%></h2>
	<%  if (!subtitle.equals("on")) { %>
	    <p class="container"><%=subtitle%></p>
	<%  } %>
    </div>
</section>
<%  } %>
```

> En el caso anterior propuse 3 formas de utilizar la variable subtitle. Por defecto, la variable subtitle será "off" y no generará el jumbotron. Por otro lado, si seteamos la variable con el texto "on", el jumbotron se generará únicamente con el título de la página de la comunidad. Por último, si seteamos la variable con cualquier otro texto (diferente a "off" y "on"), el jumbotron se generará con un título y un subtítulo.

### Ejemplo completo

Se puede ver el ejemplo completo en el PR <https://github.com/crai-unrn/DSpace/pull/125>