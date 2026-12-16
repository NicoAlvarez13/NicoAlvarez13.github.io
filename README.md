# Portfolio de Nico Alvarez

Sitio personal: proyectos, habilidades y contacto, en español e inglés.
Es una sola página (`index.html`) sin dependencias ni compilación, publicada con GitHub Pages.

## Cómo actualizarlo

1. Editá `index.html` (con VS Code o desde github.com, con el lápiz de "Edit this file").
   Cada texto está dos veces: uno con `lang="es"` y otro con `lang="en"`. Cambiá los dos.
2. Para ver los cambios en tu PC, abrí `index.html` con doble clic.
3. Subí los cambios:
   ```
   git add .
   git commit -m "Actualizo el portfolio"
   git push
   ```
4. En uno o dos minutos el sitio publicado se actualiza solo.

## Agregar un proyecto

Copiá un bloque `<article class="proj" ...> ... </article>` de la sección Proyectos, cambiale el `id` y los textos.
Para que aparezca como isla en el mapa, sumá una línea al arreglo `st` del script, con el mismo `id`.
