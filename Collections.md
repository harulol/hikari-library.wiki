The library also provides some simple implementations of a few collection types to aid Java a bit.

## Property & MutableProperty

With the introduction of lambdas from Java 8 and the Streams API, Java could support a lot of functional programming patterns. But the provided encapsulation `Optional` sucks compared to for example, Scala's `Option` family.

These are basically Java's `Optional`s on steroids. They encapsulate a data value, and provide null-safe methods to do computations and checks on it. To wrap a value in a `Property`, we invoke its factory method:

```java
Property.of(value); // => returns a Property<T> with T being value's type
```

The property has a few useful methods like `#ifPresent`, which only applies the provided function only if the `Property` contains a non-null value.
Or `#map`, which applies a function and retrieves its return value only if the `Property` contains a non-null value.

There are also simple checks like `isPresent` just because.

`MutableProperty`s are just `Property`s but their values can be reassigned. Assignments on `Property`s will throw an exception. `MutableProperty` can be viewed as a way to pass data by-reference. I have never used them this way but it's a way I guess.
Also, uhh `MutableProperty` extends `Property`.

```java
public void getLength(final List<?> list, final Property<Integer> length) {
    length.set(list.size());
}

public void main() {
    final List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
    final Property<Integer> length = Property.<Integer>empty().toMutable(); // Creates a mutable property, currently null.
    getLength(list, length);

    System.out.println(length.get()); // 5
}
```

## Tuples

Tuples with small size are used a lot, so the library provides a set of 4 tuples, `Pair`, `Triplet`, `Quadruplet` and `Quintuplet`. Tuples can be created using their factory methods `#of` respectively.

Idk, that's all there is to them. They're just data classes.

```java
final Pair<String, String> hellos = Pair.of("Hello", "World");
hellos.getFirst(); // -> Hello
hellos.getSecond(); // -> World
```

## Lazy References

Sometimes you want to calculate something once and then cache the result, then just keeps getting that result for later calls. This is easily done using a simple null check in Java.

But I just have a `LazyReference` class just because why not?

```java
String value = null; // No data

String getValue() {
    if(value == null)
        value = functionToCalculateValue();
    return value;
}
```
is the same as
```java
LazyReference<String> value = LazyReference.of(() -> functionToCalculateValue());

String getValue() {
    return value.get();
}
```

Nothing special.