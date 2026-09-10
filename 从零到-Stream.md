# 从零到 Stream

这篇文章不讲怎么用 Stream，而是从最朴素的写法开始，一步一步被问题推着走，最后走到 Stream 的实现方式。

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

可复用了，但遍历了三次，产生了两个中间 List，嵌套调用也难看。

## 三、Stage 抽象

换个思路：把每个操作抽象成一个处理阶段，每个阶段只处理一个元素，外层用一个循环把元素依次推过所有阶段。这样只遍历一次，也没有中间集合。

先定义最简单的 Stage：

```java
interface Stage<T, R> {
    R process(T input);
}
```

三种实现：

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
        CollectStage<String> collect = new CollectStage<>();

        for (Integer num : data) {
            Integer filtered = filter.process(num);
            if (filtered == null) continue;

            String mapped = map.process(filtered);

            collect.process(mapped);
        }

        System.out.println("结果: " + collect.getResult());
    }
}
```

结果：

```
原始数据: [3, 1, 4, 0, 2]
结果: [3, 4]
```

单次遍历回来了，操作也独立了。用 `null` 表示"这个元素被过滤掉了"。

问题是需求里还有"取前两个"。这个 Stage 还没加。

## 四、加入 limit

`limit` 要做两件事：计数，满了之后不再往下传。最直接的写法：

```java
static class LimitStage<T> implements Stage<T, T> {
    private final long limit;
    private long count = 0;

    public LimitStage(long limit) { this.limit = limit; }

    @Override
    public T process(T input) {
        if (count < limit) {
            count++;
            return input;
        }
        return null;
    }
}
```

跑一下会发现不对：count 到了 2 之后，`process` 每次都返回 null，但**外层循环不知道"可以停了"**，还会继续遍历剩下的元素。数据源小看不出来，数据源大就白跑。

我们需要一个信号，让 Stage 能告诉外层"我不需要更多数据了"。给 Stage 加一个 `isFinished()`：

```java
interface Stage<T, R> {
    R process(T input);
    default boolean isFinished() { return false; }
}
```

`LimitStage` 实现它：

```java
@Override
public boolean isFinished() {
    return count >= limit;
}
```

外层循环检查：

```java
for (Integer num : data) {
    Integer filtered = filter.process(num);
    if (filtered == null) continue;

    String mapped = map.process(filtered);

    String limited = limit.process(mapped);
    if (limited == null) break;

    collect.process(limited);
    if (limit.isFinished()) break;
}
```

完整代码：

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

public class Step04_Limit {

    interface Stage<T, R> {
        R process(T input);
        default boolean isFinished() { return false; }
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
            if (count < limit) {
                count++;
                return input;
            }
            return null;
        }
        @Override
        public boolean isFinished() { return count >= limit; }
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
            if (limit.isFinished()) break;
        }

        System.out.println("结果: " + collect.getResult());
    }
}
```

结果：

```
原始数据: [3, 1, 4, 0, 2]
结果: [3, 4]
```

`isFinished` 是加了，但注意一个问题：`filter` 和 `limit` 都返回 null，外层循环怎么区分"这个元素被过滤了"和"该停了"？

现在的外层循环是用 `if (limited == null) break`，因为 limit 排在最后。如果 limit 排在 filter 前面，就没法这样区分了。这个问题先记着。

## 五、加入 sorted

需求再升级：filter → map → sorted → limit。

`sorted` 必须等所有元素到齐才能排序，`process` 一次只处理一个元素，根本没法表达"先攒着，等会儿再说"。

试着让 SortedStage 在 process 里暂存元素，在 end 里排序。但 Stage 接口里没有 end。加上：

```java
interface Stage<T, R> {
    default void begin() {}
    R process(T input);
    default void end() {}
    default boolean isFinished() { return false; }
}
```

SortedStage 实现：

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

主程序：

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

public class Step05_Sorted {

    interface Stage<T, R> {
        default void begin() {}
        R process(T input);
        default void end() {}
        default boolean isFinished() { return false; }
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
        @Override
        public boolean isFinished() { return count >= limit; }
    }

    static class SortedStage<T> implements Stage<T, T> {
        private final Comparator<T> comparator;
        private List<T> buf;
        public SortedStage(Comparator<T> comparator) { this.comparator = comparator; }
        @Override
        public void begin() { buf = new ArrayList<>(); }
        @Override
        public T process(T input) {
            buf.add(input);
            return null;
        }
        @Override
        public void end() { buf.sort(comparator); }
        public List<T> getSortedList() { return buf; }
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

            sorted.process(mapped);   // 暂存
        }

        // 触发 end（sorted 在这里排序）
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
}
```

结果：

```
原始数据: [3, 1, 4, 0, 2]
结果: [2, 3]
```

跑是能跑，但问题是**两轮遍历**硬编码在主程序里：第一轮跑到 sorted，第二轮处理 sorted 之后的。而且第二轮里的循环，跟第一轮里的循环几乎一样，只是起点换了。

如果再加一个 `sorted`，或者把 `sorted` 放在 `filter` 前面，这段代码就不成立了。

更要命的是：`limit` 的 `isFinished` 信号，只对"之后"的阶段有效。如果 `sorted` 排在 `limit` 后面，第一轮里 limit 触发 isFinished 后，sorted 就永远收不到数据了，但不该如此——正确的语义是 limit 应该只截断 sorted 之后的输出。

这些问题的根源是：**`process` 有返回值，导致数据流动必须经过外层循环中转。外层循环一旦要处理"两轮"，就必须知道哪一轮跑到哪里。**

## 六、去掉 process 的返回值

回头看前几节所有的挣扎，都围绕一个假设：每个 Stage 的 `process` 必须返回一个值，让外层循环拿到，再传给下一个 Stage。

这个假设来自线性执行——数据是被动的，操作是纯函数。

但无状态操作（filter/map）和有状态操作（sorted）根本不是一个模型。前者有输入就立刻有输出，后者要等所有输入到齐再统一输出。用一个 `process(T) -> R` 表达不了两者。

换一个抽象：每个阶段是一个**能接收数据、也能主动向外发送数据的节点**。它的接收方法没有返回值，它自己决定什么时候、把什么发给下游。

```java
interface Sink<T> {
    default void begin(long size) {}
    void accept(T t);
    default void end() {}
    default boolean cancellationRequested() { return false; }
}
```

`accept` 没有返回值。`filter` 在 accept 里判断，通过了就调 `downstream.accept(t)`；`sorted` 在 accept 里暂存，在 end 里排完序后调 `downstream.accept(sortedT)`。

数据从上游往下游推，不是由外层循环拉。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Comparator;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

public class Step06_ChainedSink {

    interface Sink<T> {
        default void begin(long size) {}
        void accept(T t);
        default void end() {}
        default boolean cancellationRequested() { return false; }
    }

    abstract static class ChainedSink<T, R> implements Sink<T> {
        protected final Sink<R> downstream;
        ChainedSink(Sink<R> downstream) { this.downstream = downstream; }

        @Override public void begin(long size) { downstream.begin(size); }
        @Override public void end() { downstream.end(); }
        @Override public boolean cancellationRequested() { return downstream.cancellationRequested(); }
    }

    static class FilterSink<T> extends ChainedSink<T, T> {
        private final Predicate<T> predicate;
        FilterSink(Predicate<T> predicate, Sink<T> downstream) {
            super(downstream);
            this.predicate = predicate;
        }
        @Override
        public void accept(T t) {
            if (predicate.test(t)) {
                downstream.accept(t);
            }
        }
    }

    static class MapSink<T, R> extends ChainedSink<T, R> {
        private final Function<T, R> mapper;
        MapSink(Function<T, R> mapper, Sink<R> downstream) {
            super(downstream);
            this.mapper = mapper;
        }
        @Override
        public void accept(T t) {
            downstream.accept(mapper.apply(t));
        }
    }

    static class LimitSink<T> extends ChainedSink<T, T> {
        private final long limit;
        private long count = 0;
        LimitSink(long limit, Sink<T> downstream) {
            super(downstream);
            this.limit = limit;
        }
        @Override public void begin(long size) { count = 0; downstream.begin(size); }
        @Override
        public void accept(T t) {
            if (count < limit) {
                downstream.accept(t);
                count++;
            }
        }
        @Override
        public boolean cancellationRequested() {
            return count >= limit;
        }
    }

    static class SortedSink<T> extends ChainedSink<T, T> {
        private final Comparator<T> comparator;
        private List<T> buf;

        SortedSink(Comparator<T> comparator, Sink<T> downstream) {
            super(downstream);
            this.comparator = comparator;
        }

        @Override
        public void begin(long size) {
            buf = new ArrayList<>((int) size);
            // 注意：不调用 downstream.begin()
            // 下游要到排序完成后才开始接收数据
        }

        @Override
        public void accept(T t) {
            buf.add(t);
        }

        @Override
        public void end() {
            buf.sort(comparator);
            downstream.begin(buf.size());
            for (T t : buf) {
                if (downstream.cancellationRequested()) break;
                downstream.accept(t);
            }
            downstream.end();
            buf = null;
        }
    }

    static class CollectSink<T> implements Sink<T> {
        private final List<T> result = new ArrayList<>();
        @Override public void accept(T t) { result.add(t); }
        public List<T> getResult() { return result; }
    }

    static class Stream<T> {
        private final Iterable<T> source;
        private final List<Object[]> ops = new ArrayList<>();

        Stream(Iterable<T> source) { this.source = source; }

        public Stream<T> filter(Predicate<T> predicate) {
            ops.add(new Object[]{"filter", predicate});
            return this;
        }
        public <R> Stream<T> map(Function<T, R> mapper) {
            ops.add(new Object[]{"map", mapper});
            return this;
        }
        public Stream<T> limit(long n) {
            ops.add(new Object[]{"limit", n});
            return this;
        }
        public Stream<T> sorted(Comparator<T> comparator) {
            ops.add(new Object[]{"sorted", comparator});
            return this;
        }

        @SuppressWarnings("unchecked")
        public <R> List<R> collect(CollectSink<R> collector) {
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

            Sink<T> headSink = (Sink<T>) sink;
            long size = source instanceof Collection ? ((Collection<?>) source).size() : -1;

            headSink.begin(size);
            for (T t : source) {
                headSink.accept(t);
                if (headSink.cancellationRequested()) break;
            }
            headSink.end();

            return collector.getResult();
        }
    }

    public static void main(String[] args) {
        List<Integer> data = Arrays.asList(3, 1, 4, 0, 2);
        System.out.println("原始数据: " + data);

        List<String> result = new Stream<>(data)
                .filter(i -> i > 1)
                .map(String::valueOf)
                .sorted(Comparator.naturalOrder())
                .limit(2)
                .collect(new CollectSink<>());

        System.out.println("结果: " + result);
    }
}
```

结果：

```
原始数据: [3, 1, 4, 0, 2]
结果: [2, 3]
```

对比一下：

- `process` 有返回值时，sorted 需要框架感知，需要两轮遍历，null 有歧义
- `accept` 没有返回值后，`SortedSink` 自己暂存、自己排序、自己往下推，框架完全不知道 sorted 存在
- `filter` 用"不调用 downstream.accept()"表示丢弃，不需要 null
- `limit` 的短路信号通过 `cancellationRequested()` 沿着链向上传播，不需要框架判断"哪一轮到哪里"

## 七、自动组装

上一步解决了执行，但组装还是手动的：操作存在 `List<Object[]>` 里，collect 时 switch 判断类型。每加一个新操作就要改 switch，违反开闭原则。

让每个操作成为一个独立的 Stage 对象，持有 `previousStage`，通过 `opWrapSink` 定义自己该创建什么 Sink。终止操作时从 tail 反向走到 head，层层包装出 Sink 链。

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Comparator;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;

public class Step07_AbstractPipeline {

    interface Sink<T> {
        default void begin(long size) {}
        void accept(T t);
        default void end() {}
        default boolean cancellationRequested() { return false; }
    }

    abstract static class ChainedSink<T, R> implements Sink<T> {
        protected final Sink<R> downstream;
        ChainedSink(Sink<R> downstream) { this.downstream = downstream; }
        @Override public void begin(long size) { downstream.begin(size); }
        @Override public void end() { downstream.end(); }
        @Override public boolean cancellationRequested() { return downstream.cancellationRequested(); }
    }

    static class FilterSink<T> extends ChainedSink<T, T> {
        private final Predicate<T> predicate;
        FilterSink(Predicate<T> predicate, Sink<T> downstream) {
            super(downstream);
            this.predicate = predicate;
        }
        @Override public void accept(T t) {
            if (predicate.test(t)) downstream.accept(t);
        }
    }

    static class MapSink<T, R> extends ChainedSink<T, R> {
        private final Function<T, R> mapper;
        MapSink(Function<T, R> mapper, Sink<R> downstream) {
            super(downstream);
            this.mapper = mapper;
        }
        @Override public void accept(T t) {
            downstream.accept(mapper.apply(t));
        }
    }

    static class LimitSink<T> extends ChainedSink<T, T> {
        private final long limit;
        private long count = 0;
        LimitSink(long limit, Sink<T> downstream) {
            super(downstream);
            this.limit = limit;
        }
        @Override public void begin(long size) { count = 0; downstream.begin(size); }
        @Override public void accept(T t) {
            if (count < limit) { downstream.accept(t); count++; }
        }
        @Override public boolean cancellationRequested() { return count >= limit; }
    }

    static class SortedSink<T> extends ChainedSink<T, T> {
        private final Comparator<T> comparator;
        private List<T> buf;
        SortedSink(Comparator<T> comparator, Sink<T> downstream) {
            super(downstream);
            this.comparator = comparator;
        }
        @Override public void begin(long size) { buf = new ArrayList<>((int) size); }
        @Override public void accept(T t) { buf.add(t); }
        @Override public void end() {
            buf.sort(comparator);
            downstream.begin(buf.size());
            for (T t : buf) {
                if (downstream.cancellationRequested()) break;
                downstream.accept(t);
            }
            downstream.end();
            buf = null;
        }
    }

    static class CollectSink<T> implements Sink<T> {
        private final List<T> result = new ArrayList<>();
        @Override public void accept(T t) { result.add(t); }
        public List<T> getResult() { return result; }
    }

    abstract static class AbstractPipeline {
        final AbstractPipeline previousStage;
        final int depth;

        AbstractPipeline(AbstractPipeline previousStage) {
            this.previousStage = previousStage;
            this.depth = (previousStage == null) ? 0 : previousStage.depth + 1;
        }

        abstract Sink opWrapSink(Sink downstream);

        @SuppressWarnings("unchecked")
        final Sink wrapSink(Sink terminalSink) {
            Sink sink = terminalSink;
            for (AbstractPipeline p = this; p.depth > 0; p = p.previousStage) {
                sink = p.opWrapSink(sink);
            }
            return sink;
        }
    }

    static class Head<E> extends AbstractPipeline {
        final Iterable<E> source;
        Head(Iterable<E> source) {
            super(null);
            this.source = source;
        }
        @Override Sink opWrapSink(Sink downstream) {
            throw new UnsupportedOperationException();
        }
    }

    static class FilterOp<T> extends AbstractPipeline {
        final Predicate<T> predicate;
        FilterOp(AbstractPipeline upstream, Predicate<T> predicate) {
            super(upstream);
            this.predicate = predicate;
        }
        @Override Sink opWrapSink(Sink downstream) {
            return new FilterSink<>(predicate, downstream);
        }
    }

    static class MapOp<T, R> extends AbstractPipeline {
        final Function<T, R> mapper;
        MapOp(AbstractPipeline upstream, Function<T, R> mapper) {
            super(upstream);
            this.mapper = mapper;
        }
        @Override Sink opWrapSink(Sink downstream) {
            return new MapSink<>(mapper, downstream);
        }
    }

    static class LimitOp<T> extends AbstractPipeline {
        final long limit;
        LimitOp(AbstractPipeline upstream, long limit) {
            super(upstream);
            this.limit = limit;
        }
        @Override Sink opWrapSink(Sink downstream) {
            return new LimitSink<>(limit, downstream);
        }
    }

    static class SortedOp<T> extends AbstractPipeline {
        final Comparator<T> comparator;
        SortedOp(AbstractPipeline upstream, Comparator<T> comparator) {
            super(upstream);
            this.comparator = comparator;
        }
        @Override Sink opWrapSink(Sink downstream) {
            return new SortedSink<>(comparator, downstream);
        }
    }

    static class Stream<T> {
        final Head<?> head;
        final AbstractPipeline tail;

        Stream(Head<?> head, AbstractPipeline tail) {
            this.head = head;
            this.tail = tail;
        }

        public Stream<T> filter(Predicate<T> p) {
            return new Stream<>(head, new FilterOp<>(tail, p));
        }
        public <R> Stream<R> map(Function<T, R> f) {
            return new Stream<>(head, new MapOp<>(tail, f));
        }
        public Stream<T> limit(long n) {
            return new Stream<>(head, new LimitOp<>(tail, n));
        }
        public Stream<T> sorted(Comparator<T> c) {
            return new Stream<>(head, new SortedOp<>(tail, c));
        }

        @SuppressWarnings("unchecked")
        public List<T> collect() {
            CollectSink<Object> terminalSink = new CollectSink<>();
            Sink<Object> wrappedSink = tail.wrapSink(terminalSink);

            Iterable<Object> src = (Iterable<Object>) head.source;
            long size = src instanceof Collection ? ((Collection<?>) src).size() : -1;

            wrappedSink.begin(size);
            for (Object t : src) {
                wrappedSink.accept(t);
                if (wrappedSink.cancellationRequested()) break;
            }
            wrappedSink.end();

            return (List<T>) (List<?>) terminalSink.getResult();
        }
    }

    public static <T> Stream<T> stream(Iterable<T> source) {
        Head<T> head = new Head<>(source);
        return new Stream<>(head, head);
    }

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

到这里基本就是 JDK Stream 的结构了。

## 八、回顾

整个演进被几个具体问题推着走：

**问题一：代码不可复用。** 抽工具方法解决，但代价是多次遍历。

**问题二：多次遍历。** Stage 抽象解决，把每个元素依次推过所有阶段。

**问题三：limit 需要知道什么时候停。** 加 `isFinished`。

**问题四：sorted 需要暂存。** 加 `begin/end`，但框架开始崩坏——两轮遍历硬编码，没法处理多个有状态操作。

**问题五：process 有返回值，导致数据流动必须经过外层循环中转。** 这个假设是所有麻烦的根源。去掉它，改成 `accept` + `downstream`，每个阶段自己决定何时、往谁、推什么。

**问题六：组装需要 switch 判断类型。** AbstractPipeline + opWrapSink 解决，加新操作只加一个子类。

回头看，最关键的一步是问题五。前面的所有方案都假设"操作是纯函数，有输入就有输出"，这在线性执行里成立，但在有状态操作面前不成立。一旦承认"操作可以主动向外推数据"，设计就顺了。

JDK 的 Stream 不是最优美的实现，但它在"链式 API""类型安全""可扩展""支持有状态""支持并行"这几个约束下找到了一个能工作的平衡点。如果 Java 有协程，可能就不是这个形态。但没有如果。