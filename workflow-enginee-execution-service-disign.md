
# 1. 工作流引擎执行服务的设计与主要实现

工作流引擎执行服务是工作流引擎的核心，可以说，在某些场景下，工作流引擎就是工作流引擎执行服务，这一部分的好坏对一个工作流引擎是至关重要的。
这一章介绍如何设计一个实用的工作流引擎执行服务，并给出主要实现。

## 1.1 设计

工作流引擎执行服务一般分为两大部分，一个是流程定义，一个是流程执行，及其由它们引出的其他配套机制。
接下来，分别进行介绍。


### 1.1.1 流程定义

流程定义，即：定义一个流程的流转过程。

宏观上讲，一个流程是由流程节点及节点之间的走向决定的，如下图所示：

![图](http://assets.processon.com/chart_image/61cd5491e0b34d1be77bd476.png)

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

    //options with this function
    protected Map<String, Object> options = new HashMap<>();

}

```






#### 1.1.2 流程执行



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



总结一下，这一章开始主要介绍了ISM的设计，采用了迭代的思想，逐步的把设计演化到了最终的版本，接下来，用代码实现了该设计的主要内容，最后，用了三个测试用例演示了如何使用代码。我相信，经过以上三步，同学们已经能够理解了ISM的原理，并且可以在生产环境中进行灵活的运用了。




