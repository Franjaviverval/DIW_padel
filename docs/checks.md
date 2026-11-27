# A1 Color y tipografía

## 1
```css
--paso-0: clamp(1rem, 0.9583rem + 0.185vw, 1.125rem);
```
El código anterior establece un tamaño dinámico entre un mínimo y un máximo.
*Primer parámetro* es el mínimo: 1rem esto dará 1 * el tamaño por defecto del texto. Suele ser 16px
*Segundo parámetro* indica el tamaño preferido. en este caso es un tamaño fijo mas un tamaño relativo 0.185vw que
equivale a: 16 * 0.9583 + anchoPantalla * 0.185
*Tercer parámetro* es el tamaño máximo: 1.125rem = 16 * 1.125 = 18px

Por tanto el tamaño irá de 16px a 18px aumentando o disminuyendo entre esos valores, según el tamaño de pantalla
El término rem es obligatorio para que se adapte de manera correcta en dispositvos móviles, y con zoom

## 2
```css
color: var(--color-acento);
```
Se utiliza para que el color del texto tenga el color indicado en la variable --color-acento. Es importante usar variables
y no utilizar colores literales para facilitar el cambio de paleta o usar siempre el mismo color.

# A2 Tecnologías de diseño
Podría utilizar algún framework cómo Bootstrap para crear estilos rápidamente.
Podría diseñar primeramente con Figma y exportar los datos a mi proyecto

Las ventajas de usar este tipo tecnología es que te aseguras que se cumplen los criterios especificado. La desventaja es que puede que lleve más tiempo el desarrollo.
# A3 Preprocesadores

## 1
pasa por lo ficheros: abstract/tokens.scs de donde se compila a estilos.css de donde lo recoge finalmente el navegador.
Es utilizado en: estilos.css, _elementos.scss, _avisos-scss, _boton.scss, _guia.scss, _invitados.scss y boton--peligro_scss

## 2
@use y @forward es la manera moderna de hacerlo. Tiene mejor control de errores

## 3
El navegador no interpreta directamente Sass. Es necesario compilarlo. Las propiedades que modificamos o añadimos en Sass
son evaluadas, compiladas y exportadas al fichero css.

# A4 Navegaciñon de la página nueva

## 1

Añadiré el enlace al footer, de esta manera se podrá acceder a la página de incidencias desde cualquier lugar
Al fin y al cabo, nunca se sabe en que momento el usuario puede detectar un problema.

## 2
El usuario podrá volver al lugar que desee utilizando el menú de la cabecera

## 4

No creo que el menú principal de navegación sea el lugar idóneo, ya que esta parte de la página no forma parte
de la navegación o el uso principal. Sin embargo si debe estar visible en todo momento. El lugar escogido será el footer,
junto a otros enlaces.

