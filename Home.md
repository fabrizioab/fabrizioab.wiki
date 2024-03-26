---
**INTRODUCCIÓN A LA PROGRAMACIÓN EN JUPYTER**
---
**Curso de ABASTECIMIENTO DE AGUA Y ALCANTARILLADO - SA253 - FIC UNI**
---
*Para crear un título principal como lo anterior se utiliza la siguiente secuencia:*
```marckdown
---
**INTRODUCCIÓN A LA PROGRAMACIÓN EN JUPYTER**
---
Curso de ABASTECIMIENTO DE AGUA Y ALCANTARILLADO - SA253 - **FIC UNI**
---
```
---
*Para crear secciones se utilizan la siguiente secuencia:*
```markdown
# Sección 1
# Sección 2
## Sub-sección debajo de la sección 2
### Sub-sección debajo de la subsección 2.2
# Sección 3
```
---
# 1. FORMATO DE PÁRRAFOS
Para realizar diferentes formas al momento de escribir, como **negrita**, *cursivas*, ***cursiva y negrita***, listas, etc. Se pueden realizar de la siguiente manera:
```markdown
**Información general del curso**

- *Ciclo 9*

- _Créditos: 4_

- _Horas semanles: 6_

- *Pre requisito: HH113*

- ***Prof. PhD. Ing. Ronald Gutiérrez***
```

```python

```
**INFORMACIÓN GENERAL DEL CURSO:**

- *Ciclo 9*

- _Créditos: 4_

- _Horas semanles: 6_

- *Pre requisito: HH113*

- ***Prof. PhD. Ing. Ronald Gutiérrez***
---
# 2. LINKS DE PÁGINAS WEB
Para agregar enlaces de páginas web se debe realizar de la siguiente manera:

```markdown
[Frase que se verá en el párrafo](Link de la página web)
```
[PhD. Ing. Ronald Gutiérrez Llantoy](https://ronaldrgutierrez.com/)
---
# 3. TABLAS
`Python` utiliza los siguientes colores por defecto:

|**Nombre**|**Abreviatura**|**Color**|
| :---: | :---: | :---: |
| `blue` | <mark> b <mark> | azul |
| `green` | <mark> g <mark> | verde |
| `red` | <mark> r <mark> | rojo |
| `cyan` | <mark> c <mark> | cian |
| `magenta` | <mark> m <mark> | magenta |
| `yellow` | <mark> y <mark> | amarillo |
| `black` | <mark> k <mark> | negro |
| `white` | <mark> w <mark> | blanco? |
---
# 4. IMÁGENES
Las imágenes se colocan de la siguiente manera, es similar al del código para link de páginas web pero se le añade el signo de admiración _!_

```markdowm
![Logo de la UNI](https://upload.wikimedia.org/wikipedia/commons/f/f7/Uni-logo_transparente_granate.png)
```
![Logo de la UNI](https://upload.wikimedia.org/wikipedia/commons/f/f7/Uni-logo_transparente_granate.png)
Para poder cambiar el tamaño de la imagen, se tiene que realizar con código HTML como se muestra de la siguiente manera:
```HTML
<p align = "center">
    <img src = "https://upload.wikimedia.org/wikipedia/commons/f/f7/Uni-logo_transparente_granate.png"
         alt = "drawing"
         width = "100"/>
</p>
```
<p align = "center">
    <img src = "https://upload.wikimedia.org/wikipedia/commons/f/f7/Uni-logo_transparente_granate.png"
         alt = "drawing"
         width = "150"/>
</p>

Adicionalmente, cualquier captura de pantalla puede copiarse en una de estas celdas, siempre y cuando sea en formato _markdown_
```markdown
![image.png](attachment:image.png)
```
![image](https://github.com/fabrizioab/fabrizioab/assets/150717467/08a3bd5c-489b-4553-9b49-3ce0fc604f7f)
---
# 5. LaTeX
Hay dos maneras de colocar texto en formato LaTeX:
```markdown
- Dentro del mismo párrafo, colocando solo: ${contenido}$
- Que aparezca solo la ecuación en el centro como párrafo aparte: $${contenido}$$
```
En el siguiente link se puede realizar cualquier tipo de formulación en formato LaTeX

[Fórmulas en LaTeX](https://latex.codecogs.com/eqneditor/editor.php?lang=es-es)
La siguiente ecuación aparece en esta misma línea: $V = \frac{R^{2/3}\times S^{1/2}}{n}$

La siguiente ecuación aparecerá de manera independiente en un solo párrafo: $$V = \frac{R^{2/3}\times S^{1/2}}{n}$$
---
***
