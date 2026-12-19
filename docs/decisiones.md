# Documento de decisiones de diseño

> Cada decisión: **qué** elegiste, **por qué**, y **qué alternativa descartaste**.
> Se evalúa la justificación, no la longitud. Máximo 2 páginas en la Fase 1.

## Ruta de trabajo

- [ ] Ruta A · Figma (enlace con permiso de lectura: …)
- [ ] Ruta B · VS Code (diseño directamente en `guia.html`)

## 1. Color (RA1 · CE b)

- Tono de acento de la ficha y cómo has obtenido la escala (50 … 950):
- Por qué el acento de texto/fondo es el 700 en claro y el 400 en oscuro (o el que elijas):
- Tokens semánticos añadidos y para qué:
- Pares de contraste añadidos a `$pares-contraste`:

## 2. Tipografía (RA1 · CE b)

- Familia elegida y por qué (rendimiento, legibilidad, licencia):
- Base y razón en móvil y escritorio. Por qué esas:
- Medida de línea (`max-inline-size` del párrafo en `ch`):

## 3. Espaciado y forma

- Escala de espaciado y radios. Si cambias algo respecto a la plantilla, por qué:

## 4. Componentes (RA1 · CE f)

| Componente | Estados | Cómo se resuelve cada estado en CSS |
| --- | --- | --- |
| Botón | normal, hover, foco, desactivado, secundario | |
| Turno | disponible, seleccionado, ocupado, foco | |
| Contador de invitados | | |
| Aviso de pago | | |

## 5. Comparativa de tecnologías (RA1 · CE e · RA2 · CE i)

| Criterio | Figma | Penpot | Diseño en código |
| --- | --- | --- | --- |
| Coste / licencia | | | |
| Traslado a código (handoff) | | | |
| Mantenimiento del sistema | | | |

| Criterio | Sass + CSS propio | CSS nativo sin preprocesador | Bootstrap / Tailwind |
| --- | --- | --- | --- |
| Tokens y temas | | | |
| Peso del CSS final | | | |
| Control de la cascada | | | |

**Decisión y motivo:**

La ruta de trabajo escogida sera la B -> VsCode.

1. Los colores escogidos de acento tienen el grado 22 (anaranjado). Cada uno de los acentos tiene una nivel de iluminación
diferente de mayor a menor. Acento-50 tiene una iluminacion del 95%, mientras que el acento-950 tiene una iluminación del 11%.
Para hacerlo utilice los colores con hsl y fui moviendo la iluminación.

El acento de texto/fondo es el 700 en claro y el 400 en oscuro. se necesita un acento mas claro en el fondo oscuro y un acento mas oscuro
sobre el fondo claro.

Se utilizan los tokens semánticos para no tener que usar los primitvos directamente. Al usar tokens si se realiza un cambio en los primitivos, no tienes que cambiarlo en todos los lugares en los que se usa.

2. He mantenido el que venia predefinido porque se ve bien

3. He mantenido los de la plantilla

4. Para los componentes he utilizado los estado que pedia el enunciado como :checked, :has :focus-visible :disabled
para establecer los estilos de cada uno de los estados. Se ha mantenido la especificidad de (0,2,0) que se exige en la
práctica.

## 6. Decisiones por dispositivo

1. El menú va abajo en el móvil porque es una zona más cercana a los pulgares y por tanto facilita el uso de del menú de navegación.
   El hecho de que el foco salte de la cabecera a la barra de navegación inferior puede parecer raro y permitir que se pierda el foco,
   sin embargo, rápidamente te das cuenta que estás navegando en primer lugar y visitando el contenido después. Por lo tanto es una solución muy buena.
   En primer lugar nos momvemos por los menús de navegación, ya sea para volver al inicio o saltar a una página, y si estamos bien en la que estamos, entonces
   navegamos por el contenido.

2. Va encima en el móvil y a la derecha en el escritorio, para aprobechar mejor el espacio. En escritorio tenemos un espacio horizontal mayor y es bueno aprobecharlo.
   De esa forma tenemos el contenido visible sin necesidad de hacer scroll. Sin embargo en el móvil no hay tanto espacio horizontal y al no caber el contenido es preferible que
   esté en vertical y pasar de un elemento a otro mediante un scroll vertical. Los usuarios están acostumbrados a scrollear verticalmente, si hubiera elementos para ver en horizontal
   podría suponer una molestia o que no llegaran a verlo.

3. Cuando no caben los elementos se desplazan hacia abajo

4. La barra inferior es más accesible y rápida de manejar. El menú desplegable lo usaría en caso de que hubiera más opciones que mostrar y no cupieran en la barra inferior.

## Respuestas a la fase 4

Al cambiar de página la página ignora el tema que hubiera escogido el usuario en la página anterior y vuelve situarse en "sistema". Esto va en contra de la heurística de Nielsen "Consistencia y estandares" ya que el usuario espera que al clicar un elemento y pasar de página se mantenta el tema que había escogido anteriormente.

Tema redefine tokens para que cada componente que los use no tenga que preocuparse por el valor concreto. Le basta con usar el nombre de las variables a las que se les asignó el color. En el fichero donde se definieron dichas variables ya se les asignó un valor para modo oscuro y para modo claro. De este modo únicamente hace falta que una regla escoja entre uno y otro según el tema escogido. A la hora de escoger color, los componentes no tienen que preocuparse por ello. Si más adelante deseáramos modificar dichos colores, bastaría con modificarlo en un único lugar, para que el resto de la aplicación lo usara.

En impresión se eliminaron todos los elementos innecesarios de interfaz, como la selección de tema, botones, enlaces...

.reserva__formulario:has([name="invitados"][value="0"]:checked).aviso         =>  especificidad de (0,5,0)     Rechazada por Stylelint porque supera el límite establecido de (0,2,0)
.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)).aviso => especificidad (0,2,0)

De cara a la impresión, aunque se seleccione el tema oscuro, aparecerá claro porque impresion se declara después de tokens, por lo que se sobreescribe el tema. La especificidad se mira cuando ambas están en la misma capa. En nuestro caso, daría igual porque impresión tienen más especificidad, por lo que seguiría sobreescribiendo el tema aunque formaran parte de la misma capa.
