# 1. 工作流引擎执行服务的设计与主要实现

工作流引擎执行服务是工作流引擎的核心，可以说，在某些场景下，工作流引擎就是工作流引擎执行服务，这一部分的好坏对一个工作流引擎是至关重要的。
这一章介绍如何设计一个实用的工作流引擎执行服务，并给出主要实现。

## 1.1 设计

工作流引擎执行服务一般分为两大部分，一个是流程定义，一个是流程执行，及其由它们引出的其他配套机制。
接下来，分别进行介绍。


### 1.1.1 流程定义

流程定义，即：定义一个流程的流转过程。

宏观上讲，一个流程是由流程节点及节点之间的走向决定的，如下图所示：

![图](http://assets.processon.com/chart_image/61cd5491e0b34d1be77bd476.png?)

其中，N1,N2,N3,N4,N5为节点，E1,E2,E3,E4,E5为边，流程的流转由开始节点(N1)开始，按照边的箭头方向往下流转，直达结束节点(N5)。

进一步的，我们暂且把某个节点流出的边成为该节点的出边，反之为入边，例如：N1的出边为E1、E1为N1的出边、E1为N2的入边、N2的两个入边为E1和E2、N5没有出边、N5只有一个入边E5。

一般来说，只有出边没有入边的点，我们称之为开始节点，流程的流转从开始节点开始；
相应的，只有入边而没有出边的点，我们称之为结束节点，流程的流转在结束节点结束。


#### 1.1.1.1 节点

如何设计节点呢？根据常识判断，一定会有很多种不同类型的节点，每种节点有不同的概念范畴、属性和行为，但无论如何，它们还是有一些共同的东西的，因此，我们可以首先设计一个抽象的节点，用于据此派生出各种其他节点。

那么，这个抽象节点包含哪些信息呢？直观上讲，从图中可以发现，节点包含边，因此我们用一个集合来表示这个节点所有的边。

从另一个角度讲，出边和入边的应用场景是有很大不同的，如：出边一般来讲经常用于流转相关的场景，入边一般用于回溯相关的场景。故此，我们要把边分为两类，用两个集合表示，一个是出边的集合，一个是入边的集合。

从大的维度来讲，一次流程的运行就是对一个状态的处理，流程中的每一次节点遍历就是对状态的一个转换，因此，我们可以使用ISM相关的理论，把一个节点看为是一个Func，即：一个转换。

这样，节点派生自Func。


另外，节点一定有一些自己的配置信息，这些信息可以存储在一个Map结构的成员变量里面。

暂时(代码随着设计的深入，会不断的进化，不是最终版本)用代码示意如下：

```java
public abstract class Node extends Func<Object> {
    //出边集合
    public Set<Transition> outGoings = new LinkedHashSet<>();
    //入边集合
    public Set<Transition> inComings = new LinkedHashSet<>();
    //存储节点配置信息
    protected Map<String, Object> options = new HashMap<>();
}
```

边用Transition表示，那么它是怎么表示的呢？

#### 1.1.1.2 边

按照节点的设计思路，我们来分析边，发现，边是用来连接两个节点的，因此边至少包含两个属性一个是起始节点，另一个是终止节点。

边有一些性质，如下：

* 两个节点之间最多存在一条出边或者入边，即：不存在这样的两条边，它们的起始节点相同的同时，终止节点也相同
* 多条边可以有一个共同的起始节点，即：一个节点可以有很多个出边

针对第一个性质，我们可以用起始节点和终止节点来唯一标识一条边。

针对第二个性质，流程流转时，我们到底该走那一条边，进而可以到达下一个节点，或者我们该走哪些出边，进而可以到达下一批节点呢？
实践中，我们会在边上加上一个条件表达式的属性，这个表达式的求值为真，那么这个边就可以走。

例如：E2边上的条件表达式为${a>b}，如果此时a=2,b=1，那么这条出边可以走，如果a=1,b=2，那么这条出边不可以走。

注：具体来说，条件表达式是什么语法、采用什么解析器、变量如何传入、如何使用，这里不细展开来讲。

代码示意如下：

```java
public class Transition {
    public String from;
    public String to;
    public String condition;
}
```

#### 1.1.1.3 节点和边整合

到此为止，一个流程定义所要包含的元素我们已经给出了基本的定义，是时候把他们整合起来了。

流程定义本身我们用Definition来表示，相应的，按照ISM理论，它派生自Funcs类。

代码示意如下：

```java
public class Definition extends Funcs<Object> {
    public Set<Transition> transtions = new LinkedHashSet<>();
}
```

我们看到，这里并没有显示的表示所有节点的集合这个属性，其实它是保存在Funcs中的，
Funcs中有个属性：Map<String, Func<T>> id2Func ，可以存储Func，而Node又是继承自Func的，因此这里
是隐士的有所有节点集合这个属性的。


总结一下，到此为止，我们可以使用Definition来表示一个流程定义本身，使用Node来表示流程定义中的节点，
使用Transition来表示节点之间的边了，但是，这样的设计还远远不够，没有达到可实际落地应用的程度，接下来，
我们继续细化我们的设计。


### 1.1.2 流程节点

按照理论，流程中一共有以下几大类节点，分别是：

* 开始节点(Start)，流程以此开始流转
* 结束节点(End)，流程到此结束流转
* 子流程节点(Sub)，流程到此开始执行另外一个流程x，x执行完毕后，接着往下走
* 并行节点(Fork)，流程到此会分裂为多条并行的执行流，共同执行，直达碰到同步节点
* 同步节点(Join)，流程到此会把多条并行的执行流，汇聚为一条执行流
* 选择节点(XOR)，N选一，多条出边选择一条继续往下流转
* 发送消息节点(Tx)，发送消息给监听消息节点，然后继续往下走
* 监听消息节点(Rx)，流程到此会等待，直到指定的消息出现，才会继续往下走
* 活动节点(Activity)，通常意义上的一个节点，一个出边，一个入边

它们的关系为：

![图](http://assets.processon.com/chart_image/61cd71b0e0b34d1be77c9744.png?)


为什么这么设计呢？我们接下来逐个分析。

#### 1.1.2.1 并行节点(Fork)

ddddd



#### 1.1.3 流程执行



### 1.2 主要实现

有了上面的设计，我们来看看主要的实现，在代码中，如何落地上述设计。

**注：这里只是示例性代码，十分不建议直接用于生产环境。**


#### 1.2.1 状态



### 1.3 示例

接下来用几个示例来说明如何使用上述代码，看完之后，印象会更深刻。

注：为了方便演示和举例，示例代码有些冗余，实际生产环境还需进一步的封装和扩展。

#### 1.3.1 HelloWord

```java
@Test
    public void testHello() {
        Func<String> outHelloFunc = new Func<String>("outHelloFunc") {
            @Override
            public void eventHandle(FuncDescriptor funcDescriptor, State<String> nextState) {
            }
            @Override
            public void transfer(FuncDescriptor funcDescriptor, State<String> nextState) {
                nextState.payload="hello world!";
            }
        };
        Funcs<String> funcs = new Funcs<>();
        funcs.addNode(outHelloFunc);
        State<String> state=new State<>();
        state.tobeStarted.add(new FuncDescriptor("outHelloFunc"));
        Case<String> aCasecase = new Case<>();
        aCasecase.funcs=funcs;
        aCasecase.start(state);
        assertEquals("hello world!",state.payload);
    }
```

这一章介绍如何设计一个实用的工作流引擎执行服务，并给出主要


总结一下，这一章开始主要介绍了ISM的设计，采用了迭代的思想，逐步的把设计演化到了最终的版本，接下来，用代码实现了该设计的主要内容，最后，用了三个测试用例演示了如何使用代码。我相信，经过以上三步，同学们已经能够理解了ISM的原理，并且可以在生产环境中进行灵活的运用了。