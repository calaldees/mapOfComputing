Object Orientation
==================

* [500 Lines or Less: A Simple Object Model](https://aosabook.org/en/500L/a-simple-object-model.html)
    * > While on the surface the mechanisms that different object-oriented programming languages provide to the programmer are very similar, the details can vary a lot
    * > Understanding the differences between different object models can be interesting. They often reveal the family resemblance between different languages.
    * > This chapter explores the implementation of a series of very simple object models. It starts out with simple instances and classes, and the ability to call methods on instances. This is the "classical" object-oriented approach that was established in early OO languages such as Simula 67 and Smalltalk. This model is then extended step by step, the next two steps exploring different language design choices, and the last step improving the efficiency of the object model. The final model is not that of a real language, but an idealized, simplified version of Python's object model.

* [Why OO Sucks](http://harmful.cat-v.org/software/OO_programming/why_oo_sucks) 2000 - Joe Armstrong (Creator of [[erlang]])
    * [Joe Is Wrong](http://goran.krampe.se/2009/06/26/joe-is-wrong/) - a rebuttle

* [Background: how we got the generics we have](https://cr.openjdk.java.net/~briangoetz/erasure.html) - Or, how I learned to stop worrying and love erasure

* Class [[diagrams]]


    * RTS - Create an OO structure for ...
        * C&C
            * [C&C in browser](https://www.adityaravishankar.com/projects/games/command-and-conquer/)
            * [C&C video example](https://www.youtube.com/watch?v=uqTqBoEkyAA&feature=youtu.be&t=180)
        * GameObject
            * Position
            * Health
            * Size
            * Armour
            * GetFrame
            * Cost
            * visibleDistance
        * Structure
            * EnergyRequired
        * Factory
            * Build?
            * canProduce
        * Direction
        * Unit
            * Move
            * Direction
            * Speed
            * Turn rate
        * OffensiveUnit
            * dameageType
            * rateOfFire
            * range
        * Infantry
        * Tank
            * Turret Direction
        * Carrier
            * ?
        * AerialUnit
        * Turret
            * ? (This is why interfaces are king)


* [Why `extends` is evil](https://www.javaworld.com/article/2073649/core-java/why-extends-is-evil.html)
    * [javlib/Utils/Types/Integer](https://github.com/calaldees/javalib/tree/master/lib/Utils/Utils/Types/Integer)

Not OOP
-------
Where to put this?
* [Data-Oriented Design (Or Why You Might Be Shooting Yourself in The Foot With OOP)](https://gamesfromwithin.com/data-oriented-design) #data-oriented-deign

[erlang]: erlang.md "Erlang"
[diagrams]: diagrams.md "Diagrams"
