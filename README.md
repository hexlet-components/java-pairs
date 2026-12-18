<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=java-pairs">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# java-pairs

[![CI](https://github.com/hexlet-components/java-pairs/actions/workflows/javaci.yml/badge.svg)](https://github.com/hexlet-components/java-pairs/actions/workflows/javaci.yml)
[![Check](https://github.com/hexlet-components/java-pairs/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/java-pairs/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=java-pairs), образовательного проекта.

[![Package](https://jitpack.io/v/hexlet-components/java-pairs.svg)](https://jitpack.io/#hexlet-components/java-pairs)

## Functions for working with Pairs

```java
import static io.hexlet.pairs.Pair.car;
import static io.hexlet.pairs.Pair.cdr;
import static io.hexlet.pairs.Pair.cons;
import static io.hexlet.pairs.Pair.pairToString;
import static io.hexlet.pairs.Pair.isPair;
```

## Usage examples

```java
var pair = cons(1, 2);

var one = car(pair); // one = 1;
var two = cdr(pair); // two = 2;

var isPair = isPair(pair); // isPair == true;

var result = pairToString(pair); // pair = "(1, 2)";
```
