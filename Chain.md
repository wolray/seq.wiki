# 流的链式调用
链式调用是流的核心功能，它由一个流触发，返回一个新的流，中间可对数据进行映射、过滤、展平、开窗等等各种操作

## map
`map`代表流的映射，是指元素一对一转换，由一个类型为`T`的流转变为`E`的流，通常在各个语言中都用`map`来定义这类方法。

#### 直接映射
```java
// (1, 2, 3, 4) -> map(i -> i + 10) -> (11, 12, 13, 14)
default <E> Seq<E> map(Function<T, E> function) {...}
```

#### 带下标映射 mapIndexed
```java
// (1, 2, 3, 4) -> mapIndexed((index, i) -> index % 2 == 0 ? i : i + 10) -> (11, 2, 13, 4)
default <E> Seq<E> mapIndexed(IndexObjFunction<T, E> function) {...}
```

#### 分段映射 map
所谓分段，就是指前n项和后面的剩余项分别使用不同的方式映射，它本质上意味着映射函数是随下标可变的

典型的应用场景就是在读取CSV文件时需要对表头和数据采用不同的处理方式，又或者在将下划线转驼峰时，需要对第一个单词小写，并对后续的单词大写
```java
// (1, 2, 3, 4) -> map(i -> i + 10, 2, i -> i + 100) -> (101, 102, 13, 14)
default <E> Seq<E> map(Function<T, E> function, int n, Function<T, E> substitute) {...}
```

#### 仅对非空元素映射 mapMaybe
相当于先过滤非空，再做映射
```java
// (1, 2, null, 4) -> mapMaybe(i -> i + 10) -> (10, 20, 40)
default <E> Seq<E> mapMaybe(Function<T, E> function) {...}
```

#### 映射后过滤非空元素 mapNotNull
```java
// (1, 2, 3, 4) -> mapNotNull(i -> i % 2 == 0 ? null : i + 10) -> (10, 30)
default <E> Seq<E> mapNotNull(Function<T, E> function) {...}
```

## filter
`filter`指按照条件过滤元素

#### 直接过滤 filter
```java
// (1, 2, 3, 4) -> filter(i -> i % 2 == 0) -> (2, 4)
default Seq<T> filter(Predicate<T> predicate) {...}
```

#### 带下标过滤 filterIndexed
```java
// (1, 2, 3, 4) -> filterIndexed((index, i) -> index % 2 == 0) -> (1, 3)
default Seq<T> filterIndexed(IndexObjPredicate<T> predicate) {...}
```

#### 只在前n项里过滤 filter
```java
// (1, 2, 3, 4) -> filter(2, i -> i % 2 == 0) -> (2, 3, 4)
default Seq<T> filter(int n, Predicate<T> predicate) {...}
```

#### 过滤交集 filterIn
##### 取collection交集
```java
// (1, 2, 3, 4) -> filterIn([3, 4, 5]) -> (3, 4)
default Seq<T> filterIn(Collection<T> collection) {...}
```

##### 取map交集
```java
// (1, 2, 3, 4) -> filterIn({3: "x", 4: "y", 5: "z"}) -> (3, 4)
default Seq<T> filterIn(Map<T, ?> map) {...}
```

#### 按类型过滤 filterInstance
```java
// (dog, cat, rock, water) -> filterInstance(Animal.class) -> (dog, cat)
default <E> Seq<E> filterInstance(Class<E> cls) {...}
```

#### 按条件否过滤 filterNot/filterNotIn
```java
default Seq<T> filterNot(Predicate<T> predicate) {...}
default Seq<T> filterNotIn(Collection<T> collection) {...}
default Seq<T> filterNotIn(Map<T, ?> map) {...}
```

#### 非空过滤 filterNotNull
```
// (1, 2, null, 4) -> filterNotNull() -> (1, 2, 4)
default Seq<T> filterNotNull() {...}
```

## flatMap
`flatMap`即为流的展平，就是将流的每一个元素展开为一个新的流，并将他们合并到一起，通常用`flatMap`命名

如果你将`Seq`也看作是一种`Monad`，那`flatMap`即是它的`bind`方法
```java
// (1, 2, 3, 4) -> flatMap(i -> repeat(2, i)) -> (1, 1, 2, 2, 3, 3, 4, 4)
default <E> Seq<E> flatMap(Function<T, Seq<E>> function) {...}
```
展平流有一种特殊的场景，那是展平前后元素类型相同，即`T` -> `Seq`<`T`>，相同的类型签名为其带来了可递归的特性，从而可以推导出树的展平，或者说流式遍历

#### flatOptional
有些比较新的库会大量使用`Optional`，那相应的对多个`map`之后的`Optional`，可以使用`flatOptional`进行展平
```java
// (1, 2, 3, 4) -> flatOptional(i -> Optional.of(i + 10)) -> (11, 12, 13, 14)
default <E> Seq<E> flatOptional(Function<T, Optional<E>> function) {...}
```

## take
提取前n项元素
在Java Stream中这个方法叫`limit`，在Kotlin Sequence中这个方法叫`take`，这也是更为标准和通用的叫法
```java
default Seq<T> take(int n) {...}
```

## takeWhile
提取元素直到判定失败，后续的元素丢弃
```java
default Seq<T> takeWhile(Predicate<T> predicate) {...}
```
除此以外，还有一些衍生方法，例如相邻两两校验
```java
(1, 1, 1, 2) -> takeWhile(Integer::equals) -> (1, 1, 1)
default Seq<T> takeWhile(BiPredicate<T, T> testPrevCurr) {...}
```
以及根据映射函数两两校验
```java
(1, 1, 1, 2, 3) -> takeWhile(i -> i / 2, Integer::equals) -> (1, 1, 1, 2)
default <E> Seq<T> takeWhile(Function<T, E> function, BiPredicate<E, E> testPrevCurr) {...}
```

## drop
丢弃前n项元素，在Java Stream中这个方法叫`skip`，在Kotlin Sequence中这个方法叫`drop`，这也是更为标准和通用的叫法
```java
default Seq<T> drop(int n) {...}
```

## dropWhile
丢弃元素直到判定成功，后续元素保留
```java
default Seq<T> dropWhile(Predicate<T> predicate) {...}
```

## onEach
处理元素但不消费，在Java Stream中这个方法叫`peek`，在Kotlin Sequence中这个方法叫`onEach`，我们沿用Kotlin的称呼
```java
// (1, 2, 3, 4) -> onEach(i -> print(i)) -> (1, 2, 3, 4) while print each
default Seq<T> onEach(Consumer<T> consumer) {...}
```

#### 只处理前n项 onEach
```java
// (1, 2, 3, 4) -> onEach(2, i -> print(i)) -> (1, 2, 3, 4) while print 1, 2
default Seq<T> onEach(int n, Consumer<T> consumer) {...}
```

#### 带下标处理 onEachIndexed
```java
// (1, 2, 3, 4) -> onEachIndexed((index, i) -> if (index % 2 == 0) print(i)) -> (1, 2, 3, 4) while print 2, 4
default Seq<T> onEachIndexed(IndexObjConsumer<T> consumer) {...}
```

## partial
流的部分消费，只按照指定方式消费前n项，后面元素保留，称之为`partial`
```java
// (1, 2, 3, 4) -> partial(2, i -> print(i)) -> (3, 4) while print 1, 2
default Seq<T> partial(int n, Consumer<T> substitute) {...}
```

## reverse
翻转流，顾名思义，将流的元素从后往前翻转一遍。该方法需要将首先将流聚合为`List`，所以如果用在无限流上将会报错
```Java
// (1, 2, 3, 4) -> reverse() -> (4, 3, 2, 1)
default ArraySeq<T> reverse() {...}
```

## runningFold
累加流，即从第一个元素开始，后续每个元素都是前面n项和自己的累加，称之为`runningFold`
```java
// (1, 2, 3, 4) -> runningFold(0, Integer::sum) -> (1, 3, 6, 10)
default <E> Seq<E> runningFold(E init, BiFunction<E, T, E> function) {...}
```

## distinct
流的标准API之一，元素去重
#### 直接去重
```java
// (1, 1, 2, 2, 3) -> distinct() -> (1, 2, 3)
default Seq<T> distinct() {...}
```
#### 指定值函数去重 distinctBy
除了根据元素本身去重，也能指定值函数去重，称之为`distinctBy`
```java
// (1, 1, 2, 2, 3) -> distinctBy(i -> i / 2) -> (1, 3)
default <E> Seq<T> distinctBy(Function<T, E> function) {...}
```

## 流的窗口函数
所谓窗口函数就是对流的元素按照某种规则进行局部聚合，每一个小组聚合为整体后，构成一个新的流。
聚合的逻辑通常有三种，按次数，按时间，按头尾元素特征。

#### 每n个元素分为一组 chunked
```Java
// (1, 2, 3, 4, 5, 6, 7, 8) -> chunked(3) -> ([1, 2, 3], [4, 5, 6], [7, 8])
default Seq<ArraySeq<T>> chunked(int size) {...}
```

#### 按条件局部分组 mapSub
```Java
// 连续满足条件，分为一组，不满足即中断
// (1, 1, 2, 2, 2, 3, 4, 4, 5) -> mapSub(isEven) -> ([2, 2, 2], [4, 4])
default Seq<ArraySeq<T>> mapSub(Predicate<T> takeWhile) {...}

// 指定分组的聚合方式为toSet（默认为toList）
// (1, 1, 2, 2, 2, 3, 4, 4, 5) -> mapSub(isEven, toSet) -> ({2}, {4})
default <V> Seq<V> mapSub(Predicate<T> takeWhile, Reducer<T, V> reducer) {...}

// 指定分组的开始条件与结束条件，如下示例为奇数开启，偶数结束
// (1, 1, 2, 2, 2, 3, 4, 4, 5) -> mapSub(isOdd, isEven, toList) -> ([1, 1, 2], [3, 4])
default <V> Seq<V> mapSub(Predicate<T> first, Predicate<T> last, Reducer<T, V> reducer) {...}
```

#### 按数量滑动开窗 windowed
```Java
// (1, 2, 3, 4) -> windowed(3, 1, true)  -> ([1, 2, 3], [2, 3, 4], [3, 4], [4])
// (1, 2, 3, 4) -> windowed(3, 1, false) -> ([1, 2, 3], [2, 3, 4])
// (1, 2, 3, 4) -> windowed(3, 2, true)  -> ([1, 2, 3], [3, 4])
// (1, 2, 3, 4) -> windowed(3, 2, false) -> ([1, 2, 3])
default Seq<ArraySeq<T>> windowed(int size, int step, boolean allowPartial) {...}
```

#### 按时间开窗 windowedByTime
需要热流和异步流发布后才能完全发挥价值，效果与`windowed`类似，只不过将数量窗替换为了时间窗
