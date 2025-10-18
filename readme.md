CSS 
Cascading style sheet - a language that is used to describe the style of a document

Basic Syntax 

Selector 
h1 {
    color : red ; (; is the statement terminator | good practice to write code)
}
Including style 

Inline
<h1 style = "color:red"> Hello World

<style> tag
<style> 
h1 {
    color : red ;
}

</style>

Using external stylesheet

Writing CSS in a separate doc and linking with Html

priority 
inline >> external stylesheet

Properties of CSS

color : To use foreground color 
color : red ;

background-color : pink; // Used to set background color

color Systems :

RGB  /// Red , Green , Blue | range - 0 to 255
Color : rgb (255,0,0) | red
color : rgb (0,255,0) | green
color : rgb (0,0,255) | green

HEX (Hexadecimal) (0 to 15) | 0 to 9 & a to f

color : #ff0000; | red
color : #00ff00; | green
color : #0000ff  | blue 

Selectors 
* {} - Universal selector

Element Selector 
h1 {} 

ID selector
# {} 
#myid {}

Class selector 
.myClass {} 
