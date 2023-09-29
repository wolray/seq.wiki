# 流的定义与衍生类型

## 定义
### 一元流
在其他所有语言里你能见到的流的实现，本质上都是一元流。二元流、三元流是本框架独一无二的特性。它们在本质都是一个`consumer` of callback，根据`consumer`的参数个数不同，流可以自然的分为一元，二元，以及理论上任意正整数维度的多元。
```java
public interface Seq<T> {
    void consume(Consumer<T> consumer);
}
```

### 二元流
二元流天生对应`Map`，有许多衍生特性
```java
public interface Seq2<K, V> {
    void consume(BiConsumer<K, V> consumer);
}
```

### 三元流
本项目最高实现到三元流，使用场景比较少
```java
public interface Seq3<A, B, C> {
    void consume(Consumer3<A, B, C> consumer);
}

public interface Consumer3<A, B, C> {
    void accept(A a, B b, C c);
}
```

## 衍生类型
在定义了一元流、二元流的基础上，可以进一步推导出许多衍生的接口或实现，这些衍生类型能与Java原生数据结构进行完美的融合，为它们赋予强大的流式特性。

![seq-classes](https://github.com/wolray/seq/blob/master/images/seq-classes.svg)

上图为`Seq`相关衍生类型的继承关系图，椭圆为`interface`，方形为`class`，具体介绍见下文


### 衍生接口
#### 可迭代流 ItrSeq
它既是`Iterable`，也是`Seq`，并提供一个额外的默认`zip`方法
```java
public interface ItrSeq<T> extends Iterable<T>, Seq<T> {
    // (1, 2, 3, 4) -> zip(0) -> (1, 0, 2, 0, 3, 0, 4, 0)
    default ItrSeq<T> zip(T t) {...}
}
```

#### 可数流SizedSeq
它在`ItrSeq`基础上更进一步，同时提供`size`和`isEmpty`方法，以及默认的`isNotEmpty`方法，可以直接对应`Collection`，后面的众多衍生实现类都直接继承`SizedSeq`。
```java
public interface SizedSeq<T> extends ItrSeq<T> {
    // (1, 2, 3, 4) -> size() -> 4
    int size();
    // (1, 2, 3, 4) -> isEmpty() -> false
    boolean isEmpty();
    // (1, 2, 3, 4) -> isNotEmpty() -> true
    default boolean isNotEmpty() {...}
}
```

#### List衍生流SeqList
既是`List`也是`SizedSeq`，是对JDK原生`List`的极大扩展
```java
public interface SeqList<T> extends SizedSeq<T>, List<T> {}
```

#### Set衍生流SeqSet
既是`Set`也是`SizedSeq`，是对JDK原生`Set`的极大扩展
```java
public interface SeqSet<T> extends SizedSeq<T>, Set<T> {}
```

#### Queue衍生流SeqQueue
既是`Queue`也是`SizedSeq`，是对JDK原生`Queue`的极大扩展
```java
public interface SeqQueue<T> extends SizedSeq<T>, Queue<T> {}
```

### JDK集合类的流式扩展
#### ArraySeq
JDK内置`ArrayList`的流式扩展，自带它的全部方法和功能，同时也是个`SizedSeq`。除了能提供全部流式特性外，还可以添加一些额外方法，例如`swap`

用于`toList`
```java
public class ArraySeq<T> extends ArrayList<T> implements SizedSeq<T> {
    // (1, 2, 3, 4) -> swap(1, 2) -> (1, 3, 2, 4)
    public void swap(int i, int j) {...}
}
```

#### LinkedSeq
JDK内置`LinkedList`的流式扩展
```java
public class LinkedSeq<T> extends LinkedList<T> implements SeqList<T>, SeqQueue<T> {...}
```

#### LinkedSeqSet
JDK内置`LinkedHashSet`的流式扩展

用于`toSet`, `distinct`
```java
public class LinkedSeqSet<T> extends LinkedHashSet<T> implements SeqSet<T> {...}
```

#### ConcurrentSeq
JDK内置`ConcurrentLinkedQueue`的流式扩展，用于在多线程环境下进行聚合操作

用于`toConcurrent`
```java
public class ConcurrentSeq<T> extends ConcurrentLinkedQueue<T> implements SizedSeq<T> {...}
```

### 流式代理
除了可以利用上述的JDK原生集合类型的扩展，很多时候用户拿到的已经是一个现成的`List`或者`Set`了，这种情况，将它们变成流式API的最佳办法并不是创建一个新的`Seq`，而是使用代理
```java
// collection代理，用处很少
static <T> SeqCollection<T> ofCollection(Collection<T> collection) {...}
// list代理
static <T> SeqList<T> ofList(List<T> list) {...}
// queue代理
static <T> SeqQueue<T> ofQueue(Queue<T> queue) {...}
// set代理
static <T> SeqSet<T> ofSet(Set<T> set) {...}
```