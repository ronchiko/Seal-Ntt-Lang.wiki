# Seal Ntt Lang Syntax

Seal-Ntt syntax is very simple.
Each line can either be a property or a comment.

If a line starts with `#` then its a comment, and it will be ignored.
Otherwise a property definition look like:
```
<property> <value>
```

By default, Ntt has 2 default types string & number.
Additionally you can add your own types while embedding Seal-Ntt.

To call a function you simply type its name and then some arguments, like so
```
[func] <arg> <arg> ...
```
Where each `arg` can be a function call too.

For readability, `'('` & `')'` are also treated as whitespace characters, if for example we have property a and some function F that takes 2 numbers,
we can write:
```
a F F 1 2 F 3 4
```
Which means a=F(F(1,2),F(3,4)).
To make our template more readable we can write:
```
a F (F 1 2) (F 3 4)
``` 
or 
```
a F(F(1 2) F(3 4)
```
Which mean the same thing as the first template.