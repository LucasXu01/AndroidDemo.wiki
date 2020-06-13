# rxjava2

## Rx介绍

### ReactiveX的历史

ReactiveX是Reactive Extensions的缩写，一般简写为Rx，最初是LINQ的一个扩展，由微软的架构师Erik Meijer领导的团队开发，在2012年11月开源，Rx是一个编程模型，目标是提供一致的编程接口，帮助开发者更方便的处理异步数据流，Rx库支持.NET、JavaScript和C++，Rx近几年越来越流行了，现在已经支持几乎全部的流行编程语言了，Rx的大部分语言库由ReactiveX这个组织负责维护，比较流行的有RxJava/RxJS/Rx.NET，社区网站是 [reactivex.io](http://reactivex.io/)。

### 什么是ReactiveX

微软给的定义是，Rx是一个函数库，让开发者可以利用可观察序列和LINQ风格查询操作符来编写异步和基于事件的程序，使用Rx，开发者可以用Observables表示异步数据流，用LINQ操作符查询异步数据流， 用Schedulers参数化异步数据流的并发处理，Rx可以这样定义：Rx = Observables + LINQ + Schedulers。

ReactiveX.io给的定义是，Rx是一个使用可观察数据流进行异步编程的编程接口，ReactiveX结合了观察者模式、迭代器模式和函数式编程的精华。

### ReactiveX的应用

很多公司都在使用ReactiveX，例如Microsoft、Netflix、Github、Trello、SoundCloud。

### ReactiveX宣言

ReactiveX不仅仅是一个编程接口，它是一种编程思想的突破，它影响了许多其它的程序库和框架以及编程语言。

## Rx模式

### 使用观察者模式

- 创建：Rx可以方便的创建事件流和数据流
- 组合：Rx使用查询式的操作符组合和变换数据流
- 监听：Rx可以订阅任何可观察的数据流并执行操作

### 简化代码

- 函数式风格：对可观察数据流使用无副作用的输入输出函数，避免了程序里错综复杂的状态
- 简化代码：Rx的操作符通通常可以将复杂的难题简化为很少的几行代码
- 异步错误处理：传统的try/catch没办法处理异步计算，Rx提供了合适的错误处理机制
- 轻松使用并发：Rx的Observables和Schedulers让开发者可以摆脱底层的线程同步和各种并发问题

### 使用Observable的优势

Rx扩展了观察者模式用于支持数据和事件序列，添加了一些操作符，它让你可以声明式的组合这些序列，而无需关注底层的实现：如线程、同步、线程安全、并发数据结构和非阻塞IO。

Observable通过使用最佳的方式访问异步数据序列填补了这个间隙

|      | **单个数据**          | **多个数据**              |
| ---- | --------------------- | ------------------------- |
| 同步 | `T getData()`         | `Iterable<T> getData()`   |
| 异步 | `Future<T> getData()` | `Observable<T> getData()` |

Rx的Observable模型让你可以像使用集合数据一样操作异步事件流，对异步事件流使用各种简单、可组合的操作。

#### Observable可组合

对于单层的异步操作来说，Java中Future对象的处理方式是非常简单有效的，但是一旦涉及到嵌套，它们就开始变得异常繁琐和复杂。使用Future很难很好的组合带条件的异步执行流程（考虑到运行时各种潜在的问题，甚至可以说是不可能的），当然，要想实现还是可以做到的，但是非常困难，或许你可以用`Future.get()`，但这样做，异步执行的优势就完全没有了。从另一方面说，Rx的Observable一开始就是为组合异步数据流准备的。

#### Observable更灵活

Rx的Observable不仅支持处理单独的标量值（就像Future可以做的），也支持数据序列，甚至是无穷的数据流。`Observable`是一个抽象概念，适用于任何场景。Observable拥有它的近亲Iterable的全部优雅与灵活。

Observable是异步的双向push，Iterable是同步的单向pull，对比：

| 事件     | Iterable(pull)     | Observable(push)     |
| -------- | ------------------ | -------------------- |
| 获取数据 | `T next()`         | `onNext(T)`          |
| 异常处理 | throws `Exception` | `onError(Exception)` |
| 任务完成 | `!hasNext()`       | `onCompleted()`      |

#### Observable无偏见

Rx对于对于并发性或异步性没有任何特殊的偏好，Observable可以用任何方式实现，线程池、事件循环、非阻塞IO、Actor模式，任何满足你的需求的，你擅长或偏好的方式都可以。无论你选择怎样实现它，无论底层实现是阻塞的还是非阻塞的，客户端代码将所有与Observable的交互都当做是异步的。

**Observable是如何实现的？**

```java
public Observable<data> getData();
```

- 它能与调用者在同一线程同步执行吗？
- 它能异步地在单独的线程执行吗？
- 它会将工作分发到多个线程，返回数据的顺序是任意的吗？
- 它使用Actor模式而不是线程池吗？
- 它使用NIO和事件循环执行异步网络访问吗？
- 它使用事件循环将工作线程从回调线程分离出来吗？

从Observer的视角看，这些都无所谓，重要的是：使用Rx，你可以改变你的观念，你可以在完全不影响Observable程序库使用者的情况下，彻底的改变Observable的底层实现。

#### 使用回调存在很多问题

回调在不阻塞任何事情的情况下，解决了`Future.get()`过早阻塞的问题。由于响应结果一旦就绪Callback就会被调用，它们天生就是高效率的。不过，就像使用Future一样，对于单层的异步执行来说，回调很容易使用，对于嵌套的异步组合，它们显得非常笨拙。

#### Rx是一个多语言的实现

Rx在大量的编程语言中都有实现，并尊重实现语言的风格，而且更多的实现正在飞速增加。

#### 响应式编程

Rx提供了一系列的操作符，你可以使用它们来过滤(filter)、选择(select)、变换(transform)、结合(combine)和组合(compose)多个Observable，这些操作符让执行和复合变得非常高效。

你可以把Observable当做Iterable的推送方式的等价物，使用Iterable，消费者从生产者那拉取数据，线程阻塞直至数据准备好。使用Observable，在数据准备好时，生产者将数据推送给消费者。数据可以同步或异步的到达，这种方式更灵活。

下面的例子展示了相似的高阶函数在Iterable和Observable上的应用

```java
// Iterable
getDataFromLocalMemory()
  .skip(10)
  .take(5)
  .map({ s -> return s + " transformed" })
  .forEach({ println "next => " + it })

// Observable
getDataFromNetwork()
  .skip(10)
  .take(5)
  .map({ s -> return s + " transformed" })
  .subscribe({ println "onNext => " + it })
```

Observable类型给GOF的观察者模式添加了两种缺少的语义，这样就和Iterable类型中可用的操作一致了：

1. 生产者可以发信号给消费者，通知它没有更多数据可用了（对于Iterable，一个for循环正常完成表示没有数据了；对于Observable，就是调用观察者的`onCompleted`方法）
2. 生产者可以发信号给消费者，通知它遇到了一个错误（对于Iterable，迭代过程中发生错误会抛出异常；对于Observable，就是调用观察者(Observer)的`onError`方法）

有了这两种功能，Rx就能使Observable与Iterable保持一致了，唯一的不同是数据流的方向。任何对Iterable的操作，你都可以对Observable使用。

## 名词定义

这里给出一些名词的翻译

- Reactive 直译为反应性的，有活性的，根据上下文一般翻译为反应式、响应式
- Iterable 可迭代对象，支持以迭代器的形式遍历，许多语言中都存在这个概念
- Observable 可观察对象，在Rx中定义为更强大的Iterable，在观察者模式中是被观察的对象，一旦数据产生或发生变化，会通过某种方式通知观察者或订阅者
- Observer 观察者对象，监听Observable发射的数据并做出响应，Subscriber是它的一个特殊实现
- emit 直译为发射，发布，发出，含义是Observable在数据产生或变化时发送通知给Observer，调用Observer对应的方法，文章里一律译为发射
- items 直译为项目，条目，在Rx里是指Observable发射的数据项，文章里一律译为数据，数据项

# Observable

## 概述

在ReactiveX中，一个观察者(Observer)订阅一个可观察对象(Observable)。观察者对Observable发射的数据或数据序列作出响应。这种模式可以极大地简化并发操作，因为它创建了一个处于待命状态的观察者哨兵，在未来某个时刻响应Observable的通知，不需要阻塞等待Observable发射数据。

这篇文章会解释什么是响应式编程模式(reactive pattern)，以及什么是可观察对象(Observables)和观察者(observers)，其它几篇文章会展示如何用操作符组合和改变Observable的行为。

![Observable](https://mcxiaoke.gitbooks.io/rxdocs/content/images/legend.png)

#### 相关参考：

- [Single](https://mcxiaoke.gitbooks.io/rxdocs/content/Single.html) - 一个特殊的Observable，只发射单个数据。

## 背景知识

在很多软件编程任务中，或多或少你都会期望你写的代码能按照编写的顺序，一次一个的顺序执行和完成。但是在ReactiveX中，很多指令可能是并行执行的，之后他们的执行结果才会被观察者捕获，顺序是不确定的。为达到这个目的，你定义一种获取和变换数据的机制，而不是调用一个方法。在这种机制下，存在一个可观察对象(Observable)，观察者(Observer)订阅(Subscribe)它，当数据就绪时，之前定义的机制就会分发数据给一直处于等待状态的观察者哨兵。

这种方法的优点是，如果你有大量的任务要处理，它们互相之间没有依赖关系。你可以同时开始执行它们，不用等待一个完成再开始下一个（用这种方式，你的整个任务队列能耗费的最长时间，不会超过任务里最耗时的那个）。

有很多术语可用于描述这种异步编程和设计模式，在在本文里我们使用这些术语：**一个观察者订阅一个可观察对象** (*An observer subscribes to an Observable*)。通过调用观察者的方法，Observable发射数据或通知给它的观察者。

在其它的文档和场景里，有时我们也将**Observer**叫做*Subscriber*、*Watcher*、*Reactor*。这个模型通常被称作*Reactor模式*。

## 创建观察者

本文使用类似于Groovy的伪代码举例，但是ReactiveX有多种语言的实现。

普通的方法调用（不是某种异步方法，也不是Rx中的并行调用），流程通常是这样的：

1. 调用某一个方法
2. 用一个变量保存方法返回的结果
3. 使用这个变量和它的新值做些有用的事

用代码描述就是：

```groovy
// make the call, assign its return value to `returnVal`
returnVal = someMethod(itsParameters);
// do something useful with returnVal
```

在异步模型中流程更像这样的：

1. 定义一个方法，这个方法拿着某个异步调用的返回值做一些有用的事情。这个方法是观察者的一部分。
2. 将这个异步调用本身定义为一个Observable
3. 观察者通过订阅(Subscribe)操作关联到那个Observable
4. 继续你的业务逻辑，等方法返回时，Observable会发射结果，观察者的方法会开始处理结果或结果集

用代码描述就是：

```groovy
// defines, but does not invoke, the Subscriber's onNext handler
// (in this example, the observer is very simple and has only an onNext handler)
def myOnNext = { it -> do something useful with it };
// defines, but does not invoke, the Observable
def myObservable = someObservable(itsParameters);
// subscribes the Subscriber to the Observable, and invokes the Observable
myObservable.subscribe(myOnNext);
// go on about my business
```

### 回调方法 (onNext, onCompleted, onError)

Subscribe方法用于将观察者连接到Observable，你的观察者需要实现以下方法的一个子集：

- **onNext(T item)**

  Observable调用这个方法发射数据，方法的参数就是Observable发射的数据，这个方法可能会被调用多次，取决于你的实现。

- **onError(Exception ex)**

  当Observable遇到错误或者无法返回期望的数据时会调用这个方法，这个调用会终止Observable，后续不会再调用onNext和onCompleted，onError方法的参数是抛出的异常。

- **onComplete**

  正常终止，如果没有遇到错误，Observable在最后一次调用onNext之后调用此方法。

根据Observable协议的定义，onNext可能会被调用零次或者很多次，最后会有一次onCompleted或onError调用（不会同时），传递数据给onNext通常被称作发射，onCompleted和onError被称作通知。

下面是一个更完整的例子：

```groovy
def myOnNext     = { item -> /* do something useful with item */ };
def myError      = { throwable -> /* react sensibly to a failed call */ };
def myComplete   = { /* clean up after the final response */ };
def myObservable = someMethod(itsParameters);
myObservable.subscribe(myOnNext, myError, myComplete);
// go on about my business
```

### 取消订阅 (Unsubscribing)

在一些ReactiveX实现中，有一个特殊的观察者接口*Subscriber*，它有一个*unsubscribe*方法。调用这个方法表示你不关心当前订阅的Observable了，因此Observable可以选择停止发射新的数据项（如果没有其它观察者订阅）。

取消订阅的结果会传递给这个Observable的操作符链，而且会导致这个链条上的每个环节都停止发射数据项。这些并不保证会立即发生，然而，对一个Observable来说，即使没有观察者了，它也可以在一个while循环中继续生成并尝试发射数据项。

### 关于命名约定

ReactiveX的每种特定语言的实现都有自己的命名偏好，虽然不同的实现之间有很多共同点，但并不存在一个统一的命名标准。

而且，在某些场景中，一些名字有不同的隐含意义，或者在某些语言看来比较怪异。

例如，有一个*onEvent*命名模式(onNext, onCompleted, onError)，在一些场景中，这些名字可能意味着事件处理器已经注册。然而在ReactiveX里，他们是事件处理器的名字。

## Observables的"热"和"冷"

Observable什么时候开始发射数据序列？这取决于Observable的实现，一个"热"的Observable可能一创建完就开始发射数据，因此所有后续订阅它的观察者可能从序列中间的某个位置开始接受数据（有一些数据错过了）。一个"冷"的Observable会一直等待，直到有观察者订阅它才开始发射数据，因此这个观察者可以确保会收到整个数据序列。

在一些ReactiveX实现里，还存在一种被称作*Connectable*的Observable，不管有没有观察者订阅它，这种Observable都不会开始发射数据，除非Connect方法被调用。

## 用操作符组合Observable

对于ReactiveX来说，Observable和Observer仅仅是个开始，它们本身不过是标准观察者模式的一些轻量级扩展，目的是为了更好的处理事件序列。

ReactiveX真正强大的地方在于它的操作符，操作符让你可以变换、组合、操纵和处理Observable发射的数据。

Rx的操作符让你可以用声明式的风格组合异步操作序列，它拥有回调的所有效率优势，同时又避免了典型的异步系统中嵌套回调的缺点。

下面是常用的操作符列表：

1. [创建操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Creating-Observables.html) Create, Defer, Empty/Never/Throw, From, Interval, Just, Range, Repeat, Start, Timer
2. [变换操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Transforming-Observables.html) Buffer, FlatMap, GroupBy, Map, Scan和Window
3. [过滤操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Filtering-Observables.html) Debounce, Distinct, ElementAt, Filter, First, IgnoreElements, Last, Sample, Skip, SkipLast, Take, TakeLast
4. [组合操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Combining-Observables.html) And/Then/When, CombineLatest, Join, Merge, StartWith, Switch, Zip
5. [错误处理](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Error-Handling-Operators.html) Catch和Retry
6. [辅助操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Observable-Utility-Operators.html) Delay, Do, Materialize/Dematerialize, ObserveOn, Serialize, Subscribe, SubscribeOn, TimeInterval, Timeout, Timestamp, Using
7. [条件和布尔操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional-and-Boolean-Operators.html) All, Amb, Contains, DefaultIfEmpty, SequenceEqual, SkipUntil, SkipWhile, TakeUntil, TakeWhile
8. [算术和集合操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Mathematical-and-Aggregate-Operators.html) Average, Concat, Count, Max, Min, Reduce, Sum
9. [转换操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/To.html) To
10. [连接操作](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Connectable-Observable-Operators.html) Connect, Publish, RefCount, Replay
11. [反压操作](https://mcxiaoke.gitbooks.io/rxdocs/content/topics/Backpressure.html)，用于增加特殊的流程控制策略的操作符

这些操作符并不全都是ReactiveX的核心组成部分，有一些是语言特定的实现或可选的模块。

## RxJava

在RxJava中，一个实现了*Observer*接口的对象可以订阅(*subscribe*)一个*Observable* 类的实例。订阅者(subscriber)对Observable发射(*emit*)的任何数据或数据序列作出响应。这种模式简化了并发操作，因为它不需要阻塞等待Observable发射数据，而是创建了一个处于待命状态的观察者哨兵，哨兵在未来某个时刻响应Observable的通知。

# Single

### 介绍

RxJava（以及它派生出来的RxGroovy和RxScala）中有一个名为**Single**的Observable变种。

Single类似于Observable，不同的是，它总是只发射一个值，或者一个错误通知，而不是发射一系列的值。

因此，不同于Observable需要三个方法onNext, onError, onCompleted，订阅Single只需要两个方法：

- onSuccess - Single发射单个的值到这个方法
- onError - 如果无法发射需要的值，Single发射一个Throwable对象到这个方法

Single只会调用这两个方法中的一个，而且只会调用一次，调用了任何一个方法之后，订阅关系终止。

### Single的操作符

Single也可以组合使用多种操作，一些操作符让你可以混合使用Observable和Single：

| 操作符                | 返回值     | 说明                                                         |
| --------------------- | ---------- | ------------------------------------------------------------ |
| compose               | Single     | 创建一个自定义的操作符                                       |
| concat and concatWith | Observable | 连接多个Single和Observable发射的数据                         |
| create                | Single     | 调用观察者的create方法创建一个Single                         |
| error                 | Single     | 返回一个立即给订阅者发射错误通知的Single                     |
| flatMap               | Single     | 返回一个Single，它发射对原Single的数据执行flatMap操作后的结果 |
| flatMapObservable     | Observable | 返回一个Observable，它发射对原Single的数据执行flatMap操作后的结果 |
| from                  | Single     | 将Future转换成Single                                         |
| just                  | Single     | 返回一个发射一个指定值的Single                               |
| map                   | Single     | 返回一个Single，它发射对原Single的数据执行map操作后的结果    |
| merge                 | Single     | 将一个Single(它发射的数据是另一个Single，假设为B)转换成另一个Single(它发射来自另一个Single(B)的数据) |
| merge and mergeWith   | Observable | 合并发射来自多个Single的数据                                 |
| observeOn             | Single     | 指示Single在指定的调度程序上调用订阅者的方法                 |
| onErrorReturn         | Single     | 将一个发射错误通知的Single转换成一个发射指定数据项的Single   |
| subscribeOn           | Single     | 指示Single在指定的调度程序上执行操作                         |
| timeout               | Single     | 它给原有的Single添加超时控制，如果超时了就发射一个错误通知   |
| toSingle              | Single     | 将一个发射单个值的Observable转换为一个Single                 |
| zip and zipWith       | Single     | 将多个Single转换为一个，后者发射的数据是对前者应用一个函数后的结果 |

### 操作符图示

详细的图解可以参考英文文档：[Single](http://reactivex.io/documentation/single.html)

# Subject

Subject可以看成是一个桥梁或者代理，在某些ReactiveX实现中（如RxJava），它同时充当了Observer和Observable的角色。因为它是一个Observer，它可以订阅一个或多个Observable；又因为它是一个Observable，它可以转发它收到(Observe)的数据，也可以发射新的数据。

由于一个Subject订阅一个Observable，它可以触发这个Observable开始发射数据（如果那个Observable是"冷"的--就是说，它等待有订阅才开始发射数据）。因此有这样的效果，Subject可以把原来那个"冷"的Observable变成"热"的。

## Subject的种类

针对不同的场景一共有四种类型的Subject。他们并不是在所有的实现中全部都存在，而且一些实现使用其它的命名约定（例如，在RxScala中Subject被称作PublishSubject）。

### AsyncSubject

一个AsyncSubject只在原始Observable完成后，发射来自原始Observable的最后一个值。（如果原始Observable没有发射任何值，AsyncObject也不发射任何值）它会把这最后一个值发射给任何后续的观察者。 ![img](https://mcxiaoke.gitbooks.io/rxdocs/content/images/S.AsyncSubject.png)

然而，如果原始的Observable因为发生了错误而终止，AsyncSubject将不会发射任何数据，只是简单的向前传递这个错误通知。 ![img](https://mcxiaoke.gitbooks.io/rxdocs/content/images/S.AsyncSubject.e.png)

### BehaviorSubject

当观察者订阅BehaviorSubject时，它开始发射原始Observable最近发射的数据（如果此时还没有收到任何数据，它会发射一个默认值），然后继续发射其它任何来自原始Observable的数据。 ![img](https://mcxiaoke.gitbooks.io/rxdocs/content/images/S.BehaviorSubject.png)

然而，如果原始的Observable因为发生了一个错误而终止，BehaviorSubject将不会发射任何数据，只是简单的向前传递这个错误通知。 ![img](https://mcxiaoke.gitbooks.io/rxdocs/content/images/S.BehaviorSubject.e.png)

### PublishSubject

PublishSubject只会把在订阅发生的时间点之后来自原始Observable的数据发射给观察者。需要注意的是，PublishSubject可能会一创建完成就立刻开始发射数据（除非你可以阻止它发生），因此这里有一个风险：在Subject被创建后到有观察者订阅它之前这个时间段内，一个或多个数据可能会丢失。如果要确保来自原始Observable的所有数据都被分发，你需要这样做：或者使用Create创建那个Observable以便手动给它引入"冷"Observable的行为（当所有观察者都已经订阅时才开始发射数据），或者改用ReplaySubject。 ![img](https://mcxiaoke.gitbooks.io/rxdocs/content/images/S.PublishSubject.png)

如果原始的Observable因为发生了一个错误而终止，PublishSubject将不会发射任何数据，只是简单的向前传递这个错误通知。 ![img](https://mcxiaoke.gitbooks.io/rxdocs/content/images/S.PublishSubject.e.png)

### ReplaySubject

ReplaySubject会发射所有来自原始Observable的数据给观察者，无论它们是何时订阅的。也有其它版本的ReplaySubject，在重放缓存增长到一定大小的时候或过了一段时间后会丢弃旧的数据（原始Observable发射的）。

如果你把ReplaySubject当作一个观察者使用，注意不要从多个线程中调用它的onNext方法（包括其它的on系列方法），这可能导致同时（非顺序）调用，这会违反Observable协议，给Subject的结果增加了不确定性。

![img](https://mcxiaoke.gitbooks.io/rxdocs/content/images/S.ReplaySubject.png)

### RxJava的对应类

假设你有一个Subject，你想把它传递给其它的代理或者暴露它的Subscriber接口，你可以调用它的asObservable方法，这个方法返回一个Observable。具体使用方法可以参考Javadoc文档。

### 串行化

如果你把 `Subject` 当作一个 `Subscriber` 使用，注意不要从多个线程中调用它的onNext方法（包括其它的on系列方法），这可能导致同时（非顺序）调用，这会违反Observable协议，给Subject的结果增加了不确定性。

要避免此类问题，你可以将 `Subject` 转换为一个 [`SerializedSubject`](http://reactivex.io/RxJava/javadoc/rx/subjects/SerializedSubject.html) ，类似于这样：

```java
mySafeSubject = new SerializedSubject( myUnsafeSubject );
```

# 调度器 Scheduler

如果你想给Observable操作符链添加多线程功能，你可以指定操作符（或者特定的Observable）在特定的调度器(Scheduler)上执行。

某些ReactiveX的Observable操作符有一些变体，它们可以接受一个Scheduler参数。这个参数指定操作符将它们的部分或全部任务放在一个特定的调度器上执行。

使用ObserveOn和SubscribeOn操作符，你可以让Observable在一个特定的调度器上执行，ObserveOn指示一个Observable在一个特定的调度器上调用观察者的onNext, onError和onCompleted方法，SubscribeOn更进一步，它指示Observable将全部的处理过程（包括发射数据和通知）放在特定的调度器上执行。

## RxJava示例

### 调度器的种类

下表展示了RxJava中可用的调度器种类：

| 调度器类型                | 效果                                                         |
| ------------------------- | ------------------------------------------------------------ |
| Schedulers.computation( ) | 用于计算任务，如事件循环或和回调处理，不要用于IO操作(IO操作请使用Schedulers.io())；默认线程数等于处理器的数量 |
| Schedulers.from(executor) | 使用指定的Executor作为调度器                                 |
| Schedulers.immediate( )   | 在当前线程立即开始执行任务                                   |
| Schedulers.io( )          | 用于IO密集型任务，如异步阻塞IO操作，这个调度器的线程池会根据需要增长；对于普通的计算任务，请使用Schedulers.computation()；Schedulers.io( )默认是一个CachedThreadScheduler，很像一个有线程缓存的新线程调度器 |
| Schedulers.newThread( )   | 为每个任务创建一个新线程                                     |
| Schedulers.trampoline( )  | 当其它排队的任务完成后，在当前线程排队开始执行               |

### 默认调度器

在RxJava中，某些Observable操作符的变体允许你设置用于操作执行的调度器，其它的则不在任何特定的调度器上执行，或者在一个指定的默认调度器上执行。下面的表格个列出了一些操作符的默认调度器：

| 操作符                                                | 调度器      |
| ----------------------------------------------------- | ----------- |
| buffer(timespan)                                      | computation |
| buffer(timespan, count)                               | computation |
| buffer(timespan, timeshift)                           | computation |
| debounce(timeout, unit)                               | computation |
| delay(delay, unit)                                    | computation |
| delaySubscription(delay, unit)                        | computation |
| interval                                              | computation |
| repeat                                                | trampoline  |
| replay(time, unit)                                    | computation |
| replay(buffersize, time, unit)                        | computation |
| replay(selector, time, unit)                          | computation |
| replay(selector, buffersize, time, unit)              | computation |
| retry                                                 | trampoline  |
| sample(period, unit)                                  | computation |
| skip(time, unit)                                      | computation |
| skipLast(time, unit)                                  | computation |
| take(time, unit)                                      | computation |
| takeLast(time, unit)                                  | computation |
| takeLast(count, time, unit)                           | computation |
| takeLastBuffer(time, unit)                            | computation |
| takeLastBuffer(count, time, unit)                     | computation |
| throttleFirst                                         | computation |
| throttleLast                                          | computation |
| throttleWithTimeout                                   | computation |
| timeInterval                                          | immediate   |
| timeout(timeoutSelector)                              | immediate   |
| timeout(firstTimeoutSelector, timeoutSelector)        | immediate   |
| timeout(timeoutSelector, other)                       | immediate   |
| timeout(timeout, timeUnit)                            | computation |
| timeout(firstTimeoutSelector, timeoutSelector, other) | immediate   |
| timeout(timeout, timeUnit, other)                     | computation |
| timer                                                 | computation |
| timestamp                                             | immediate   |
| window(timespan)                                      | computation |
| window(timespan, count)                               | computation |
| window(timespan, timeshift)                           | computation |

### 使用调度器

除了将这些调度器传递给RxJava的Observable操作符，你也可以用它们调度你自己的任务。下面的示例展示了Scheduler.Worker的用法：

```java
worker = Schedulers.newThread().createWorker();
worker.schedule(new Action0() {

    @Override
    public void call() {
        yourWork();
    }

});
// some time later...
worker.unsubscribe();
```

#### 递归调度器

要调度递归的方法调用，你可以使用schedule，然后再用schedule(this)，示例：

```java
worker = Schedulers.newThread().createWorker();
worker.schedule(new Action0() {

    @Override
    public void call() {
        yourWork();
        // recurse until unsubscribed (schedule will do nothing if unsubscribed)
        worker.schedule(this);
    }

});
// some time later...
worker.unsubscribe();
```

#### 检查或设置取消订阅状态

Worker类的对象实现了Subscription接口，使用它的isUnsubscribed和unsubscribe方法，所以你可以在订阅取消时停止任务，或者从正在调度的任务内部取消订阅，示例：

```java
Worker worker = Schedulers.newThread().createWorker();
Subscription mySubscription = worker.schedule(new Action0() {

    @Override
    public void call() {
        while(!worker.isUnsubscribed()) {
            status = yourWork();
            if(QUIT == status) { worker.unsubscribe(); }
        }
    }

});
```

Worker同时是Subscription，因此你可以（通常也应该）调用它的unsubscribe方法通知可以挂起任务和释放资源了。

#### 延时和周期调度器

你可以使用schedule(action,delayTime,timeUnit)在指定的调度器上延时执行你的任务，下面例子中的任务将在500毫秒之后开始执行：

```java
someScheduler.schedule(someAction, 500, TimeUnit.MILLISECONDS);
```

使用另一个版本的schedule，schedulePeriodically(action,initialDelay,period,timeUnit)方法让你可以安排一个定期执行的任务，下面例子的任务将在500毫秒之后执行，然后每250毫秒执行一次：

```java
someScheduler.schedulePeriodically(someAction, 500, 250, TimeUnit.MILLISECONDS);
```

### 测试调度器

TestScheduler让你可以对调度器的时钟表现进行手动微调。这对依赖精确时间安排的任务的测试很有用处。这个调度器有三个额外的方法：

- advanceTimeTo(time,unit) 向前波动调度器的时钟到一个指定的时间点
- advanceTimeBy(time,unit) 将调度器的时钟向前拨动一个指定的时间段
- triggerActions( ) 开始执行任何计划中的但是未启动的任务，如果它们的计划时间等于或者早于调度器时钟的当前时间

# 操作符分类

ReactiveX的每种编程语言的实现都实现了一组操作符的集合。不同的实现之间有很多重叠的部分，也有一些操作符只存在特定的实现中。每种实现都倾向于用那种编程语言中他们熟悉的上下文中相似的方法给这些操作符命名。

本文首先会给出ReactiveX的核心操作符列表和对应的文档链接，后面还有一个决策树用于帮助你根据具体的场景选择合适的操作符。最后有一个语言特定实现的按字母排序的操作符列表。

如果你想实现你自己的操作符，可以参考这里：[`实现自定义操作符`](https://mcxiaoke.gitbooks.io/rxdocs/content/topics/Implementing-Your-Own-Operators.html)

## 创建操作

用于创建Observable的操作符

- [`Create`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Create.html) — 通过调用观察者的方法从头创建一个Observable
- [`Defer`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Defer.html) — 在观察者订阅之前不创建这个Observable，为每一个观察者创建一个新的Observable
- [`Empty/Never/Throw`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Empty.html) — 创建行为受限的特殊Observable
- [`From`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/From.html) — 将其它的对象或数据结构转换为Observable
- [`Interval`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Interval.html) — 创建一个定时发射整数序列的Observable
- [`Just`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Just.html) — 将对象或者对象集合转换为一个会发射这些对象的Observable
- [`Range`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Range.html) — 创建发射指定范围的整数序列的Observable
- [`Repeat`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Repeat.html) — 创建重复发射特定的数据或数据序列的Observable
- [`Start`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Start.html) — 创建发射一个函数的返回值的Observable
- [`Timer`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Timer.html) — 创建在一个指定的延迟之后发射单个数据的Observable

## 变换操作

这些操作符可用于对Observable发射的数据进行变换，详细解释可以看每个操作符的文档

- [`Buffer`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Buffer.html) — 缓存，可以简单的理解为缓存，它定期从Observable收集数据到一个集合，然后把这些数据集合打包发射，而不是一次发射一个
- [`FlatMap`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/FlatMap.html) — 扁平映射，将Observable发射的数据变换为Observables集合，然后将这些Observable发射的数据平坦化的放进一个单独的Observable，可以认为是一个将嵌套的数据结构展开的过程。
- [`GroupBy`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/GroupBy.html) — 分组，将原来的Observable分拆为Observable集合，将原始Observable发射的数据按Key分组，每一个Observable发射一组不同的数据
- [`Map`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Map.html) — 映射，通过对序列的每一项都应用一个函数变换Observable发射的数据，实质是对序列中的每一项执行一个函数，函数的参数就是这个数据项
- [`Scan`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Scan.html) — 扫描，对Observable发射的每一项数据应用一个函数，然后按顺序依次发射这些值
- [`Window`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Window.html) — 窗口，定期将来自Observable的数据分拆成一些Observable窗口，然后发射这些窗口，而不是每次发射一项。类似于Buffer，但Buffer发射的是数据，Window发射的是Observable，每一个Observable发射原始Observable的数据的一个子集

## 过滤操作

这些操作符用于从Observable发射的数据中进行选择

- [`Debounce`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Debounce.html) — 只有在空闲了一段时间后才发射数据，通俗的说，就是如果一段时间没有操作，就执行一次操作
- [`Distinct`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Distinct.html) — 去重，过滤掉重复数据项
- [`ElementAt`](https://mcxiaoke.gitbooks.io/rxdocs/content/ElementAt.md) — 取值，取特定位置的数据项
- [`Filter`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Filter.html) — 过滤，过滤掉没有通过谓词测试的数据项，只发射通过测试的
- [`First`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/First.html) — 首项，只发射满足条件的第一条数据
- [`IgnoreElements`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/IgnoreElements.html) — 忽略所有的数据，只保留终止通知(onError或onCompleted)
- [`Last`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Last.html) — 末项，只发射最后一条数据
- [`Sample`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Sample.html) — 取样，定期发射最新的数据，等于是数据抽样，有的实现里叫ThrottleFirst
- [`Skip`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Skip.html) — 跳过前面的若干项数据
- [`SkipLast`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/SkipLast.html) — 跳过后面的若干项数据
- [`Take`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Take.html) — 只保留前面的若干项数据
- [`TakeLast`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/TakeLast.html) — 只保留后面的若干项数据

## 组合操作

组合操作符用于将多个Observable组合成一个单一的Observable

- [`And/Then/When`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/And.html) — 通过模式(And条件)和计划(Then次序)组合两个或多个Observable发射的数据集
- [`CombineLatest`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/CombineLatest.html) — 当两个Observables中的任何一个发射了一个数据时，通过一个指定的函数组合每个Observable发射的最新数据（一共两个数据），然后发射这个函数的结果
- [`Join`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Join.html) — 无论何时，如果一个Observable发射了一个数据项，只要在另一个Observable发射的数据项定义的时间窗口内，就将两个Observable发射的数据合并发射
- [`Merge`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Merge.html) — 将两个Observable发射的数据组合并成一个
- [`StartWith`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/StartWith.html) — 在发射原来的Observable的数据序列之前，先发射一个指定的数据序列或数据项
- [`Switch`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Switch.html) — 将一个发射Observable序列的Observable转换为这样一个Observable：它逐个发射那些Observable最近发射的数据
- [`Zip`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Zip.html) — 打包，使用一个指定的函数将多个Observable发射的数据组合在一起，然后将这个函数的结果作为单项数据发射

## 错误处理

这些操作符用于从错误通知中恢复

- [`Catch`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Catch.html) — 捕获，继续序列操作，将错误替换为正常的数据，从onError通知中恢复
- [`Retry`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Retry.html) — 重试，如果Observable发射了一个错误通知，重新订阅它，期待它正常终止

## 辅助操作

一组用于处理Observable的操作符

- [`Delay`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Delay.html) — 延迟一段时间发射结果数据
- [`Do`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Do.html) — 注册一个动作占用一些Observable的生命周期事件，相当于Mock某个操作
- [`Materialize/Dematerialize`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Materialize.html) — 将发射的数据和通知都当做数据发射，或者反过来
- [`ObserveOn`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/ObserveOn.html) — 指定观察者观察Observable的调度程序（工作线程）
- [`Serialize`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Serialize.html) — 强制Observable按次序发射数据并且功能是有效的
- [`Subscribe`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Subscribe.html) — 收到Observable发射的数据和通知后执行的操作
- [`SubscribeOn`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/SubscribeOn.html) — 指定Observable应该在哪个调度程序上执行
- [`TimeInterval`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/TimeInterval.html) — 将一个Observable转换为发射两个数据之间所耗费时间的Observable
- [`Timeout`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Timeout.html) — 添加超时机制，如果过了指定的一段时间没有发射数据，就发射一个错误通知
- [`Timestamp`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Timestamp.html) — 给Observable发射的每个数据项添加一个时间戳
- [`Using`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Using.html) — 创建一个只在Observable的生命周期内存在的一次性资源

## 条件和布尔操作

这些操作符可用于单个或多个数据项，也可用于Observable

- [`All`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#All) — 判断Observable发射的所有的数据项是否都满足某个条件
- [`Amb`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#Amb) — 给定多个Observable，只让第一个发射数据的Observable发射全部数据
- [`Contains`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#Contains) — 判断Observable是否会发射一个指定的数据项
- [`DefaultIfEmpty`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#DefaultIfEmpty) — 发射来自原始Observable的数据，如果原始Observable没有发射数据，就发射一个默认数据
- [`SequenceEqual`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#SequenceEqual) — 判断两个Observable是否按相同的数据序列
- [`SkipUntil`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#SkipUntil) — 丢弃原始Observable发射的数据，直到第二个Observable发射了一个数据，然后发射原始Observable的剩余数据
- [`SkipWhile`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#SkipWhile) — 丢弃原始Observable发射的数据，直到一个特定的条件为假，然后发射原始Observable剩余的数据
- [`TakeUntil`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#TakeUntil) — 发射来自原始Observable的数据，直到第二个Observable发射了一个数据或一个通知
- [`TakeWhile`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Conditional.html#TakeWhile) — 发射原始Observable的数据，直到一个特定的条件为真，然后跳过剩余的数据

## 算术和聚合操作

这些操作符可用于整个数据序列

- [`Average`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Mathematical.html#Average) — 计算Observable发射的数据序列的平均值，然后发射这个结果
- [`Concat`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Mathematical.html#Concat) — 不交错的连接多个Observable的数据
- [`Count`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Mathematical.html#Count) — 计算Observable发射的数据个数，然后发射这个结果
- [`Max`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Mathematical.html#Max) — 计算并发射数据序列的最大值
- [`Min`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Mathematical.html#Min) — 计算并发射数据序列的最小值
- [`Reduce`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Mathematical.html#Reduce) — 按顺序对数据序列的每一个应用某个函数，然后返回这个值
- [`Sum`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Mathematical.html#Sum) — 计算并发射数据序列的和

## 连接操作

一些有精确可控的订阅行为的特殊Observable

- [`Connect`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Connect.html) — 指示一个可连接的Observable开始发射数据给订阅者
- [`Publish`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Publish.html) — 将一个普通的Observable转换为可连接的
- [`RefCount`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/RefCount.html) — 使一个可连接的Observable表现得像一个普通的Observable
- [`Replay`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Replay.html) — 确保所有的观察者收到同样的数据序列，即使他们在Observable开始发射数据之后才订阅

## 转换操作

- [`To`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/To.html) — 将Observable转换为其它的对象或数据结构
- [`Blocking`](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Blocking-Observable-Operators.html) 阻塞Observable的操作符

## 操作符决策树

几种主要的需求

- 直接创建一个Observable（创建操作）
- 组合多个Observable（组合操作）
- 对Observable发射的数据执行变换操作（变换操作）
- 从Observable发射的数据中取特定的值（过滤操作）
- 转发Observable的部分值（条件/布尔/过滤操作）
- 对Observable发射的数据序列求值（算术/聚合操作）

这个页面展示了创建Observable的各种方法。

- [**just( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Just.html) — 将一个或多个对象转换成发射这个或这些对象的一个Observable
- [**from( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/From.html) — 将一个Iterable, 一个Future, 或者一个数组转换成一个Observable
- [**repeat( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Repeat.html) — 创建一个重复发射指定数据或数据序列的Observable
- [**repeatWhen( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Repeat.html) — 创建一个重复发射指定数据或数据序列的Observable，它依赖于另一个Observable发射的数据
- [**create( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Create.html) — 使用一个函数从头创建一个Observable
- [**defer( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Defer.html) — 只有当订阅者订阅才创建Observable；为每个订阅创建一个新的Observable
- [**range( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Range.html) — 创建一个发射指定范围的整数序列的Observable
- [**interval( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Interval.html) — 创建一个按照给定的时间间隔发射整数序列的Observable
- [**timer( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Timer.html) — 创建一个在给定的延时之后发射单个数据的Observable
- [**empty( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Empty.html) — 创建一个什么都不做直接通知完成的Observable
- [**error( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Empty.html) — 创建一个什么都不做直接通知错误的Observable
- [**never( )**](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Empty.html) — 创建一个不发射任何数据的Observable

# 创建操作

## Create

使用一个函数从头开始创建一个Observable

![create](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/create.c.png)

你可以使用`Create`操作符从头开始创建一个Observable，给这个操作符传递一个接受观察者作为参数的函数，编写这个函数让它的行为表现为一个Observable--恰当的调用观察者的onNext，onError和onCompleted方法。

一个形式正确的有限Observable必须尝试调用观察者的onCompleted正好一次或者它的onError正好一次，而且此后不能再调用观察者的任何其它方法。

![create](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/create.png)

RxJava将这个操作符实现为 `create` 方法。

建议你在传递给`create`方法的函数中检查观察者的`isUnsubscribed`状态，以便在没有观察者的时候，让你的Observable停止发射数据或者做昂贵的运算。

示例代码：

```java
Observable.create(new Observable.OnSubscribe<Integer>() {
    @Override
    public void call(Subscriber<? super Integer> observer) {
        try {
            if (!observer.isUnsubscribed()) {
                for (int i = 1; i < 5; i++) {
                    observer.onNext(i);
                }
                observer.onCompleted();
            }
        } catch (Exception e) {
            observer.onError(e);
        }
    }
 } ).subscribe(new Subscriber<Integer>() {
        @Override
        public void onNext(Integer item) {
            System.out.println("Next: " + item);
        }

        @Override
        public void onError(Throwable error) {
            System.err.println("Error: " + error.getMessage());
        }

        @Override
        public void onCompleted() {
            System.out.println("Sequence complete.");
        }
    });
```

输出：

```
Next: 1
Next: 2
Next: 3
Next: 4
Sequence complete.
```

`create`方法默认不在任何特定的调度器上执行。

- Javadoc: [`create(OnSubscribe)`](http://reactivex.io/RxJava/javadoc/rx/Observable.html#create(rx.Observable.OnSubscribe))

## Defer

直到有观察者订阅时才创建Observable，并且为每个观察者创建一个新的Observable

![defer](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/defer.c.png)

`Defer`操作符会一直等待直到有观察者订阅它，然后它使用Observable工厂方法生成一个Observable。它对每个观察者都这样做，因此尽管每个订阅者都以为自己订阅的是同一个Observable，事实上每个订阅者获取的是它们自己的单独的数据序列。

在某些情况下，等待直到最后一分钟（就是知道订阅发生时）才生成Observable可以确保Observable包含最新的数据。

![defer](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/defer.png)

RxJava将这个操作符实现为 `defer` 方法。这个操作符接受一个你选择的Observable工厂函数作为单个参数。这个函数没有参数，返回一个Observable。

`defer`方法默认不在任何特定的调度器上执行。

- Javadoc: [`defer(Func0)`](http://reactivex.io/RxJava/javadoc/rx/Observable.html#defer(rx.functions.Func0))

### switchCase

![switchCase](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/switchCase.png)

可选包 `rxjava-computation-expressions` 中有一个类似的操作符。`switchCase`操作符有条件的创建并返回一个可能的Observables集合中的一个。

![ifThen](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/ifThen.png)

可选包 `rxjava-computation-expressions` 中还有一个更简单的操作符叫`ifThen`。这个操作符检查某个条件，然后根据结果，返回原始Observable的镜像，或者返回一个空Observable。

## Empty/Never/Throw

### Empty

创建一个不发射任何数据但是正常终止的Observable

### Never

创建一个不发射数据也不终止的Observable

### Throw

创建一个不发射数据以一个错误终止的Observable

这三个操作符生成的Observable行为非常特殊和受限。测试的时候很有用，有时候也用于结合其它的Observables，或者作为其它需要Observable的操作符的参数。

RxJava将这些操作符实现为 `empty`，`never`和`error`。`error`操作符需要一个`Throwable`参数，你的Observable会以此终止。这些操作符默认不在任何特定的调度器上执行，但是`empty`和`error`有一个可选参数是Scheduler，如果你传递了Scheduler参数，它们会在这个调度器上发送通知。

- Javadoc: [empty()](http://reactivex.io/RxJava/javadoc/rx/Observable.html#empty())
- Javadoc: [never()](http://reactivex.io/RxJava/javadoc/rx/Observable.html#never())
- Javadoc: [error(java.lang.Throwable)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#error(java.lang.Throwable))

## From

将其它种类的对象和数据类型转换为Observable

![from](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/from.c.png)

当你使用Observable时，如果你要处理的数据都可以转换成展现为Observables，而不是需要混合使用Observables和其它类型的数据，会非常方便。这让你在数据流的整个生命周期中，可以使用一组统一的操作符来管理它们。

例如，Iterable可以看成是同步的Observable；Future，可以看成是总是只发射单个数据的Observable。通过显式地将那些数据转换为Observables，你可以像使用Observable一样与它们交互。

因此，大部分ReactiveX实现都提供了将语言特定的对象和数据结构转换为Observables的方法。

![from](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/from.png)

在RxJava中，`from`操作符可以转换Future、Iterable和数组。对于Iterable和数组，产生的Observable会发射Iterable或数组的每一项数据。

示例代码

```java
Integer[] items = { 0, 1, 2, 3, 4, 5 };
Observable myObservable = Observable.from(items);

myObservable.subscribe(
    new Action1<Integer>() {
        @Override
        public void call(Integer item) {
            System.out.println(item);
        }
    },
    new Action1<Throwable>() {
        @Override
        public void call(Throwable error) {
            System.out.println("Error encountered: " + error.getMessage());
        }
    },
    new Action0() {
        @Override
        public void call() {
            System.out.println("Sequence complete");
        }
    }
);
```

输出

```
0
1
2
3
4
5
Sequence complete
```

对于Future，它会发射Future.get()方法返回的单个数据。`from`方法有一个可接受两个可选参数的版本，分别指定超时时长和时间单位。如果过了指定的时长Future还没有返回一个值，这个Observable会发射错误通知并终止。

`from`默认不在任何特定的调度器上执行。然而你可以将Scheduler作为可选的第二个参数传递给Observable，它会在那个调度器上管理这个Future。

- Javadoc: [from(array)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#from(T%5B%5D))
- Javadoc: [from(Iterable)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#from(java.lang.Iterable))
- Javadoc: [from(Future)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#from(java.util.concurrent.Future))
- Javadoc: [from(Future,Scheduler)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#from(java.util.concurrent.Future,%20rx.Scheduler))
- Javadoc: [from(Future,timeout, timeUnit)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#from(java.util.concurrent.Future,%20long,%20java.util.concurrent.TimeUnit))

### RxJavaAsyncUtil

![from func)](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/fromFunc0.png)

此外，在可选包 `RxJavaAsyncUtil` 中，你还可以用下面这些操作符将actions，callables，functions和runnables转换为发射这些动作的执行结果的Observable：

- fromAction
- fromCallable
- fromFunc0
- fromRunnable

在这个页面 [Start](http://reactivex.io/documentation/operators/start.html) 查看关于这些操作符的更多信息。

![from](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/St.from.png)

注意：还有一个可选的`StringObservable`类中也有一个`from`方法，它将一个字符流或者一个REader转换为一个发射字节数组或字符串的Observable。

### runAsync2

注意：这里与后面`start`操作符里的`runAsync`说明重复了

在单独的`RxJavaAsyncUtil`包中（默认不包含在RxJava中）,还有一个`runAsync`函数。传递一个`Action`和一个`Scheduler`给`runAsync`，它会返回一个`StoppableObservable`，这个Observable使用`Action`产生发射的数据项。

传递一个`Action`和一个`Scheduler`给`runAsync`，它返回一个使用这个`Action`产生数据的`StoppableObservable`。这个`Action`接受一个`Observable`和一个`Subscription`作为参数，它使用`Subscription`检查`unsubscribed`条件，一旦发现条件为真就立即停止发射数据。在任何时候你都可以使用`unsubscribe`方法手动停止一个`StoppableObservable`（这会同时取消订阅与这个`StoppableObservable`关联的`Subscription`）。

由于`runAsync`会立即调用`Action`并开始发射数据，在你创建StoppableObservable之后到你的观察者准备好接受数据之前这段时间里，可能会有一部分数据会丢失。如果这不符合你的要求，可以使用`runAsync`的一个变体，它也接受一个`Subject`参数，传递一个`ReplaySubject`给它，你可以获取其它丢失的数据了。

### decode

![decode](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/St.decode.png)

`StringObservable`类不是默认RxJava的一部分，包含一个`decode`操作符，这个操作符将一个多字节字符流转换为一个发射字节数组的Observable，这些字节数组按照字符的边界划分。

## Interval

创建一个按固定时间间隔发射整数序列的Observable

![interval](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/interval.c.png)

`Interval`操作符返回一个Observable，它按固定的时间间隔发射一个无限递增的整数序列。

![interval](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/interval.png)

RxJava将这个操作符实现为`interval`方法。它接受一个表示时间间隔的参数和一个表示时间单位的参数。

- Javadoc: [interval(long,TimeUnit)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#interval(long,%20java.util.concurrent.TimeUnit))
- Javadoc: [interval(long,TimeUnit,Scheduler)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#interval(long,%20java.util.concurrent.TimeUnit%20rx.Scheduler))

![timer](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/timer.p.png)

还有一个版本的`interval`返回一个Observable，它在指定延迟之后先发射一个零值，然后再按照指定的时间间隔发射递增的数字。这个版本的`interval`在RxJava 1.0.0中叫做`timer`，但是那个方法已经不建议使用了，因为一个名叫`interval`的操作符有同样的功能。

Javadoc: [interval(long,long,TimeUnit)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#interval(long,%20long,%20java.util.concurrent.TimeUnit)) Javadoc: [interval(long,long,TimeUnit,Scheduler)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#interval(long,%20long,%20java.util.concurrent.TimeUnit,%20rx.Scheduler))

`interval`默认在`computation`调度器上执行。你也可以传递一个可选的Scheduler参数来指定调度器。

## Just

创建一个发射指定值的Observable

![just](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/just.png)

Just将单个数据转换为发射那个数据的Observable。

Just类似于From，但是From会将数组或Iterable的数据取出然后逐个发射，而Just只是简单的原样发射，将数组或Iterable当做单个数据。

注意：如果你传递`null`给Just，它会返回一个发射`null`值的Observable。不要误认为它会返回一个空Observable（完全不发射任何数据的Observable），如果需要空Observable你应该使用[Empty](https://mcxiaoke.gitbooks.io/rxdocs/content/operators/Just.html#Empty)操作符。

RxJava将这个操作符实现为`just`函数，它接受一至九个参数，返回一个按参数列表顺序发射这些数据的Observable。

示例代码：

```java
Observable.just(1, 2, 3)
          .subscribe(new Subscriber<Integer>() {
        @Override
        public void onNext(Integer item) {
            System.out.println("Next: " + item);
        }

        @Override
        public void onError(Throwable error) {
            System.err.println("Error: " + error.getMessage());
        }

        @Override
        public void onCompleted() {
            System.out.println("Sequence complete.");
        }
    });
```

输出

```
Next: 1
Next: 2
Next: 3
Sequence complete.
```

- Javadoc: [just(item)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#just(T)) (还有其它接受二到九个参数的版本)

## Range

创建一个发射特定整数序列的Observable

![range](https://mcxiaoke.gitbooks.io/rxdocs/content/images/operators/range.png)

Range操作符发射一个范围内的有序整数序列，你可以指定范围的起始和长度。

RxJava将这个操作符实现为`range`函数，它接受两个参数，一个是范围的起始值，一个是范围的数据的数目。如果你将第二个参数设为0，将导致Observable不发射任何数据（如果设置为负数，会抛异常）。

`range`默认不在任何特定的调度器上执行。有一个变体可以通过可选参数指定Scheduler。

- Javadoc: [range(int,int)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#range(int,%20int))
- Javadoc: [range(int,int,Scheduler)](http://reactivex.io/RxJava/javadoc/rx/Observable.html#range(int,%20int%20rx.Scheduler))

## Repeat

