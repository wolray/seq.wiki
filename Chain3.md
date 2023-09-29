# 流的链式调用
链式调用是流的核心功能，它由一个流触发，返回一个新的流，中间可对数据进行映射、过滤、展平、开窗等等各种操作

## 流的映射 map
所谓流的映射，是指元素一对一转换，由一个类型为`T`的流转变为`E`的流，通常在各个语言中都用`map`来定义这类方法。

### 直接映射
```java
// (1, 2, 3, 4) -> map(i -> i + 10) -> (11, 12, 13, 14)
default <E> Seq<E> map(Function<T, E> function) {...}
```

### 带下标映射
```java
// (1, 2, 3, 4) -> mapIndexed((index, i) -> index % 2 == 0 ? i : i + 10) -> (11, 2, 13, 4)
default <E> Seq<E> mapIndexed(IndexObjFunction<T, E> function) {...}
```

```java
// 
// (1, 2, 3, 4) -> map(i -> i + 10, 2, i -> i + 100) -> (101, 102, 13, 14)
default <E> Seq<E> map(Function<T, E> function, int n, Function<T, E> substitute) {...}

// 仅对非空元素映射
// (1, 2, null, 4) -> mapMaybe(i -> i + 10) -> (10, 20, 40)
default <E> Seq<E> mapMaybe(Function<T, E> function) {...}

// 映射后过滤非空元素
// (1, 2, 3, 4) -> mapNotNull(i -> i % 2 == 0 ? null : i + 10) -> (10, 30)
// 等价于 map(function).filterNotNull()
default <E> Seq<E> mapNotNull(Function<T, E> function) {...}
```

### 元素过滤 filter
```Java
// (1, 2, 3, 4) -> filter(i -> i % 2 == 0) -> (2, 4)
default Seq<T> filter(Predicate<T> predicate) {...}

// 以及只在前n项里过滤
// (1, 2, 3, 4) -> filter(2, i -> i % 2 == 0) -> (2, 3, 4)
default Seq<T> filter(int n, Predicate<T> predicate) {...}

// 带下标过滤
// (1, 2, 3, 4) -> filterIndexed((index, i) -> index % 2 == 0) -> (1, 3)
default Seq<T> filterIndexed(IndexObjPredicate<T> predicate) {...}
```

其他过滤方法
```Java
// 取collection交集
// (1, 2, 3, 4) -> filterIn([3, 4, 5]) -> (3, 4)
default Seq<T> filterIn(Collection<T> collection) {...}

// 取map交集
// (1, 2, 3, 4) -> filterIn({3: "x", 4: "y", 5: "z"}) -> (3, 4)
default Seq<T> filterIn(Map<T, ?> map) {...}

// 按类型过滤
// (dog, cat, rock, water) -> filterInstance(Animal.class) -> (dog, cat)
default <E> Seq<E> filterInstance(Class<E> cls) {...}

// 按条件否过滤
default Seq<T> filterNot(Predicate<T> predicate) {...}
default Seq<T> filterNotIn(Collection<T> collection) {...}
default Seq<T> filterNotIn(Map<T, ?> map) {...}

// 非空过滤
// (1, 2, null, 4) -> filterNotNull() -> (1, 2, 4)
default Seq<T> filterNotNull() {...}
```

### 展平流 flatMap
可以认为`Seq`也是一种`Monad`，`flatMap`即是它的`bind`方法
```Java
// (1, 2, 3, 4) -> flatMap(i -> repeat(2, i)) -> (1, 1, 2, 2, 3, 3, 4, 4)
default <E> Seq<E> flatMap(Function<T, Seq<E>> function) {...}
```

### 按Optional展平 flatOptional
```Java
// (1, 2, 3, 4) -> flatOptional(i -> Optional.of(i + 10)) -> (11, 12, 13, 14)
default <E> Seq<E> flatOptional(Function<T, Optional<E>> function) {...}
```

### 处理元素 onEach
处理但不消费
```Java
// (1, 2, 3, 4) -> onEach(i -> print(i)) -> (1, 2, 3, 4) while print each
default Seq<T> onEach(Consumer<T> consumer) {...}

// 只处理前n项
// (1, 2, 3, 4) -> onEach(2, i -> print(i)) -> (1, 2, 3, 4) while print 1, 2
default Seq<T> onEach(int n, Consumer<T> consumer) {...}

// 带下标peek
// (1, 2, 3, 4) -> onEachIndexed((index, i) -> if (index % 2 == 0) print(i)) -> (1, 2, 3, 4) while print 2, 4
default Seq<T> onEachIndexed(IndexObjConsumer<T> consumer) {...}
```

### 提取前n项元素 take
```Java
default Seq<T> take(int n) {...}
```

### 流的部分消费 partial
只按照指定方式消费前n项，后面元素保留
```Java
// (1, 2, 3, 4) -> partial(2, i -> print(i)) -> (3, 4) while print 1, 2
default Seq<T> partial(int n, Consumer<T> substitute) {...}
```

### 翻转流 reverse
```Java
// (1, 2, 3, 4) -> reverse() -> (4, 3, 2, 1)
default ArraySeq<T> reverse() {...}
```

### 累加流 runningFold
```Java
// (1, 2, 3, 4) -> runningFold(0, (i, j) -> i + j) -> (1, 3, 6, 10)
default <E> Seq<E> runningFold(E init, BiFunction<E, T, E> function) {...}
```

### 去重 distinct
```Java
// (1, 1, 2, 2, 3) -> distinct() -> (1, 2, 3)
default Seq<T> distinct() {...}
// 也可以指定值函数去重
// (1, 1, 2, 2, 3) -> distinctBy(i -> i / 2) -> (1, 3)
default <E> Seq<T> distinctBy(Function<T, E> function) {...}
```

## 流的窗口函数
所谓窗口函数就是对流的元素按照某种规则进行局部聚合，每一个小组聚合为整体后，构成一个新的流。
聚合的逻辑通常有三种，按次数，按时间，按头尾元素特征。

### 每n个元素分为一组 chunked
```Java
// (1, 2, 3, 4, 5, 6, 7, 8) -> chunked(3) -> ([1, 2, 3], [4, 5, 6], [7, 8])
default Seq<ArraySeq<T>> chunked(int size) {...}
```

### 按条件局部分组 mapSub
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

### 按数量滑动开窗 windowed
```Java
// (1, 2, 3, 4) -> windowed(3, 1, true)  -> ([1, 2, 3], [2, 3, 4], [3, 4], [4])
// (1, 2, 3, 4) -> windowed(3, 1, false) -> ([1, 2, 3], [2, 3, 4])
// (1, 2, 3, 4) -> windowed(3, 2, true)  -> ([1, 2, 3], [3, 4])
// (1, 2, 3, 4) -> windowed(3, 2, false) -> ([1, 2, 3])
default Seq<ArraySeq<T>> windowed(int size, int step, boolean allowPartial) {...}
```

### 按时间开窗 windowedByTime
需要热流和异步流发布后才能完全发挥价值，效果与`windowed`类似，只不过将数量窗替换为了时间窗
