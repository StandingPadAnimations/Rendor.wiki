In Rendor, a function is created with the `edef` keyword and any name:
``` 
edef foo()
{
    echo("Hello World")
}
```

The only required function is main, which acts as the entry point for the program. 

Any function (except main) also can have arguments like: 
```
edef foo(bar)
{
    echo(bar)
}
```
Then you would call it like:
```
foo("Hello World")
```