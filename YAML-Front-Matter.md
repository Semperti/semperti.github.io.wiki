# YAML Front Matter
Al utilizar Jekyll como generador de sitios, los posts deben tener una cabecera de metadata con información sobre el mismo. Esta cabecera es utilizada para poder estructurar la información del post. Esta cabecera va en el comienzo del post y se encierra entre guiones triples.

## Atributos

* _layout_: Indica que tipo de template deberá utilizarse para generar la página. Deberá ser _post_.
* _title_: Título del post.
* _date_: Fecha del post en formato _AAAA-MM-DD HH:MM_
* _author_: Autor del post.
* _categories_: Tags que indican los tópicos relevantes del post.
* _image_: Link a la imagen que se quiere utilizar como thumbnail para el post.

## Ejemplo

\---

layout: post

title: La Revolución Industrial

date: 1869-08-15 22:05

author: George Westinghouse

categories: revolución hierro electricidad

image: /assets/1869-08-15-revolucion-industrial/image.png

\---