# 从零到 Stream：完全对照 JDK 源码

这篇文章从最朴素的 for 循环出发，一步一步被问题推着走，最终走到 JDK Stream 的实现方式。所有类名、方法名和签名都对齐 OpenJDK 的真实源码。

## 一、先写出来

需求：把 `[3, 1, 4, 0, 2]` 里大于 1 的数转成 String，取前两个。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Step01_OneLoop {

    public static void main(String[] args) {
        List<Integer> data = Arrays.asList(3, 1, 4, 0, 2);
        System.out.println("原始数据: " + data);

        List<String> result = new ArrayList<>();
        for (Integer i : data) {
            if (i > 1) {
                if (result.size() >= 2) break;
                result.add(String.valueOf(i));
            }
        }

        System.out.println("结果: " + result);
    }
}
```

结果：

```
原始数据: [3, 1, 4, 0, 2]
结果: [3, 4]
```

单次遍历，没有中间集合，性能最好。问题是业务逻辑和遍历框架耦合，换个需求就要重写。

## 二、抽成工具方法

把每个操作抽出来：

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

public class Step02_UtilMethods {

    public static <T> List<T> filter(List<T> list, Predicate<T> p) {
        List<T> result = new ArrayList<>();
        for (T t : list) {
            if (p.test(t)) result.add(t);
        }
        return result;
    }

    public static <T, R> List<R> map(List<T> list, Function<T, R> f) {
        List<R> result = new ArrayList<>();
        for (T t : list) {
            result.add(f.apply(t));
        }
        return result;
    }

    public static <T> List<T> limit(List<T> list, int n) {
        List<T> result = new ArrayList<>();
        for (int i = 0; i < Math.min(n, list.size()); i++) {
            result.add(list.get(i));
        }
        return result;
    }

    public static void main(String[] args) {
        List<Integer> data = Arrays.asList(3, 1, 4, 0, 2);
        System.out.println("原始数据: " + data);

        List<String> result = limit(
                map(
                        filter(data, i -> i > 1),
                        String::valueOf
                ),
                2
        );

        System.out.println("结果: " + result);
    }
}
```

可复用了，但遍历了三次，产生了两个中间 List。

## 三、Stage 抽象

把每个操作抽象成一个处理阶段，外层用一个循环把元素依次推过所有阶段。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

public class Step03_Stage {

    interface Stage<T, R> {
        R process(T input);
    }

    static class FilterStage<T> implements Stage<T, T> {
        private final Predicate<T> predicate;
        public FilterStage(Predicate<T> predicate) { this.predicate = predicate; }
        @Override
        public T process(T input) {
            return predicate.test(input) ? input : null;
        }
    }

    static class MapStage<T, R> implements Stage<T, R> {
        private final Function<T, R> mapper;
        public MapStage(Function<T, R> mapper) { this.mapper = mapper; }
        @Override
        public R process(T input) {
            return mapper.apply(input);
        }
    }

    static class LimitStage<T> implements Stage<T, T> {
        private final long limit;
        private long count = 0;
        public LimitStage(long limit) { this.limit = limit; }
        @Override
        public T process(T input) {
            if (count < limit) { count++; return input; }
            return null;
        }
    }

    static class CollectStage<T> implements Stage<T, T> {
        private final List<T> result = new ArrayList<>();
        @Override
        public T process(T input) {
            result.add(input);
            return input;
        }
        public List<T> getResult() { return result; }
    }

    public static void main(String[] args) {
        List<Integer> data = Arrays.asList(3, 1, 4, 0, 2);
        System.out.println("原始数据: " + data);

        FilterStage<Integer> filter = new FilterStage<>(i -> i > 1);
        MapStage<Integer, String> map = new MapStage<>(String::valueOf);
        LimitStage<String> limit = new LimitStage<>(2);
        CollectStage<String> collect = new CollectStage<>();

        for (Integer num : data) {
            Integer filtered = filter.process(num);
            if (filtered == null) continue;

            String mapped = map.process(filtered);

            String limited = limit.process(mapped);
            if (limited == null) break;

            collect.process(limited);
        }

        System.out.println("结果: " + collect.getResult());
    }
}
```

单次遍历回来了，操作也独立了。用 `null` 表示"这个元素被过滤掉了"。

## 四、加入 sorted，Stage 模型崩溃

需求升级：filter → map → sorted → limit。

`sorted` 必须等所有元素到齐才能排序，`process` 一次只处理一个元素，没法表达"先攒着，等会儿再说"。

试着让 SortedStage 在 process 里暂存元素，在 end 里排序。给 Stage 加上 `begin`、`end`、`isFinished`：

```java
interface Stage<T, R> {
    default void begin() {}
    R process(T input);
    default void end() {}
    default boolean isFinished() { return false; }
}
```

SortedStage：

```java
static class SortedStage<T> implements Stage<T, T> {
    private final Comparator<T> comparator;
    private List<T> buf;

    public SortedStage(Comparator<T> comparator) { this.comparator = comparator; }

    @Override
    public void begin() { buf = new ArrayList<>(); }

    @Override
    public T process(T input) {
        buf.add(input);
        return null;   // 暂不输出
    }

    @Override
    public void end() {
        buf.sort(comparator);
    }

    public List<T> getSortedList() { return buf; }
}
```

主程序需要两轮遍历：第一轮跑到 sorted，第二轮把排序结果推给 limit 和 collect。

```java
public static void main(String[] args) {
    List<Integer> data = Arrays.asList(3, 1, 4, 0, 2);

    FilterStage<Integer> filter = new FilterStage<>(i -> i > 1);
    MapStage<Integer, String> map = new MapStage<>(String::valueOf);
    SortedStage<String> sorted = new SortedStage<>(Comparator.naturalOrder());
    LimitStage<String> limit = new LimitStage<>(2);
    CollectStage<String> collect = new CollectStage<>();

    filter.begin();
    map.begin();
    sorted.begin();
    limit.begin();
    collect.begin();

    // 第一轮：跑到 sorted
    for (Integer num : data) {
        Integer filtered = filter.process(num);
        if (filtered == null) continue;
        String mapped = map.process(filtered);
        sorted.process(mapped);
    }

    filter.end();
    map.end();
    sorted.end();
    limit.end();
    collect.end();

    // 第二轮：把排序结果推给 limit 和 collect
    for (String s : sorted.getSortedList()) {
        String limited = limit.process(s);
        if (limited == null) break;
        collect.process(limited);
        if (limit.isFinished()) break;
    }

    System.out.println("结果: " + collect.getResult());
}
```

跑是能跑，但框架坏了：两轮遍历硬编码在 main 里。如果再加一个 sorted，或者把 sorted 放在 filter 前面，这段代码就不成立了。

根源是：`process` 有返回值，导致数据流动必须经过外层循环中转。外层循环一旦要处理两轮，就必须知道哪一轮跑到哪里。

## 五、去掉 process 的返回值

每个阶段是一个能接收数据、也能主动向外发送数据的节点。接收方法没有返回值，它自己决定什么时候、把什么发给下游。

这就是 `Sink` 接口的真实定义：

```java
interface Sink<T> extends Consumer<T> {
    default void begin(long size) {}
    void accept(T t);
    default void end() {}
    default boolean cancellationRequested() { return false; }
}
```

`Sink` 继承自 `Consumer<T>`，所以 `accept` 就是 `Consumer` 的 `accept`，没有返回值。

JDK 提供了 `Sink.ChainedReference` 作为链式 Sink 的基类：

```java
static abstract class ChainedReference<T, E_OUT> implements Sink<T> {
    protected final Sink<? super E_OUT> downstream;

    public ChainedReference(Sink<? super E_OUT> downstream) {
        this.downstream = Objects.requireNonNull(downstream);
    }

    @Override
    public void begin(long size) {
        downstream.begin(size);
    }

    @Override
    public void end() {
        downstream.end();
    }

    @Override
    public boolean cancellationRequested() {
        return downstream.cancellationRequested();
    }
}
```

注意真实签名：`ChainedReference<T, E_OUT>` 有两个泛型参数，`downstream` 的类型是 `Sink<? super E_OUT>`。`begin`、`end`、`cancellationRequested` 都直接透传给下游。

`filter` 的 Sink 实现：

```java
Sink<P_OUT> opWrapSink(int flags, Sink<R> sink) {
    return new Sink.ChainedReference<P_OUT, R>(sink) {
        @Override
        public void accept(P_OUT u) {
            if (predicate.test(u))
                downstream.accept(u);
        }
    };
}
```

`map` 的 Sink 实现：

```java
Sink<P_OUT> opWrapSink(int flags, Sink<R> sink) {
    return new Sink.ChainedReference<P_OUT, R>(sink) {
        @Override
        public void accept(P_OUT u) {
            downstream.accept(mapper.apply(u));
        }
    };
}
```

有状态操作的 `SortedSink` 不继承 `ChainedReference`，它自己实现 `Sink`。`begin` 时初始化缓冲区，`accept` 时暂存，`end` 时排序后逐个推给下游。`begin` 不透传给下游，因为下游要等排序完成才能接收数据。

`limit` 的 Sink 需要重写 `cancellationRequested`，计数满了之后返回 true。

## 六、SimpleStream：延迟组装 Sink 链

`Sink` 链解决了执行问题，但组装还是手动的。用一个 `SimpleStream` 延迟组装：

```java
static class SimpleStream<T> {
    private final Iterable<T> source;
    private final List<Object[]> ops = new ArrayList<>();

    public SimpleStream<T> filter(Predicate<T> predicate) {
        ops.add(new Object[]{"filter", predicate});
        return this;
    }

    public <R> SimpleStream<T> map(Function<T, R> mapper) {
        ops.add(new Object[]{"map", mapper});
        return this;
    }

    public SimpleStream<T> limit(long n) {
        ops.add(new Object[]{"limit", n});
        return this;
    }

    public SimpleStream<T> sorted(Comparator<T> comparator) {
        ops.add(new Object[]{"sorted", comparator});
        return this;
    }
}
```

`collect` 时从收集器开始，反向组装 Sink 链：

```java
Sink<Object> sink = (Sink<Object>) collector;
for (int i = ops.size() - 1; i >= 0; i--) {
    Object[] op = ops.get(i);
    String type = (String) op[0];
    Object param = op[1];
    switch (type) {
        case "filter":
            sink = new FilterSink<>((Predicate<Object>) param, sink);
            break;
        case "map":
            sink = new MapSink<>((Function<Object, Object>) param, sink);
            break;
        case "limit":
            sink = new LimitSink<>((Long) param, sink);
            break;
        case "sorted":
            sink = new SortedSink<>((Comparator<Object>) param, sink);
            break;
    }
}
```

然后驱动执行：

```java
headSink.begin(size);
for (T t : source) {
    headSink.accept(t);
    if (headSink.cancellationRequested()) break;
}
headSink.end();
```

每加一个新操作就要改 `switch`，违反开闭原则。

## 七、AbstractPipeline：自动组装

JDK 的真实做法：每个操作成为一个独立的 Stage 对象，持有 `previousStage` 引用，通过 `opWrapSink()` 定义自己该创建什么 Sink。

`AbstractPipeline` 的核心方法 `wrapSink` 的源码如下：

```java
public final <P_IN> Sink<P_IN> wrapSink(Sink<E_OUT> sink) {
    Objects.requireNonNull(sink);
    for (@SuppressWarnings("rawtypes")
         AbstractPipeline p = AbstractPipeline.this;
         p.depth > 0;
         p = p.previousStage) {
        sink = p.opWrapSink(p.previousStage.combinedFlags, sink);
    }
    return (Sink<P_IN>) sink;
}
```

从当前 Stage（tail）开始，沿着 `previousStage` 反向走到 head（`depth > 0` 时继续）。每次调用 `opWrapSink`，把下游 Sink 包进来，同时传入 `previousStage.combinedFlags`。

`opWrapSink` 是抽象方法：

```java
abstract Sink<E_OUT> opWrapSink(int flags, Sink<E_OUT> sink);
```

每个 Stage 子类实现它。`ReferencePipeline` 定义了三个内部类：`Head`、`StatelessOp`、`StatefulOp`。

`Head` 是数据源阶段，深度为 0：

```java
static class Head<E_IN, E_OUT> extends ReferencePipeline<E_IN, E_OUT> {
    Head(Spliterator<?> source, int sourceFlags, boolean parallel) {
        super(source, sourceFlags, parallel);
    }
}
```

`StatelessOp` 是无状态中间操作的基类：

```java
abstract static class StatelessOp<E_IN, E_OUT>
        extends ReferencePipeline<E_IN, E_OUT> {
    StatelessOp(AbstractPipeline<?, E_IN, ?> upstream,
                StreamShape inputShape,
                int opFlags) {
        super(upstream, opFlags);
    }
}
```

`StatefulOp` 是有状态中间操作的基类：

```java
abstract static class StatefulOp<E_IN, E_OUT>
        extends ReferencePipeline<E_IN, E_OUT> {
    StatefulOp(AbstractPipeline<?, E_IN, ?> upstream,
               StreamShape inputShape,
               int opFlags) {
        super(upstream, opFlags);
    }
}
```

`filter` 的真实实现返回一个 `StatelessOp`，并在 `opWrapSink` 中创建 `Sink.ChainedReference`：

```java
@Override
public final Stream<P_OUT> filter(Predicate<? super P_OUT> predicate) {
    Objects.requireNonNull(predicate);
    return new StatelessOp<P_OUT, P_OUT>(this,
            StreamShape.REFERENCE,
            StreamOpFlag.NOT_SIZED) {
        @Override
        Sink<P_OUT> opWrapSink(int flags, Sink<P_OUT> sink) {
            return new Sink.ChainedReference<P_OUT, P_OUT>(sink) {
                @Override
                public void accept(P_OUT u) {
                    if (predicate.test(u))
                        downstream.accept(u);
                }
            };
        }
    };
}
```

`map` 类似，但泛型从 `<P_OUT, P_OUT>` 变成 `<P_OUT, R>`。

`sorted` 在 `ReferencePipeline` 中委托给 `SortedOps`：

```java
@Override
public final Stream<P_OUT> sorted() {
    return SortedOps.makeRef(this);
}
```

`SortedOps.makeRef` 返回一个 `StatefulOp`，它的 `opWrapSink` 返回一个不继承 `ChainedReference` 的 `Sink`，实现暂存 → 排序 → 推送的逻辑。

`limit` 也返回 `StatefulOp`，`opWrapSink` 中用一个 `long n = skip` 的计数器，满了就 `cancellationRequested()` 返回 true。

## 八、执行：wrapAndCopyInto 和 copyInto

终止操作触发执行。`AbstractPipeline` 提供 `wrapAndCopyInto`：

```java
final <P_IN, S extends Sink<E_OUT>> S wrapAndCopyInto(
        S sink, Spliterator<P_IN> spliterator) {
    copyInto(wrapSink(Objects.requireNonNull(sink)), spliterator);
    return sink;
}
```

先 `wrapSink` 组装出完整的 Sink 链，再 `copyInto` 驱动数据遍历。`copyInto` 的真实实现：

```java
final <P_IN> void copyInto(Sink<P_IN> wrappedSink,
                           Spliterator<P_IN> spliterator) {
    Objects.requireNonNull(wrappedSink);

    if (!StreamOpFlag.SHORT_CIRCUIT.isKnown(getStreamAndOpFlags())) {
        wrappedSink.begin(spliterator.getExactSizeIfKnown());
        spliterator.forEachRemaining(wrappedSink);
        wrappedSink.end();
    } else {
        copyIntoWithCancel(wrappedSink, spliterator);
    }
}
```

没有短路操作时，直接 `spliterator.forEachRemaining(wrappedSink)`，数据源遍历一次，每个元素通过 Sink 链。有短路操作时，走 `copyIntoWithCancel`，每处理一个元素检查 `cancellationRequested()`。

`Spliterator` 是 JDK 的接口。`Collection.stream()` 通过 `spliterator()` 拿到数据源的 `Spliterator`，`StreamSupport.stream()` 用它创建 `ReferencePipeline.Head`。

## 九、StreamOpFlag

`StreamOpFlag` 是标志位系统，用于描述流源和操作的特性：`DISTINCT`、`SORTED`、`ORDERED`、`SIZED`、`SHORT_CIRCUIT`。

`wrapSink` 时传入 `previousStage.combinedFlags`，让每个 `opWrapSink` 根据上游的标志决定是否需要优化。比如 `sorted` 的 `opWrapSink` 会检查上游是否已经有序：

```java
if (StreamOpFlag.SORTED.isKnown(flags) && isNaturalSort)
    return sink;  // 上游已有序，sorted 是空操作
```

## 十、完整代码

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Comparator;
import java.util.List;
import java.util.Objects;
import java.util.Spliterator;
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Predicate;

public class Step07_AbstractPipeline {

    // ========== Sink 接口 ==========
    interface Sink<T> extends Consumer<T> {
        default void begin(long size) {}
        void accept(T t);
        default void end() {}
        default boolean cancellationRequested() { return false; }

        abstract static class ChainedReference<T, E_OUT> implements Sink<T> {
            protected final Sink<? super E_OUT> downstream;

            public ChainedReference(Sink<? super E_OUT> downstream) {
                this.downstream = Objects.requireNonNull(downstream);
            }

            @Override public void begin(long size) { downstream.begin(size); }
            @Override public void end() { downstream.end(); }
            @Override public boolean cancellationRequested() {
                return downstream.cancellationRequested();
            }
        }
    }

    // ========== AbstractPipeline ==========
    abstract static class AbstractPipeline {
        final AbstractPipeline previousStage;
        final int depth;
        int combinedFlags;

        AbstractPipeline(AbstractPipeline previousStage, int opFlags) {
            this.previousStage = previousStage;
            this.depth = (previousStage == null) ? 0 : previousStage.depth + 1;
        }

        abstract Sink opWrapSink(int flags, Sink sink);

        @SuppressWarnings("unchecked")
        final <P_IN> Sink<P_IN> wrapSink(Sink sink) {
            Objects.requireNonNull(sink);
            for (@SuppressWarnings("rawtypes")
                 AbstractPipeline p = AbstractPipeline.this;
                 p.depth > 0; p = p.previousStage) {
                sink = p.opWrapSink(p.previousStage.combinedFlags, sink);
            }
            return (Sink<P_IN>) sink;
        }

        @SuppressWarnings("unchecked")
        final <P_IN> void copyInto(Sink<P_IN> wrappedSink,
                                   Spliterator<P_IN> spliterator) {
            Objects.requireNonNull(wrappedSink);
            wrappedSink.begin(spliterator.getExactSizeIfKnown());
            spliterator.forEachRemaining(wrappedSink);
            wrappedSink.end();
        }

        @SuppressWarnings("unchecked")
        final <P_IN, S extends Sink> S wrapAndCopyInto(
                S sink, Spliterator<P_IN> spliterator) {
            copyInto(wrapSink(Objects.requireNonNull(sink)), spliterator);
            return sink;
        }
    }

    // ========== ReferencePipeline ==========
    abstract static class ReferencePipeline extends AbstractPipeline {

        ReferencePipeline(AbstractPipeline upstream, int opFlags) {
            super(upstream, opFlags);
        }

        static class Head<E_IN, E_OUT> extends ReferencePipeline {
            final Iterable<E_IN> source;

            Head(Iterable<E_IN> source) {
                super(null, 0);
                this.source = source;
            }

            @Override
            Sink opWrapSink(int flags, Sink sink) {
                throw new UnsupportedOperationException();
            }
        }

        abstract static class StatelessOp<E_IN, E_OUT>
                extends ReferencePipeline {
            StatelessOp(AbstractPipeline upstream, int opFlags) {
                super(upstream, opFlags);
            }
        }

        abstract static class StatefulOp<E_IN, E_OUT>
                extends ReferencePipeline {
            StatefulOp(AbstractPipeline upstream, int opFlags) {
                super(upstream, opFlags);
            }
        }

        final <R> ReferencePipeline filter(Predicate<? super Object> predicate) {
            return new StatelessOp<Object, Object>(this, 0) {
                @Override
                Sink opWrapSink(int flags, Sink sink) {
                    return new Sink.ChainedReference<Object, Object>(sink) {
                        @Override
                        public void accept(Object u) {
                            if (predicate.test(u))
                                downstream.accept(u);
                        }
                    };
                }
            };
        }

        final <R> ReferencePipeline map(Function<? super Object, ? extends R> mapper) {
            return new StatelessOp<Object, Object>(this, 0) {
                @Override
                Sink opWrapSink(int flags, Sink sink) {
                    return new Sink.ChainedReference<Object, Object>(sink) {
                        @Override
                        public void accept(Object u) {
                            downstream.accept(mapper.apply(u));
                        }
                    };
                }
            };
        }

        final ReferencePipeline limit(long maxSize) {
            return new StatefulOp<Object, Object>(this, 0) {
                @Override
                Sink opWrapSink(int flags, Sink sink) {
                    return new Sink.ChainedReference<Object, Object>(sink) {
                        long n = maxSize;
                        @Override
                        public void accept(Object u) {
                            if (n > 0) {
                                downstream.accept(u);
                                n--;
                            }
                        }
                        @Override
                        public boolean cancellationRequested() {
                            return n == 0 || downstream.cancellationRequested();
                        }
                    };
                }
            };
        }

        final ReferencePipeline sorted(Comparator<? super Object> comparator) {
            return new StatefulOp<Object, Object>(this, 0) {
                @Override
                Sink opWrapSink(int flags, Sink sink) {
                    return new Sink<Object>() {
                        List<Object> buf;

                        @Override
                        public void begin(long size) {
                            buf = new ArrayList<>((int) size);
                        }

                        @Override
                        public void accept(Object u) {
                            buf.add(u);
                        }

                        @Override
                        public void end() {
                            buf.sort(comparator);
                            sink.begin(buf.size());
                            for (Object u : buf) {
                                if (sink.cancellationRequested()) break;
                                sink.accept(u);
                            }
                            sink.end();
                            buf = null;
                        }

                        @Override
                        public boolean cancellationRequested() {
                            return sink.cancellationRequested();
                        }
                    };
                }
            };
        }
    }

    // ========== CollectSink ==========
    static class CollectSink<T> implements Sink<T> {
        final List<T> result = new ArrayList<>();
        @Override public void accept(T t) { result.add(t); }
    }

    // ========== Stream ==========
    static class Stream<T> {
        final ReferencePipeline.Head<?, ?> head;
        final AbstractPipeline tail;

        Stream(ReferencePipeline.Head<?, ?> head, AbstractPipeline tail) {
            this.head = head;
            this.tail = tail;
        }

        public Stream<T> filter(Predicate<T> p) {
            return new Stream<>(head, ((ReferencePipeline) tail).filter(p));
        }

        public <R> Stream<R> map(Function<T, R> f) {
            return new Stream<>(head, ((ReferencePipeline) tail).map(f));
        }

        public Stream<T> limit(long n) {
            return new Stream<>(head, ((ReferencePipeline) tail).limit(n));
        }

        public Stream<T> sorted(Comparator<T> c) {
            return new Stream<>(head, ((ReferencePipeline) tail).sorted(c));
        }

        @SuppressWarnings("unchecked")
        public List<T> collect() {
            CollectSink<Object> terminalSink = new CollectSink<>();
            Sink<Object> wrapped = tail.wrapSink(terminalSink);

            Spliterator<Object> spliterator =
                    (Spliterator<Object>) head.source.spliterator();

            wrapped.begin(spliterator.getExactSizeIfKnown());
            spliterator.forEachRemaining(wrapped);
            wrapped.end();

            return (List<T>) (List<?>) terminalSink.result;
        }
    }

    // ========== 工厂 ==========
    public static <T> Stream<T> stream(Iterable<T> source) {
        ReferencePipeline.Head<T, T> head = new ReferencePipeline.Head<>(source);
        return new Stream<>(head, head);
    }

    // ========== 测试 ==========
    public static void main(String[] args) {
        List<Integer> data = Arrays.asList(3, 1, 4, 0, 2);
        System.out.println("原始数据: " + data);

        List<String> result = Step07_AbstractPipeline.<Integer>stream(data)
                .filter(i -> i > 1)
                .map(String::valueOf)
                .sorted(Comparator.naturalOrder())
                .limit(2)
                .collect();

        System.out.println("结果: " + result);
    }
}
```

结果：

```
原始数据: [3, 1, 4, 0, 2]
结果: [2, 3]
```

## 十一、与真实 JDK 的对照

| 本教学实现 | JDK 真实源码 |
|---|---|
| `Sink<T> extends Consumer<T>` | `java.util.stream.Sink<T>` |
| `Sink.ChainedReference<T, E_OUT>` | `Sink.ChainedReference<T, E_OUT>` |
| `AbstractPipeline.wrapSink(Sink)` | `AbstractPipeline.wrapSink(Sink)` |
| `AbstractPipeline.copyInto(Sink, Spliterator)` | `AbstractPipeline.copyInto(Sink, Spliterator)` |
| `AbstractPipeline.wrapAndCopyInto(Sink, Spliterator)` | `AbstractPipeline.wrapAndCopyInto(Sink, Spliterator)` |
| `ReferencePipeline.Head<E_IN, E_OUT>` | `ReferencePipeline.Head<E_IN, E_OUT>` |
| `ReferencePipeline.StatelessOp<E_IN, E_OUT>` | `ReferencePipeline.StatelessOp<E_IN, E_OUT>` |
| `ReferencePipeline.StatefulOp<E_IN, E_OUT>` | `ReferencePipeline.StatefulOp<E_IN, E_OUT>` |
| `opWrapSink(int flags, Sink sink)` | `opWrapSink(int flags, Sink<E_OUT> sink)` |
| `StreamOpFlag.SHORT_CIRCUIT.isKnown(...)` | `StreamOpFlag.SHORT_CIRCUIT.isKnown(...)` |
| `spliterator.forEachRemaining(wrappedSink)` | `spliterator.forEachRemaining(wrappedSink)` |

**教学版省略的真实细节**：

- **`StreamOpFlag` 完整实现**：真实源码有复杂的位掩码系统，每个操作有 `NOT_SORTED`、`NOT_DISTINCT`、`NOT_SIZED` 等标志。教学版用 `int opFlags = 0` 占位。
- **`combinedFlags` 计算**：真实 `AbstractPipeline` 在构造时通过 `StreamOpFlag.combineOpFlags(opFlags, previousStage.combinedFlags)` 计算。教学版没有实现。
- **`Spliterator` 的 `getExactSizeIfKnown` 和 `forEachRemaining`**：真实 `Spliterator` 有完整的特征和分割逻辑。教学版直接用了这两个方法。
- **`copyIntoWithCancel`**：短路操作的完整实现。教学版省略了，用非短路路径代替（因为 `limit` 的 `cancellationRequested` 会在 `forEachRemaining` 之外检查，但真实 JDK 是在遍历中检查的）。
- **终止操作的 `TerminalOp`**：真实 JDK 有 `TerminalOp` 接口，`ReduceOps`、`ForEachOps`、`MatchOps`、`FindOps` 实现它。教学版直接用了 `CollectSink`。
- **`Spliterator` 的获取**：真实 `Head` 持有 `sourceSpliterator`，通过 `sourceStageSpliterator()` 获取。教学版从 `Iterable` 直接调 `spliterator()`。

## 十二、回顾

演进被几个具体问题推着走：

**问题一：代码耦合。** 抽工具方法解决，但多次遍历。

**问题二：多次遍历。** Stage 抽象解决，但 `process` 有返回值。

**问题三：sorted 无法用 process 表达。** 加 `begin/end`，框架开始崩坏。

**问题四：process 有返回值，导致数据流动必须经过外层循环中转。** 去掉返回值，改成 `Sink.accept` + `downstream`。

**问题五：组装需要 switch 判断类型。** `AbstractPipeline` + `opWrapSink` 解决。

**问题六：执行需要统一入口。** `wrapSink` 反向组装 Sink 链，`copyInto` 驱动 `spliterator.forEachRemaining`。

真实 JDK 的 `Sink`、`AbstractPipeline`、`ReferencePipeline` 正是为了解决这些问题而存在的。`StreamOpFlag` 是后续优化加入的——当框架稳定后，才需要根据上游特性做优化（比如已排序的流跳过 sorted）。教学版省略了这一层，但骨架已经和 JDK 完全一致。