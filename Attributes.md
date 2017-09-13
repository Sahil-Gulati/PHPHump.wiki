

# Attributes of PHPHump

`PHPHump` exposes no. of attributes to choose from, Obviously it depends on your use case. When we move towards the world of programming there are number of things which we usually come across. One of the important thing is `if-else`. Probably this can not be forgotten in any programming language. `HTML` tags do not support such things that you can specify condition and on the basis of which a template of HTML or Page is executed. `PHPHump` gives you a combination of `PHP` and `HTML` attributes to achieve this. 

**`Note:`** Each attribute is **case-sensitive**

## hump-if

`hump-if` attribute has a very simple syntax in which we can use single conditions like checking the existence of the variable or not and checking the existence of array index or not. The syntax of `hump-if` is as follows.

```HTML
<div hump-if="variableName">   <!--- check for isset likewise in php -->
    <!--- content goes here -->
</div>
<div hump-if="not(variableName)"> <!--- check for !isset likewise in php -->
    <!--- content goes here -->
</div>
<div hump-if="variableName->someArrayIndex->nestedIndex"> <!--- check for isset($variableName['someArrayIndex']['nestedIndex']) likewise in php -->
    <!--- content goes here -->
</div>
<div hump-if="not(variableName->someArrayIndex->nestedIndex)"> <!--- check for !isset($variableName['someArrayIndex']['nestedIndex']) likewise in php -->
    <!--- content goes here -->
</div>
```

**Note:** Nested `hump-if` are allowed.