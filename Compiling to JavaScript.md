# Compiling Aivika to JavaScript

The Aivika package can be compiled to JavaScript with help of the [Haste](http://haste-lang.org) compiler. 

It seems to be working except for one thing: when running the simulation, you should provide in specs a random number generator that would be compilable to JavaScript. 

The simplest one provided by the `SimpleGenerator` data constructor seems to be broken as it is based on the standard random number generator that probably calls a POSIX function, because of which we can see a strange error in the JavaScript console:

`Uncaught ReferenceError: gettimeofday is not defined`

There are at least two possible solutions.

If your model does not use the random number generator at all but you must define it in the simulation specs nevertheless, then it is enough to define a fake generator using the `CustomGenerator01` data constructor like this:

`specs = { .., spcGeneratorType = CustomGenerator01 $ return 0 }`

This is obviously a temporary solution. 

But if your model does need a random number generator then it must be still provided. A possible solution would be to use some JavaScript library and call it from the mentioned `CustomGenerator01` constructor, or write your own in Haskell possibly determined with some specified seed, or use another one that would be compilable to JavaScript.