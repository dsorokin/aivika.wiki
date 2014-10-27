# Compiling Aivika to JavaScript

The Aivika package can be compiled to JavaScript with help of the [Haste](http://haste-lang.org) compiler. 

It seems to be working except for one thing: when running the simulation, you should provide in specs a random number generator that would be compilable to JavaScript. 

The simplest one provided by the `SimpleGenerator` data constructor seems to be broken as it is based on the standard random number generator that probably calls a POSIX function, because of which we can see a strange error in the JavaScript console:

`Uncaught ReferenceError: gettimeofday is not defined`

There are at least two possible solutions. The first one is the simplest and sufficient for the most of use cases.

You can define a generator with an initial seed using the `SimpleGeneratorWithSeed` data constructor. It works but the sequence of pseudo-random numbers will be uniquely determined by the seed value specified.

Another possible solution is to provide a custom random number generator with help of the `CustomGenerator01` data constructor. Such a generator can be defined in JavaScript or Haskell.
