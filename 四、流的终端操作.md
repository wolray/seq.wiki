# 流的终端操作：消费与聚合
流作为一种中间数据结构，它的最终目的必然是消费或者聚合，故而二者都被称之为终端操作。他们的区别主要体现于返回值是否是`void`。在某些特殊场景下，聚合之后的集合依然是一个流，所以有些终端操作同时也是链式调用，例如`reverse`，`sort`，`toList`，`toSet`。

## consume
`consume`是流的第一个方法，它直接声明于定义中，其作用等价于`Iterable`的`forEach`，意味着对元素挨个消费
```java
public interface Seq<T> {
    void consume(Consumer<T> consumer);
}
```
### consumeIndexed
带下标消费
```java
default void consumeIndexed(IndexObjConsumer<T> consumer) {...}
```

## fold
除了普通的遍历元素挨个消费之外，在函数式语言中还有一个十分常见的概念`fold`，例如在Haskell里，`foldr`(fold right)的类型签名如下
```haskell
foldr :: (a -> b -> b) -> b -> [a] -> b
```
看起来很复杂，翻译到`Seq`的语境下其实很简单
```java
default <E> E fold(E init, BiFunction<E, T, E> function) {...}
```
即给定一个类型为`E`初始对象，由该对象与类型为`T`的流的第一个元素作用，返回一个新的`E`，而后与第二个元素作用，依此类推，直到所有元素遍历完，并返回最终`E`
### foldInt/Double/Long/Boolean
出于性能考虑，本项目专门对原生类型提供了定制的fold
```java
// int
default int foldInt(int init, IntObjToInt<T> function) {...}
// double
default double foldDouble(double init, DoubleObjToDouble<T> function) {...}
// long
default long foldLong(long init, LongObjToLong<T> function) {...}
// boolean
default boolean foldBoolean(boolean init, BooleanObjToBoolean<T> function) {...}
```

## reduce
在很多语言中，例如Scala和Kotlin，`reduce`与`fold`是相似的概念，唯一的区别仅在于`fold`需要一个初始值，而`reduce`不需要（或者说拿第一个元素作为初始值），而在Java中，它们都被称为`Collectors.reducing`

在本项目中，为了适配更为常见的业务场景，`reduce`含义发生了变化，它与`fold`一样需要传入一个初始对象，这个对象就像是一个吃货一样，会挨个吃掉流里的所有元素，并最终返回它自己。所以`reduce`本质上就是一种特殊的`fold`，更适用于Java语言的语法特性。

```java
default <E> E reduce(E des, BiConsumer<E, T> accumulator) {...}
```
`reduce`的典型用法，就是将流聚合为一个集合类型`Collection`，例如`ArrayList`
```java
List<Object> reduce = reduce(new ArrayList<>(), List::add);
```
当然，传统的做法也支持，只不过实现起来会复杂很多，使用场景相比也十分稀少
```java
default T reduce(BinaryOperator<T> binaryOperator) {...}
```

## Reducer
在上文`reduce`定义的基础上，我们可以进一步抽象出名为`Reducer`的标准接口：它有三个方法，`supplier`提供用于聚合的容器或者累加器，`accumulator`用于对聚合容器/累加器同每一个元素依次添加/累加，`finisher`用于对完成操作后的聚合容器/累加器进行后处理
```java
public interface Reducer<T, V> {
    Supplier<V> supplier();
    BiConsumer<V, T> accumulator();
    Consumer<V> finisher();
}
```
`Reducer`这个接口类似于`java.util.stream.Collector`的设计，但是更为简洁，更容易让人类理解。还是以`List`举例，如果我们要设计一个`toList`类并实现`Reducer`，那`supplier`就是`new ArrayList()`，`accumulator`就是`List::add`，`finisher`就是`null`。

有了`Reducer`，流的聚合便也有了标准接口
```java
default <E> E reduce(Reducer<T, E> reducer) {...}
```

值得提到的是，由于`Reducer`本身的纯函数特性，它完全支持多重嵌套的聚合操作，同时也可递归可无限套娃，后文会有具体介绍


### 构造Reducer
```java
static <T, V> Reducer<T, V> of(Supplier<V> supplier, BiConsumer<V, T> accumulator) {...}
// finisher可有可无
static <T, V> Reducer<T, V> of(Supplier<V> supplier, BiConsumer<V, T> accumulator, Consumer<V> finisher) {...}
```

## Transducer
`Reducer`在流的聚合场景是不完备的，很多时候，聚合完成后还需要进行一次转化。以`join`为例，要将(1, 2, 3, 4)这样一个流以加号(+)为分隔符，聚合为`String`，使用`reduce`的思路，可以这么实现
```java
Seq<Integer> seq = Seq.of(1, 2, 3, 4);
StringJoiner joiner = seq.reduce(new StringJoiner("+"), (j, i) -> j.add(i.toString()));
String result = joiner.toString();
```
可以看到，`reduce`之后的结果是一个`StringJoiner`，并不是我们最终需要的`String`。那怎么把这个过程抽象为一个标准函数式接口呢？答案是：引入`Transducer`，即`Reducer`+`Transformer`
```java
public interface Transducer<T, V, E> {
    Reducer<T, V> reducer();
    Function<V, E> transformer();
}
```
它只比`Reducer`多一个接口，可以将`reduce`之后的结果`V`，进一步映射为一个`E`。其构造方式如下：
```java
static <T, V, E> Transducer<T, V, E> of(Supplier<V> supplier, BiConsumer<V, T> accumulator, Function<V, E> transformer) {...}
static <T, V, E> Transducer<T, V, E> of(Reducer<T, V> reducer, Function<V, E> transformer) {...}
```
值得一提的是，熟悉`Collector`的朋友可能会注意到它和、`Transducer`的相似，事实上`Collector`就完全可以看作是`Transducer`的原型参考，它的缺陷是强制三个泛型参数，在不需要事后转换的情况下，也无法退化为只有两个泛型参数的接口，所以认知成本很高。
当然，`Collector`也可以无缝转化为`Transducer`：
```java
static <T, V, E> Transducer<T, V, E> of(Collector<T, V, E> collector) {
    return of(Reducer.of(collector.supplier(), collector.accumulator()), collector.finisher());
}
```
有了`Transducer`，就可以对`join`操作进行标准化实现
```java
// (1, 2, 3, 4) -> join("+", i -> i.toString()) -> "1+2+3+4"
static <T> Transducer<T, StringJoiner, String> join(String sep, Function<T, String> function) {
    return Transducer.of(() -> new StringJoiner(sep), (j, t) -> j.add(function.apply(t)), StringJoiner::toString);
}
```

## 内置聚合函数
### 聚合为集合类型
#### toList
聚合为[`SeqList`](https://github.com/wolray/seq/wiki/definition#seqlist)
```java
// Reducer
static <T> Reducer<T, ArraySeq<T>> toList() {...}
// Seq
default ArraySeq<T> toList() {...}
```

#### toSet
聚合为[`SeqSet`](https://github.com/wolray/seq/wiki/definition#seqset)
```java
// Reducer
static <T> Reducer<T, SeqSet<T>> toSet() {...}
// Seq
default SeqSet<T> toSet() {...}
```

#### toConcurrent
聚合为[`ConcurrentSeq`](https://github.com/wolray/seq/wiki/definition#concurrentseq)
```java
// Reducer
static <T> Reducer<T, ConcurrentSeq<T>> toConcurrent() {...}
// Seq
default ConcurrentSeq<T> toConcurrent() {...
```

#### toLinked
聚合为[`LinkedSeq`](https://github.com/wolray/seq/wiki/definition#linkedseq)
```java
// Reducer
static <T> Reducer<T, LinkedSeq<T>> toLinked() {...}
// Seq
default LinkedSeq<T> toLinked() {...}
```

#### collect
聚合为其他`Collection`
```java
// Reducer
static <T, C extends Collection<T>> Reducer<T, C> collect(Supplier<C> des) {...}
// Seq
default <C extends Collection<T>> C collectBy(IntFunction<C> constructor) {...}
```

### 数学函数
#### count
统计个数
```java
// Reducer
// (1, 2, 3, 4) -> count() -> 4
static <T> Transducer<T, int[], Integer> count() {...}
// 按照条件计数
// (1, 2, 3, 4) -> count(isEvent) -> 2
static <T> Transducer<T, int[], Integer> count(Predicate<T> predicate) {...}
// Seq
default int count() {...}
```

#### sum
求和为`double`
```java
// 求和为Double
// (1, 2, 3, 4) -> sum(i -> i) -> 10.0
static <T> Transducer<T, double[], Double> sum(ToDoubleFunction<T> function) {...}
```

#### sumInt/sumLong
求和为`int`/`long`
```java
// (1, 2, 3, 4) -> sumInt(i -> i) -> 10.0
static <T> Transducer<T, int[], Integer> sum(ToIntFunction<T> function) {...}
// (1, 2, 3, 4) -> sumLong(i -> i) -> 10L
static <T> Transducer<T, long[], Long> sum(ToLongFunction<T> function) {...}
```

#### average
求平均
```java
// (1, 2, 3, 4) -> average(i -> i) -> 2.5
static <T> Transducer<T, double[], Double> average(ToDoubleFunction<T> function) {...}
```
求加权平均
```java
// (1, 2, 3, 4) -> average(i -> i, i -> i) -> 3.0
static <T> Transducer<T, double[], Double> average(ToDoubleFunction<T> function, ToDoubleFunction<T> weightFunction) {...}
```
