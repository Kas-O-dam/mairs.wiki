The mai on python is most developed edition among others. It has the biggest kit of functions and most new methods maishniks do on python. Mai unpublished to PyPl now, because it is very small for publishing to pip. You can import Mai by pip in future, when its was more functional.
You need copy git repository to your project at the moment:
```shell
git clone https://github.com/dinskoy/mai
```
Import from new mai directory:
```python
import mai.python.field as mai
```
Your file is ready to work with mai
### system
First of all, let talking about class Field, this is a main class of all library, it has all methods for work. Field is workspace as cartesian coordinate system in fact, work without it, is impossible. For create object field, you must specify axises x and y as int type and if you need for that, default char, which in default is None.
```python
canva = mai.Field(x:int, y:int, char:string or None)
```
mai has three units: sequence, layer and tile. The easiest to understand relation from tile, tile is class of one character in canva, isn't need now, this is class was created for future ideas. It has property of character (tile.char) and for rgba (tile.rgba), which doesn't use now, so 'char' can be a string type ('0', '@', even 'sakjbiwrrbw') and None type, the None is mean full transparency, WARNING! None - transparence, Space symbol - char type. You will know about this later. The next unit is layer - two level list with many tiles objects. Layer isn't so useless, then tile. Mai has a lot of functions with work with layers, for example: simple initialization do by function ```build_layer``` from class field
```python
layer = mai.build_layer(char:string or None)
```
char in default is None.
The coolest of features in mai is sequence. Sequence is property of field, with which you have a comfort console ui programming. It is usual global list with some layers in fact, but very need tool for everybody. For example you code chess game and have main heroes - figures, and checkered field. When player will turn, program must redraw field, put figures - it is painfully for programmer. In mai you create layer for field aaand... won't touch later to that! create second layer with figures and all! This look like this:
```python
canva = mai.Field(32, 32)
field = mai.build_layer()
#some cycles for create field to checkered
layer_for_figure = mai.build_layer()
#paste figures
all_layers = mai.unite([field, layer_for_figure])
```
Function unite return one layer from list of layers.
It's all great, but also need function for outputing layer, else user will play with lists
end XD, I shall write doc
