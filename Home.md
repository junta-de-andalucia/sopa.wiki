 Tabla de contenidos
==
 
* [1 SOPA](#SOPA)
 *  [1.1 Introducción](#Introduccion)
 *  [1.2 Arquitectura](#Arquitectura)
 *  [1.3 Interfaz](#Interfaz)

 
<a name="SOPA" />
SOPA
=
<a name="Introduccion" /> 
Introducción
==
 
Sopa permite buscar paquetes mediante la descripción en un repositorio concreto de Guadalinex


<br>

<a name="Arquitectura" /> 
Arquitectura
==
 
* Interfaz
 
Basada en django. Vistas de Búsqueda, lista y detalle. Hemos añadido previsualización y screenshots gracias a screenshots.debian.org

 
* BBDD
 
Partimos de una base de datos heredada. Los campos son correctos aunque el contenido tenía alguna deficiencia. Realizamos un script de carga

 
* Motor de búsqueda
 
La búsqueda de palabras clave en campos de texto de la base de datos es muy ineficiente por lo que tarda mucho tiempo en completarse. Para solventar este escollo, hemos seleccionado los campos en los que vamos a realizar la búsqueda e indexar mediante el motor. Usamos el motor Xapian mediante el paquete djapian (acceso de django modificando su ORM)

 
* Repositorios
 
Los repositorios se dividen en:

 
 *  Propios: Tenemos el control de ellos, podemos subir paquetes en cualquier momento
 *  Ubuntu: De los que disponemos un mirror (los actualizamos cada semana mediante debmirror)

<a name="Interfaz" /> 
Interfaz
==
 
Pantalla inicial de búsqueda

 
----
 
[[Image:Search.png|Imagen:search.png]]

 
----
 
Pantalla de resultados encontrados

 
----
 
[[Image:List.png|Imagen:list.png]]


Pantalla de detalle de resultado

 
----
 
[[Image:Detail.png|Imagen:detail.png]]

  
