# Problema

Se desea desarrollar una aplicación de galería, en donde se busca almacenar imágenes para múltiples usuarios; donde cada usuario puede tener la cantidad de imágenes que desee el usuario, también debe permitir que solo dicho usuario pueda acceder a las imágenes de su galería, por lo anterior es necesario que cada usuario pueda autenticarse.

Como en cualquier aplicación el usuario puede moverse entre las imágenes, donde se podrá revisar la metadata correspondiente a cada imagen así como editarla; cabe destacar que la metadata de cada archivo consta con la siguiente información editable:

* Nombre de imagen.
* Autor.
* Año de creación.
* Tamaño de la imagen.
* Descripción.

Se busca crear una aplicación que sea capaz de anteponerse a la perdida de información, por lo que se buscará implementar un sistema de almacenamiento conocido como Raid 5, el cual conseguirá anteponerse a lo mencionado anteriormente.