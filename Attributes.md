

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

## hump-loop

`hump-loop` Loop, which is also an important language module on which we are completely dependent in most cases, when a required work is to be done number of times. Syntax is as follows:

```HTML
<div hump-loop="variableName as value"> <!--- this div will also be repeated-->
        <!--- content goes here -->
</div> 
<div hump-loop="variableName as key -> value"> <!--- this div will also be repeated-->
        <!--- content goes here -->
</div>  
```

**Note:** Nested `hump-loop` are allowed.

## hump-while

`hump-while` While, which is also an important language module which can be used to repeat a given computation number of times. This module comes with an attribute `counter-type` on the basis of which we decrements and increments a counter. Using wrong values inside` hump-while` attribute and `counter-type` can lead to to generating of infinite-loop. Syntax is as follows:

```HTML
<div hump-while="variableName" counter-type="decr"> <!--- this div will also be repeated-->
        <!--- content goes here -->
</div> 
<div hump-while="variableName" counter-type="incr"> <!--- this div will also be repeated-->
        <!--- content goes here -->
</div>
```

**Note:** Indefinite values can lead to infinite loop and it will continue till the value of variable given in `hump-loop` comes to `0`<br/>
**Note:** Nested `hump-while` are allowed.

## hump-attribute

`hump-attribute` is not something related to a programming language. Usually we met some of the computation in `PHP` where we input tags attribute from `PHP`. Now it will more easy to have such things with `hump-attribute` in which we input an array, where `key` will be the name of the attribute and `value` will be the value of attribute. Its syntax is as follows.

```HTML
<div hump-attribute="someArrayOfAttributes">  <!--- hump-attribute value can be static -->
    <!-- Content goes here -->
</div> 
<div hump-attribute="#[someVariable]#">  <!--- hump-attribute value can be dynamic -->
    <!-- Content goes here -->
</div>
```

**Note:** `hump-attribute` has internal processing which will keep on rejecting keys and values on empty.