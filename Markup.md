TODO: document markup here

Every comic starts with a `<scene>`, in the scene you can place your elements.

elements:
* `<label>`
* `<drawing>`
* `<actor>`

### label
You can add labels to a scene, this is basically just text in a frame.
Inside the `<label>` you can put an optional `<tspan>` element. You can find more about the tspan element somewhere below.

### drawing
You can draw lines using `<drawing>`. Inside the drawing you have to put at least two `<point>` elements. You can add the attributes `x` and `y` to set the position of a point. There will drawn a line between the points you make.

### actor
An actor is a character in your commic. The actor can be positioned easily by using the [editor](cmx.io/edit/)  . Just drag the points to move the character. There will be placed a new attribute `pose` automatically to your code. This attribute contains a whole lot of numbers for the position data.
The actor attribute can have another attribute: `bubble`. Every bubble has text and a line. If you want to use enters in your bubble, or more pieces of text but only one line. You'll have to use the `tspan` attribute. More about that below.