## Agenda
* Simple Factory
* Factory Method
* Abstract Factory


## References
* [Factory Method](https://refactoring.guru/design-patterns/factory-method)
* [Abstract Factory](https://refactoring.guru/design-patterns/abstract-factory)


## Reading List
* [If-else trees](https://blog.mjouan.fr/if-else-trees-vs-solid-principles/)

## Source Code

### Simple Factory

* [Base case](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v0/src/main/java/com/scaler/lld/design/creational/tax/TaxCalculator.java)
* [Refactored with Simple Factory](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v1/src/main/java/com/scaler/lld/design/creational/tax/TaxCalculator.java)

### Abstract Factory and Factory methods
* [Factory Method](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v2/src/main/java/com/scaler/lld/design/creational/theme/Theme.java#L8)
* [Abstract Factory](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v2/src/main/java/com/scaler/lld/design/creational/theme/ThemeComponentFactory.java)

## Assignment

Modify theme package to allow client to dynamically create themes instead of [hardcoding](https://github.com/kanmaytacker/design-patterns/blob/june-factory-v2/src/main/java/com/scaler/lld/design/creational/theme/Client.java#L8) it.

Currently, only primary theme is being used but the client should be able to switch to dark theme based on input. You can assume the input is a constant in the client file.

Effort - `~30 minutes`


