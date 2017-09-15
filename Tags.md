


# Tags of PHPHump

`PHPHump` also exposes few tags, though they are few but can proved powerful while implementation of the complex structure. Each tag module has its own working which can be different in terms of attributes of `PHPHump`. Each tag specified in the documentation are `case-sensitive`.


## humpSwitch
In other programming languages we often worked with switch to avoid `if-else` when matching the string is our main concern. Here `humpSwitch`'s syntax will speak itself about it. Take a look at it.

```HTML
<humpSwitch switch-over="someVariable">
    <humpCase case="x">
         <!--- Some Content Here, This will execute when variable `someVariable` as value x -->
    </humpCase>

    <humpCase case="y">
         <!--- Some Content Here, This will execute when variable `someVariable` as value y -->
    </humpCase>
        
    <humpDefault>
         <!--- Some Content Here, This will execute when variable `someVariable` as value is other than x and y -->
    </humpDefault>
</humpSwitch>
```
