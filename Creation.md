# 流的构建

## 基于生成器表达式
回顾下`Seq`的定义
```java
public interface Seq<T> {
    void consume(Consumer<T> consumer);
}
```
由于该接口定义本身就是一个`FunctionalInterface`，所以可以直接用lambda表达式来直接创建流，它不需要引入新的关键字，但在性质上达到了众多支持生成器语言里`yield`关键字的效果，例如：
```java
// {code block} -> (0, 1, 2, 3, 4, 5, ...)
Seq<Integer> seq = c -> {
    c.accept(0);
    int i = 1;
    for (; i < 4; i++) {
        c.accept(i);
    }
    // 这是一个无限流
    while (true) {
        c.accept(i++);
    }
};
```

### 灵活的笛卡尔积
相比Scala里利用Monad特性而实现的for-yield语法，具有类生成器特性的`Seq`对笛卡尔积拥有更为强大而直接的支持：
```java
// -> (111, 112, 113, 121, 122, ...)
Seq<Integer> seq = c -> {
    for (int i = 1; i < 4; i++) {
        // 可加入任意逻辑
        for (int j = 1; j < 4; j++) {
            // 可加入任意逻辑
            for (int k = 1; k < 4; k++) {
                // 可加入任意逻辑
                c.accept(i * 100 + i * 10 + k);
            }
        }
    }
};
```

### 流式API实现
事实上，`Seq`的绝大多数流式API，本身就是靠生成器特性来实现的。以`map`，`filter`为例，它们的实现极其简单自然
```java
default <E> Seq<E> map(Function<T, E> function) {
    return c -> consume(t -> c.accept(function.apply(t)));
}

default Seq<T> filter(Predicate<T> predicate) {
    return c -> consume(t -> {
        if (predicate.test(t)) {
            c.accept(t);
        }
    });
}
```

## 基于现成元素
### 空流
```java
// empty() -> ()
static <T> Seq<T> empty() {...}
```

### 单位流
```java
// unit(1) -> (1)
static <T> Seq<T> unit(T t) {...}
```

### 基于可变参数
```java
// of(1, 2, 3, 4) -> (1, 2, 3, 4)
static <T> Seq<T> of(T... ts) {...}
```

### 基于Iterable
```java
// of([1, 2, 3, 4]) -> (1, 2, 3, 4)
static <T> Seq<T> of(Iterable<T> iterable) {...}
```

### 多个Iterable展开
```java
// flatIterable([1, 2], [3, 4]) -> (1, 2, 3, 4)
static <T> ItrSeq<T> flatIterable(Iterable<T>... iterables) {...}
```

### Optional展开
```java
// of(Optional.of(1)) -> (1)
static <T> Seq<T> of(Optional<T> optional) {...}
```

### 多个Optional展开
当元素为`Optional`时，会自动将其拆包并过滤掉空元素
```java
// optional Seq: of((of(Optional.of(1), Optional.of(2), Optional.empty(), Optional.of(4))) -> (1, 2, 4)
static <T> Seq<T> flat(Seq<Optional<T>> seq) {...}

// optional Iterable: of([of(Optional.of(1), Optional.of(2), Optional.empty(), Optional.of(4)]) -> (1, 2, 4)
static <T> ItrSeq<T> flatIterable(Iterable<Optional<T>> iterable) {...}
```

## 基于递推关系

### 元素重复
```java
// repeat(4, "x") -> ("x", "x", "x", "x")
static <T> ItrSeq<T> repeat(int n, T t) {...}
```

### 无种子递推
所谓无种子递推就是利用一个`Supplier`进行递推，其产生的元素未必每次一样，当使用`gen`方法时，这将会是一个无限流。而当使用`tillNull`方法时，则会在产生`null`元素时中止流。
```java
// gen(() -> 1) -> (1, 1, 1, ...)
static <T> ItrSeq<T> gen(Supplier<T> supplier) {...}
// gen(() -> 1 or null) -> (1, 1, 1)
static <T> ItrSeq<T> tillNull(Supplier<T> supplier) {...}
```

### 单种子递推
```java
// gen(0, i -> i + 2) -> (0, 2, 4, 6, ...)
static <T> Seq<T> gen(T seed, UnaryOperator<T> operator) {...}
```

### 双种子递推
```java
// 斐波那契数列：gen(1, 1, (i, j) -> i + j) -> (1, 1, 2, 3, 5, 8, ...)
static <T> Seq<T> gen(T seed1, T seed2, BinaryOperator<T> operator) {...}
```

### 三种子递推
由于使用场景稀少，本项目未实现三种子递推，然而，利用生成器特性，你可以很方便的自己实现一个

首先定义三元素的递推函数接口
```java
public interface TernaryOperator<T> {
    T apply(T t1, T t2, T t3);
}
```
而后利用生成器实现三种子递推函数`gen`
```java
// gen(1, 1, 1, (a, b, c) -> a + b + c) -> (1, 1, 1, 3, 5, 9, 17, ...)
static <T> Seq<T> gen(T seed1, T seed2, T seed3, TernaryOperator<T> operator) {
    return c -> {
        T t1 = seed1, t2 = seed2, t3 = seed3;
        c.accept(t1);
        c.accept(t2);
        c.accept(t3);
        while (true) {
            T next = operator.apply(t1, t2, t3);
            c.accept(next);
            t1 = t2;
            t2 = t3;
            t3 = next;
        }
    };
}
```

## 基于正则匹配
### 完全匹配
```java
// match("abc123foo456bar789", Pattern.compile("[0-9]+")) -> ("123", "456", "789")
// match("abc123foo456bar789", Pattern.compile("[a-z]+")) -> ("abc", "foo", "bar")
static ItrSeq<String> match(String s, Pattern pattern) {...}
```
### 匹配并指定group
```java
// match("abc123foo456bar789", Pattern.compile("([0-9]+)[0-9]"), 1) -> ("12", "45", "78")
static ItrSeq<String> match(String s, Pattern pattern, int group) {...}
```

## 基于树/深度优先搜索
### 深度优先遍历树
```java
static <N> Seq<N> ofTree(N node, Function<N, Seq<N>> sub) {...}
```

### 深度优先遍历树并限制深度
该方法通常用于树搜索，它也可以和束搜索(beam search)和特定的剪枝策略结合起来，构建出强大的启发式搜索算法
```java
static <N> Seq<N> ofTree(int maxDepth, N node, Function<N, Seq<N>> sub) {...}
```

### 遍历一个JsonObject
树的结构在编程的世界里非常常见，比如一个`JsonObject`其结构就是一颗树，因而也可以像遍历树那样直接遍历并形成一个流
```java
static Seq<Object> ofJson(Object object) {...}
```

## 基于有向图
todo