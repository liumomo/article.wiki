# 1. 工作流引擎执行服务的设计与主要实现

工作流引擎执行服务是工作流引擎的核心，可以说，在某些场景下，工作流引擎就是工作流引擎执行服务，这一部分的好坏对一个工作流引擎是至关重要的。
这一章介绍如何设计一个实用的工作流引擎执行服务，并给出主要实现。

## 1.1 设计与主要实现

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

    public Node(String id) {
        super(id);
    }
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
* 活动节点(Activity)，通常意义上的一个业务节点，有着自己的业务处理逻辑


它们的关系为：

![图](http://assets.processon.com/chart_image/61cd71b0e0b34d1be77c9744.png?)


为什么这么设计呢？我们接下来逐个分析。

因子流程节点涉及到流程实例的概念，故本章暂不说明。


#### 1.1.2.1 并行节点(Fork)和同步节点(Join)

Fork和Join一定要成对的出现，即：一个Join的存在一定是为了同步某个Fork的。鉴于二者的特殊关系，我们在这一节，一并进行说明。

并行节点(Fork)和同步节点(Join)可以说是工作流中最难设计的节点之一，为了让大家能够轻松的理解设计思想和设计意图，我们一步一步的对设计进行演化，最终达到一个可用的版本，
虽然这样做有些啰嗦，也有浪费篇幅的嫌疑，但是效果不错，总体而言，利大于弊。

我们知道，流程运行到Fork节点后，一条执行流变为多条执行流，这里我们假设所有的出边都可并行流出，也就是说，一条执行流变为N条执行流，N等于Fork的出边条数。

那么如何变为多条执行流呢？根据ISM理论和模型，我们只要把下一次需要调度的多个节点放入到State的tobeStarted集合中即可，这样，当下次调度发生的时候，tobeStarted集合中的节点就会依次的被调用，从而达到多条流都被执行的目的。


Fork代码示意如下：

```java

public class Fork extends Node {

    public Fork(String id) {
        super(id);
    }

    @Override
    public void eventHandle(FuncDescriptor funcDescriptor, State<Object> nextState) {

    }

    @Override
    public void transfer(FuncDescriptor funcDescriptor, State<Object> nextState) {
        outGoings.forEach(transition -> {
            nextState.tobeStarted.add(new FuncDescriptor(transition.to));
        });
    }

}


```


流程运行到Join节点后，需要同步多条执行流，即：如果多条执行流都到达了，那么流程接着往下走，否则，等待，直到它们都到达。

清楚了这个语义之后，设计时，需要Join知道对应Fork的出边条数，然后，每次被调度时，都要检查是否它们都到达了，这里使用了一个简单的计数逻辑。


Join代码示意如下：

```java

public class Join extends Node {

    public Join(String id, int count) {
        super(id);
        //记录对应Fork的出边条数
        options.put("ForkOutGoingsCount", count);
    }

    @Override
    public void eventHandle(FuncDescriptor funcDescriptor, State<Object> nextState) {

    }

    @Override
    public void transfer(FuncDescriptor funcDescriptor, State<Object> nextState) {
        //每次减一
        Integer count = (Integer) options.get("ForkOutGoingsCount");
        count--;

        //减到零，意味着同步完成，流程接着往下走
        if (count == 0)
            nextState.tobeStarted.add(new FuncDescriptor(outGoings.iterator().next().to));
        else
            options.put("ForkOutGoingsCount", count);
    }

}

```


到此，有些同学可能会有疑问，那就是，这样做是伪并行的，因为ISM的调度是单线程的，节点的执行逻辑也在调度线程之内，因此，实际上还是单条执行流的。
实际上，这里有个概念上的小误解，即：多条执行流不等于多线程，它们两个不是一个概念，多线程更多的是计算机上的一个术语，强调的是同一时刻有多个逻辑被同时处理，注重于微观，
而多条执行流更多的是业务上的一个术语，强调的的是有多个事在做，注重于中观、宏观，比如：一个线程在下载，一个线程在听歌，可以说是多线程的，一个学生既要学习数学也要学习英语，可以说是多条执行流。总体来说，多条执行流对于时限上的要求没有多线程那么高。

那么，Fork-Join模型可不可以用于处理那种多线程的场景呢？答案是可以的，我们只要覆写ISM的调度逻辑，把这种Fork产生出来的任务，以线程池的方式运行并调起即可，这里就不在详细展开了。

上述设计应对非常幼稚的使用场景还是可以的，稍微复杂一点的场景，就不在适用了，举例如下。

例一、Fork的出边数不等于执行流数，如下图所示

![图](http://assets.processon.com/chart_image/61ce77745653bb069feb983d.png)

Fork有两条出边，E1、E2，这两条边上都是由条件表达式的，如果此时a=100,那么Fork会产生两条并行执行流，即：顺着E1、E2往下走，A、B被调起；
如果此时a=2,那么Fork不会产生并行执行流，而还是按照原来的那条主执行流执行，即：顺着E1往下走，A被调起；
如果此时a=0,那么Fork不会产生并行执行流，而是终止运行，因为两条出边上的条件都为False。

这就要求我们能够动态的在运行期得知并行执行流数目，而不是在流程定义时得知。

例二、有些执行流会在中途被取消

参加上图，如果a=100,那么接下A、B会被调起，由于某些原因，B被取消了，那么意味着B不会流转到Join，
在这种情况下，Join就会一直等下去，流程永远不会往下走。

这就又要求我们能够动态感知并行执行流数目的变化，从而进行更进一步的处理。

例三、动态增减出边

Fork由上图的两条出边E1、E2，在运行期增加了一条出边E3，如下图所示：

![图](http://assets.processon.com/chart_image/61ceae3e7d9c083657b0d738.png)

如果不加处理的化，那么Join将被击穿，即：Join之后的节点会被调用不止一次。

这就又要求我们能够动态修改并行执行流数，进行更进一步的处理。

为了能够解决上面这些问题，我们引入了ForkToken的概念。

一个Fork会产生很多个Token，这些Token会顺着流程在节点之间进行流转，当流转到Join节点时，如果对应的Fork的所有Token都已经拿到，意味着同步结束，流程可以接着往下走了，否则，同步等待，举例如下图所示：

![图](http://assets.processon.com/chart_image/61ceb0ed07912973efb04154.png)

当流程流转到Fork时，Fork会根据当时的条件(a=9)，产生两个token，t1、t2，即：流程接下来流转到节点A、B。
此时，A节点持有t1，B节点持有t2,如下图所示：

![图](http://assets.processon.com/chart_image/61ceb158f346fb0692ae057d.png)

接下来，A执行，A执行完毕后，流转到Join进行执行，此时Join持有t1，Join发现其并没有完全持有所有的token，故在这里等待，如下图所示：

![图](http://assets.processon.com/chart_image/61ceb19be401fd7a538edda3.png)


接下来，B执行，B执行完毕后，流转到Join进行执行，此时Join持有t1、t2，如下图所示：

![图](http://assets.processon.com/chart_image/61ceb1b9e401fd7a538ede43.png)

然后，Join发现其完全持有所有的token，故接着往下走，调起C，同时清空所有其对应的Fork的所有token，如下图所示：

![图](http://assets.processon.com/chart_image/61ceb1fa1e08530666643d61.png)

至此，一个基本的ForkToken的概念就描述完毕了。细心的同学可能注意到一句话：“清空所有其对应的Fork的所有token”，为什么要这么做呢？这里是为了应对Fork-Join嵌套的情况，举个复杂的例子进行说明，如下图所示：

![图](http://assets.processon.com/chart_image/61ceb5f60e3e7441570b2bc1.png)

Fork_A产生了三个它自己的token，a1、a2、a3，然后流程接着往下走，把它们分别传递给了接下来的三个节点，如下图所示：

![图](http://assets.processon.com/chart_image/61ceb7f5e0b34d1be77f07e2.png)


接下来，Fork_B被调起，它产生了两个它自己的token，b1、b2，此时，Fork_B节点持有三个token，如下图所示：

![图](http://assets.processon.com/chart_image/61ceb89707912973efb0629e.png)


接下来，Fork_B把**非自己产生的token同时传递给了A、B**，把**自己产生的token分别传递给了A、B**，如下图所示：

![图](http://assets.processon.com/chart_image/61ceb9727d9c083657b107b0.png)



接下来，某个时间点，Join_B会持有的token如下图所示：

![图](http://assets.processon.com/chart_image/61cebaaa1efad4259cef9e94.png)

此时，Join_B除了持有对应的Fork_B产生的所有token外，还持有Fork_A的一个token ，按照上面的逻辑，Join_B会清空所有Fork_B产生的token，即：b1、b2。同时把其他token接着往下传递，如下图所示：

![图](http://assets.processon.com/chart_image/61cebc84e401fd7a538f0a0d.png)

然后，按照正常逻辑，继续往下流转，对于Fork_A-Join_A来讲，Fork_B-Join_B这个嵌套好像没有发生过。

首先，恭喜您，能看到这里已经很不容易了，接下来，介绍如何用代码来实现这个设计。

在代码中，我们需要设计State中的payload具体类型，同时也需要在payload中存储token，示意代码如下：


```java

public class Data extends HashMap<String, Object> implements Map<String, Object> {

    private static final String MAP_KEY_FORKTOKENTS_MAP = "____MAP_KEY_FORKTOKENTS_MAP____";

    public Data() {
    }

    public Map<String, Set<ForkToken>> getForkTokensMap() {
        return (Map<String, Set<ForkToken>>) super.computeIfAbsent(MAP_KEY_FORKTOKENTS_MAP, k -> new HashMap<String, HashSet<ForkToken>>());
    }
}


```

节点、边、流程定义等类，也需要进行相应的修改，如下：

```java

public class Definition extends Funcs<Data> {
    public Set<Transition> transtions = new LinkedHashSet<>();
}

public abstract class Node extends Func<Data> {

    //出边集合
    public Set<Transition> outGoings = new LinkedHashSet<>();

    //入边集合
    public Set<Transition> inComings = new LinkedHashSet<>();

    //存储节点配置信息
    protected Map<String, Object> options = new HashMap<>();

    public Node(String id) {
        super(id);
    }
}

public class Transition {
    public String from;
    public String to;

    public String condition;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Transition that = (Transition) o;
        return Objects.equals(from, that.from) &&
                Objects.equals(to, that.to);
    }

    @Override
    public int hashCode() {
        return Objects.hash(from, to);
    }
}


```


token需要用一个类型来表示，同时，需要防重，如下：

```java

public class ForkToken {
    public String id;
    //对应的fork
    public String forkID;
    //对应的fork一共产生了多少个token
    public int total;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        ForkToken forkToken = (ForkToken) o;
        return total == forkToken.total &&
                Objects.equals(id, forkToken.id) &&
                Objects.equals(forkID, forkToken.forkID);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, forkID, total);
    }
}

```


我们用ForkTokenManager来管理token，代码量比较多，请大家仔细阅读，如下：

```java

public class ForkTokenManager {

    public Map<String, Set<ForkToken>> nodeID2Tokens = new HashMap<>();


    public static synchronized ForkTokenManager instance(State<Data> lasted) {
        ForkTokenManager forkTokenManager = new ForkTokenManager();
        if (lasted != null) {
            Data data = lasted.payload;
            forkTokenManager.nodeID2Tokens = data.getForkTokensMap();
        }

        return forkTokenManager;
    }

    /**
     *
     * @param fromNodeID
     * @param toNodeID
     * 把fromNodeID节点持有的所有token，移动到toNodeID节点
     */
    public void pass2Node(String fromNodeID, String toNodeID) {
        Set<ForkToken> forkTokensFrom = nodeTokens(fromNodeID);
        Set<ForkToken> forkTokensTo = nodeTokens(toNodeID);
        forkTokensTo.addAll(forkTokensFrom);
        forkTokensFrom.clear();
    }

    /**
     *
     * @param forkID
     * @param nodeID
     * @return 是否nodeID节点持有所有forkID产生的token
     */
    public boolean allInOneNode(String forkID, String nodeID) {
        Set<ForkToken> nodeAllForkTokenList = nodeTokensOfFork(nodeID, forkID);
        Set<ForkToken> forkTokens = tokensOfFork(forkID);
        return nodeAllForkTokenList.size() == forkTokens.size();
    }

    private void removeToken(Set<ForkToken> tokens) {
        nodeID2Tokens.values().forEach(x -> x.removeAll(tokens));
    }

    /**
     * @param forkID
     * 清空某个forkID产生的所有token
     */
    public void removeToken(String forkID) {
        Set<ForkToken> forkTokenList = tokensOfFork(forkID);
        removeToken(forkTokenList);
    }

    //add a fork token to a holder fo nodeID

    /**
     * 添加一个token到nodeID，使得nodeID新持有一个tokenID
     * @param nodeID
     * @param forkID
     * @param tokenID
     * @return
     */
    public boolean addToken(String nodeID, String forkID, String tokenID) {
        Set<ForkToken> forkTokenList = tokensOfFork(forkID);

        //不能重复添加
        if (forkTokenList.stream().anyMatch(forkToken -> forkToken.id.equals(tokenID))) return false;

        forkTokenList.forEach(forkToken -> {
            assert forkToken.total == forkTokenList.size();
            forkToken.total++;
        });

        ForkToken forkToken = new ForkToken();
        forkToken.total = forkTokenList.size() == 0 ? 1 : forkTokenList.iterator().next().total;
        forkToken.forkID = forkID;
        forkToken.id = tokenID;

        nodeTokens(nodeID).add(forkToken);
        return true;
    }


    /**
     *
     * @param forkID
     * @return forkID产生的所有token集合
     */
    public Set<ForkToken> tokensOfFork(String forkID) {
        return this.nodeID2Tokens.values().stream().flatMap(Collection::stream)
                .filter(forkToken -> forkToken.forkID.equals(forkID))
                .collect(Collectors.toSet());
    }

    /**
     *
     * @param nodeID 节点标识
     * @return 该节点持有的所有token
     */
    public Set<ForkToken> nodeTokens(String nodeID) {
        return this.nodeID2Tokens.computeIfAbsent(nodeID, x -> new HashSet<>());
    }


    /**
     * @param nodeID
     * @param forkID
     * @return nodeID上持有的某个forkID的token集合
     */
    public Set<ForkToken> nodeTokensOfFork(String nodeID, String forkID) {
        return nodeTokens(nodeID).stream().filter(x -> x.forkID.equals(forkID)).collect(Collectors.toSet());
    }

}

```

经过上述代码铺垫，最终的Fork节点的代码来了，示意如下：

```java

public class Fork extends Node {


    //条件表达式求值接口
    private IExprEval exprEval;

    public Fork(String id, IExprEval exprEval) {
        super(id);
        this.exprEval = exprEval;
    }

    @Override
    public void eventHandle(FuncDescriptor funcDescriptor, State<Data> nextState) {

    }

    @Override
    public void transfer(FuncDescriptor funcDescriptor, State<Data> nextState) {
        ForkTokenManager forkTokenManager = ForkTokenManager.instance(nextState);

        //得到所有边上表达式为true的出边
        List<Transition> trueOutGoingTransitions = outGoings.stream()
                .filter(transition -> exprEval.eval(transition.condition))
                .collect(Collectors.toList());

        //没有合适的出边，则报错
        if (trueOutGoingTransitions.size() == 0)
            throw new RuntimeException("all outGoings are false!!");


        //得到本节点上所有的token
        Set<ForkToken> nodeTokens = forkTokenManager.nodeTokens(id);

        trueOutGoingTransitions
                .forEach(transition -> {
                    //把出边对应的终止节点加入到调度
                    nextState.tobeStarted.add(new FuncDescriptor(transition.to));
                    //传递本fork产生的token
                    forkTokenManager.addToken(transition.to, id, transition.from + "_" + transition.to);
                    //传递非本fork产生的token
                    forkTokenManager.nodeTokens(transition.to).addAll(nodeTokens);
                });

        //清空本节点持有的token
        forkTokenManager.nodeTokens(id).clear();
    }

}

```

请大家仔细阅读上述代码，加深对设计的理解。

与其配套的Join节点的代码如下：

```java

public class Join extends Node {

    private final String forkID;

    public Join(String id, String forkID) {
        super(id);
        this.forkID=forkID;
    }

    @Override
    public void eventHandle(FuncDescriptor funcDescriptor, State<Data> nextState) {

    }

    @Override
    public void transfer(FuncDescriptor funcDescriptor, State<Data> nextState) {
        Transition next = next(nextState);
        if (next != null)
            nextState.tobeStarted.add(new FuncDescriptor(next.to));
    }


    protected Transition next(State<Data> returnState) {
        ForkTokenManager forkTokenManager = ForkTokenManager.instance(returnState);

        //所有的token都持有
        if (!forkTokenManager.allInOneNode(forkID, id)) return null;

        //清空对应的fork的所有token
        //清空后，本节点就不在持有对应的fork的任何token
        forkTokenManager.removeToken(forkID);

        Transition next = outGoings.iterator().next();

        //传递到下游
        forkTokenManager.pass2Node(id, next.to);

        return next;
    }
}

```

需要注意的是，当生成Join对象时，需要把其对应的Fork的一些信息传递进去，否则无法使用！！！


#### 1.1.2.2 活动节点(Activity)

作为通常意义上的业务逻辑处理节点，Activity的设计要能够考虑到未来不可知的各种业务处理逻辑，因此，需要定义清楚Activity的职责，它的职责，也就是处理逻辑，简单的表示，如下图所示：

![图](http://assets.processon.com/chart_image/61d3a841637689065d11dca1.png)

首先，要进行业务逻辑的处理，业务逻辑的处理时间有长有短，对于短时长的逻辑，如果处理完毕，那么流程接着往下走，也就是调起下一个节点；对于长时长的逻辑，我们不能在这里一直等待，因为这样会拖慢整体流程的执行速度，而是要把它加入到进行中节点集合，这样，在未来某个时候，它执行完毕的时候，能够让流程继续往下执行。

在设计上，处理业务这个方法要做成抽象的，这样才能适配各种不同的业务处理逻辑，由于一个节点有很多个出边，到底从哪里出呢？因此，需要这个方法的返回值是边，这样，如果没有返回值，意味着流程没有处理完毕，有返回值，意味着流程处理完毕了，需要这个出边。

同时，考虑到未来某个时刻，长时长逻辑处理完毕，需要流程接着往下走，我们要加入相应的方法。

别忘记，执行完毕，调起下一个节点的时候，需要传递forkToken。

代码如下：

```java

public abstract class Activity extends Node {

    public Activity(String id) {
        super(id);
    }

    @Override
    public void eventHandle(FuncDescriptor funcDescriptor, State<Data> nextState) {

    }

    @Override
    public void transfer(FuncDescriptor funcDescriptor, State<Data> nextState) {
        //处理业务
        Transition next = process(funcDescriptor, nextState, true);

        //处理完毕
        if (next != null) {
            next(nextState, next);
        } else {
            //未处理完毕，加入到进行中集合
            if (nextState.tobeStarted.contains(funcDescriptor))
                nextState.ing.add(funcDescriptor);
        }
    }


    //准备调起下一个节点
    protected void next(State<Data> nextState, Transition next) {
        ForkTokenManager forkTokenManager = ForkTokenManager.instance(nextState);
        //传递token
        forkTokenManager.pass2Node(id, next.to);

        nextState.tobeStarted.add(new FuncDescriptor(next.to));
    }

    /**
     *
     * @param funcDescriptor 描述
     * @param nextState 最新的状态
     * @param onEnter true : 第一次被调度，也就是处理业务 ，false : 第一次调度没有处理完，经过长时间的处理，处理完毕后
     * @return 出边 ：null表示处理中，非null表示出边是哪个
     */
    protected abstract Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter);


    /**
     * 长时长逻辑处理完毕，需要调此方法，让流程继续往下走
     * @param funcDescriptor
     * @param nextState
     */
    public void onSubmit(FuncDescriptor funcDescriptor, State<Data> nextState) {

        Transition next = process(funcDescriptor, nextState, false);
        if (next != null) {
            next(nextState, next);
            nextState.ing.remove(funcDescriptor);
        }
    }

}

```






#### 1.1.2.3 开始节点(Start)

Start相对来说比较简单，它存在的意义在于标识一个流程的起点，即：流程从哪里开始运行。
其本身并没有什么其他业务相关的逻辑需要处理，需要注意的是，Start只有出边，没有入边，否则它就不是一个Start。

换个角度来看，Start也是一个Activity，只是它没有业务逻辑需要处理罢了，因此，可继承至Activity。

代码如下：

```java

public class Start extends Activity {

    public Start(String id) {
        super(id);
    }

    @Override
    protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter){
        return outGoings.iterator().next();
    }
}


```

#### 1.1.2.4 结束节点(End)

相对于Start，流程中也要有End，流程流转到此意味着流程结束，停止流转。

End只有入边，没有出边，否则它就不是一个End。

同理，End也是一个Activity，只是它业务逻辑比较简单，需要清除所有在途节点和将要被调起节点。

代码如下：

```java

public class End extends Activity {

    public End(String id) {
        super(id);
    }

    @Override
    protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
        /*
            nextState.setToNoneToDo(){
                tobeStarted.clear();
                ing.clear();
            }
         */
        nextState.setToNoneToDo();
        return null;
    }
}


```

在接下来介绍子流程节点(Sub)时，End节点还需要加入更多的逻辑，届时在继续修改End节点。




#### 1.1.2.5 选择节点(XOR)

XOR是N选一的逻辑，即：多条出边选择一条继续往下流转。
因其不是分裂为多条并发流往下走，故不能复用Fork的逻辑。

它本身的语义比较简单，从多条出边中找到那条边上条件为TRUE的，然后接着走就可以了，如果找不到，或找的多了，那就报错即可。

代码如下：

```java

public class XOR extends Activity {


    //条件表达式求值接口
    private IExprEval exprEval;

    public XOR(String id, IExprEval exprEval) {
        super(id);
        this.exprEval = exprEval;
    }

    @Override
    protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {

        //找到所有可以出的边
        List<Transition> trueOutGoingTransitions = outGoings.stream()
                .filter(transition -> exprEval.eval(transition.condition))
                .collect(Collectors.toList());

        if (trueOutGoingTransitions.size() == 0)
            throw new RuntimeException("at least one outgoing should exist!");

        if (trueOutGoingTransitions.size() > 1)
            throw new RuntimeException("more then one outgoing exist!");

        return trueOutGoingTransitions.get(0);
    }

}

```






#### 1.1.2.6 监听消息节点(Rx)

流程运转到监听节点(Rx)时候，Rx会等待，直到某个其感兴趣的消息出现。

这里面的等待有两个语义，一个语义是说它只是监听未来，即：先监听，然后等待，直到发送消息节点发送了那个消息。
另一个语义是说它监听历史，即：先查找消息历史，如果有那个消息，就认为已经监听到了，否则，在开启监听未来。
对于前者，如果发送消息节点在前，监听在后，那么流程永远走不下去。
对于后者，能够解决前者的问题，但又引出了新的问题：历史消息可能是旧消息，有可能同一消息被处理多次。
所以，实际使用时，按照场景进行选择，或者自行派生Rx节点，自定义特殊监听消息逻辑。

这里面有一个问题，监听历史的情况下，历史消息从哪里来呢？就是说，历史消息存在哪里。
其实这里并没有严格的语义约束，只是一般情况下，都会存在状态(State)之中，这样如果状态回滚的话，历史也就一并回滚了，不会发生穿越的情况。

按照上述思路，修改后的Data代码如下：

```java

public class Data extends HashMap<String, Object> implements Map<String, Object> {

    private static final String MAP_KEY_FORKTOKENTS_MAP = "____MAP_KEY_FORKTOKENTS_MAP____";
    private static final String MAP_KEY_MSG_HISTORY = "____MAP_KEY_MSG_HISTORY____";


    public Data() {
    }

    public Map<String, Set<ForkToken>> getForkTokensMap() {
        return (Map<String, Set<ForkToken>>) super.computeIfAbsent(MAP_KEY_FORKTOKENTS_MAP, k -> new HashMap<String, HashSet<ForkToken>>());
    }


    public List<Msg<?>> getMsgHistory() {
        return (List<Msg<?>>) super.computeIfAbsent(MAP_KEY_MSG_HISTORY, k -> new ArrayList<Msg<?>>());
    }

}


```


Rx的代码如下：

```java

public class Rx extends Activity {

    //监听模式
    public static final String KEY_MODEL = "KEY_MODEL";
    public static final String KEY_MSG = "KEY_MSG";
    //监听历史
    public static final String MODEL_LISTEN_AND_FIND = "MODEL_LISTEN_AND_FIND";
    //监听未来
    public static final String MODEL_LISTEN_ONLY = "MODEL_LISTEN_ONLY";

    public Rx(String id, Map<String, Object> options) {
        super(id);
        this.options.putAll(options);
    }

    
    //是否为我感兴趣的消息存在判断
    protected boolean isMyMsg(FuncDescriptor funcDescriptor, Msg<?> msg) {
        return msg.name.equals(options.get(KEY_MSG));
    }

    @Override
    public void eventHandle(FuncDescriptor funcDescriptor, State<Data> nextState) {
        if (isMyMsg(funcDescriptor, nextState.toIngMsg)) {
            Transition next = outGoings.iterator().next();
            next(nextState, next);
            nextState.ing.remove(funcDescriptor);
        }

    }

    @Override
    protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
        //监听未来
        if (MODEL_LISTEN_ONLY.equals(options.get(KEY_MODEL))) {
            return null;
        }

        //监听历史
        List<Msg<?>> msgHistory = nextState.payload.getMsgHistory();
        //历史中查找消息
        Msg<?> msg = msgHistory.stream()
                .filter(x -> isMyMsg(funcDescriptor, x))
                .findAny()
                .orElse(null);

        //找不到，则继续监听未来
        if (msg == null) {
            return null;
        }

        //找到则继续往下走
        return outGoings.iterator().next();
    }
}


```


#### 1.1.2.7 发送消息节点(Tx)

有了Rx节点，为了逻辑更清晰，我们需要有对应的Tx节点，就是专门负责发送消息的节点，这样才能成为一个闭环。

Tx的逻辑比较简单，就是简单的修改State的toIngMsg变量，需要注意的是，每次发送消息，要把消息存一份到历史中，这样才能使得Rx的MODEL_LISTEN_AND_FIND模式能够正常工作。

代码如下：

```java


public class Tx extends Activity {


    private final Msg<?> msg;

    public Tx(String id, Msg<?> msg) {
        super(id);
        this.msg=msg;
    }

    @Override
    protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
        nextState.toIngMsg = msg;

        //放入历史
        List<Msg<?>> msgHistory = nextState.payload.getMsgHistory();
        msgHistory.add(nextState.toIngMsg);

        return outGoings.iterator().next();
    }

}

```








到此为止，流程定义及其节点已经介绍完了，这里只是一些基本的节点，大多数情况下，我们不会直接使用，而是根据这些定义、节点，派生出符合各种业务场景的实现类。

同时，我们发现，在流程定义及节点定义的设计中，考虑了很多流程执的一些情况，这说明，流程定义是需要考虑流程执行的，接下来的章节，我们着重设计一下流程执行。


### 1.1.3 流程执行


当有了流程定义之后，下一步就是发起这个流程了，也就是说流程要被执行。一个流程发起后，叫做一个流程实例。

例如：请假流程是个流程定义，张三发起了这个流程，有了一个流程实例，李四发起了这个流程，又有了一个流程实例。

一个流程定义会对应多个流程实例，它们会按照流程定义进行流转，在流转过程中，由于各自实例数据的不同，实际的流转情况并不相同。

那么如何设计流程实例这个类呢？

首先，一个流程实例必须要有流程定义，否则无法执行，其次，要有唯一标识，用以区分同一定义的不同实例。

我们知道，流程实例的运作，其实就是个ISM，故，其是需要ISM作为底层支撑的。

有了以上这些成员变量，应该定义哪些方法呢？如下：

* start() , 开始一个流程实例的流转，这个是最基本的方法，必须要有。
* start(Data data) , 以指定的数据开始一个流程的流转
* List<FuncDescriptor> allIngActivities() ，流转过程中，会有一些Activity接进入到休眠状态，要能够得知这些节点
* submitActivity(FuncDescriptor funcDescriptor) , 需要把某个休眠中的Activity重新激活
* signal(Msg<?> msg) , 有时，需要给流程实例发送消息，让其继续流转
* cancelIngActivity(FuncDescriptor funcDescriptor)，有些情况下，需要取消休眠状态中的某个Activity的执行
* cancel()，也会取消整个流程实例的执行
* boolean isComplete() ，判断流程实例是否已经执行完毕，进入休眠状态并不意味着流程实例执行完毕
* State<Data> latestState()，得到流程实例当前的最新状态

代码如下：

```java

public class Instance {

    private String id;

    //使用ISM最为底层核心运行时
    private final Case<Data> aCase = new Case<>();

    public Instance(String id, Definition2 definition) {
        this.id = id;
        aCase.funcs = definition;
    }

    public String getId() {
        return id;
    }

    //激活某个休眠中的Activity
    public void submitActivity(FuncDescriptor funcDescriptor) {

        if (!(aCase.funcs.node(funcDescriptor.funcID) instanceof Activity))
            throw new RuntimeException("only Activity can submit!");

        if (!aCase.currentState.ing.contains(funcDescriptor)) {
            throw new RuntimeException("can't find funcDescriptor in ing collection!");
        }

        aCase.transfer((latestState) -> {
            Activity activity = (Activity) aCase.funcs.node(funcDescriptor.funcID);
            //提交
            activity.onSubmit(funcDescriptor, latestState);
        });
        //继续流转
        aCase.resume();
    }

    //发送消息
    public void signal(Msg<?> msg) {
        //直接修改toIngMsg
        aCase.transfer((latestState) -> {
            latestState.toIngMsg = msg;
        });

        //继续流转
        aCase.resume();
    }


    //开始一个流程实例的流转
    public void start() {
        start(null);
    }


    //以指定的数据开始一个流程的流转
    public void start(Data data) {
        if (aCase.currentState != null)
            throw new RuntimeException("Instance has already started!");

        Data dataTemp = data == null ? new Data() : data;

        //初始化payLoad
        State<Data> initialState = new State<>();
        initialState.payload = dataTemp;

        //找到Start节点
        Func<Data> startFunc = aCase.funcs.id2Func.values().stream()
                .filter(func -> Start.class.isAssignableFrom(func.getClass()))
                .findAny().orElse(null);

        if (startFunc == null) throw new RuntimeException("cann't find Start Node!");

        //把Start节点加入到集合中
        initialState.tobeStarted.add(new FuncDescriptor(startFunc.id));

        aCase.start(initialState);
    }


    //取消进行中的某个Activity
    public void cancelIngActivity(FuncDescriptor funcDescriptor) {

        if (!(aCase.funcs.node(funcDescriptor.funcID) instanceof Activity))
            throw new RuntimeException("only Activity can submit!");

        if (!aCase.currentState.ing.contains(funcDescriptor)) {
            throw new RuntimeException("can't find funcDescriptor in ing collection!");
        }

        aCase.transfer((latestState) -> {
            latestState.ing.remove(funcDescriptor);
        });

    }

    //取消整个流程实例的执行
    public void cancel() {
        aCase.transfer(State::setToNoneToDo);
    }

    //得到休眠状态中的Activity
    public List<FuncDescriptor> allIngActivities() {
        return new ArrayList<>(aCase.currentState.ing);
    }

    //流程实例是否已经执行完毕
    public boolean isComplete() {

        /*
            public boolean noneToDo() {
                if (!tobeStarted.isEmpty()) return false;
                return ing.isEmpty();
            }
         */
        return aCase.currentState.noneToDo();
    }

    //当前的最新状态
    public State<Data> latestState() {
        return aCase.currentState;
    }
}


```


### 1.1.4 子流程


子流程节点是另外一个工作流中最难设计的节点。

当主流程运行到Sub(子流程)节点时，本节点会发起另外一个流程x，直到这个x执行完毕，主流程继续往下走。
通常意义上讲，这里的x是主流程的一部分，即：与主流程共享状态、主流程取消则子流程一定取消、子流程不会脱离主流程而单独存在。
当然，子流程的语义还有很多种，这里就不在一一展开。


在流程运行到节点时，有时候，节点需要用到流程实例(Instance)的一些方法或属性，故，需要节点(Node)中持有对流程实例(Instance)的引用。修改后的Node代码如下：

```java

public abstract class Node extends Func<Data> {

    //出边集合
    public Set<Transition> outGoings = new LinkedHashSet<>();

    //入边集合
    public Set<Transition> inComings = new LinkedHashSet<>();

    //存储节点配置信息
    protected Map<String, Object> options = new HashMap<>();

    public Instance instance;

    public Node(String id) {
        super(id);
    }
}

```

需要注意的是，子流程不是立刻就能执行完毕的，意味着，Sub节点也是要能够进入到进行中状态的，要对此情况进行处理。
一个流程可能有许多个子流程，当Sub唤醒时，需要注意区分是那个子流程引起的唤醒。

虽然主子流程共享状态数据，但是子流程毕竟还是一个流程，它也有它自己的一些运行时状态数据，这部分数据是不共享的。


代码如下：

```java

public class Sub extends Activity {

    //子流程流程定义
    private Definition definition;

    public static final String KEY_CHILDINSTANCE_ID = "KEY_CHILDINSTANCE_ID";

    public Sub(String id, Definition definition) {
        super(id);
        this.definition = definition;
    }

    @Override
    protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
        //第一次被调度
        if (onEnter) {

            //初始化一个新的子流程实例
            Instance childInstance = initNewChildInstance(funcDescriptor);

            //生成传递给子流程的业务数据
            Data data = childInstanceInitalData(nextState.payload);

            //启动子流程实例
            childInstance.start(data);

            /* 子流程运行中 ...... */

            //子流程很快运行完毕
            if (childInstance.isComplete()) {
                //善后处理
                doAfterChildFinished(funcDescriptor, nextState);
                //接着往下走
                return outGoings.iterator().next();
            } else {
                //子流程运行没有结束，处于休眠状态
                return null;
            }

        }

        //第二次被调起，从休眠中
        else {
            //善后处理
            doAfterChildFinished(funcDescriptor, nextState);
            //接着往下走
            return outGoings.iterator().next();
        }
    }


    public Data childInstanceInitalData(Data other) {
        Data data = new Data();
        data.putAll(other);

        //只传递业务数据，状态控制数据不传
        data.remove(Data.MAP_KEY_FORKTOKENTS_MAP);
        data.remove(Data.MAP_KEY_MSG_HISTORY);

        return data;
    }

    public void childData2Parent(Data child, Data parent) {

        //只传递业务数据，状态控制数据不传
        child.remove(Data.MAP_KEY_FORKTOKENTS_MAP);
        child.remove(Data.MAP_KEY_MSG_HISTORY);

        parent.putAll(child);
    }

    private Instance initNewChildInstance(FuncDescriptor funcDescriptor) {
        try {


            Instance childInstance = new Instance(UUID.randomUUID().toString(), definition);

            //维护父子关系
            childInstance.parent = instance;
            instance.childRen.add(childInstance);

            //存储本节点的那个子流程实例ID
            funcDescriptor.getOptions().put(KEY_CHILDINSTANCE_ID, childInstance.getId());

            return childInstance;
        } catch (Exception e) {
            throw new RuntimeException(e);
        }

    }

    private void doAfterChildFinished(FuncDescriptor funcDescriptor, State<Data> returnState) {
        //恢复子流程实例
        Instance childInstance = loadChildInstance(funcDescriptor);
        //子流程传递业务数据到父流程
        childData2Parent(childInstance.latestState().payload, returnState.payload);
        //移除父子关系
        instance.childRen.remove(childInstance);
        childInstance.parent = null;
    }

    private Instance loadChildInstance(FuncDescriptor funcDescriptor) {

        //得到本节点的那个子流程实例ID
        String childInstanceID = (String) funcDescriptor.getOptions().get(KEY_CHILDINSTANCE_ID);

        //从流程实例中，得到本节点的那个子流程实例
        return instance.childRen.stream()
                .filter(pvmInstance1 -> pvmInstance1.getId().equals(childInstanceID))
                .findAny()
                .orElse(null);
    }

}

```

相应的，End节点也需要进行修改，代码如下：


```java

public class End extends Activity {

    public End(String id) {
        super(id);
    }

    @Override
    protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
        /*
            nextState.setToNoneToDo(){
                tobeStarted.clear();
                ing.clear();
            }
         */
        nextState.setToNoneToDo();

        //是个子流程
        if (instance.parent != null) {
            //找到休眠中的那个Sub节点
            FuncDescriptor funcDescriptorSub = instance.parent.allIngActivities().stream()
                    .filter(ingFuncDescriptor ->
                            instance.getId().equals(ingFuncDescriptor.getOptions().get(Sub.KEY_CHILDINSTANCE_ID)))
                    .findFirst().orElse(null);


            //提交
            if (funcDescriptorSub != null)
                instance.parent.submitActivity(funcDescriptorSub);
        }

        return null;
    }
}


```

相应的，Instance也需要进行修改，代码如下：

```java

public class Instance {

    ......

    public Instance parent;

    public List<Instance> childRen = new ArrayList<>();

    ......


    public Instance(String id, Definition2 definition) {
        this.id = id;
        aCase.funcs = definition;
        definition.id2Func.values()
                .forEach(func -> ((Node2) func).instance = this);
    }

    ......

}

```



上述代码并没有考虑在取消情况下，子流程该如何处理，请读者自行思考。






### 1.2 示例

接下来用几个示例来说明如何使用上述代码，看完之后，印象会更深刻。

注：为了方便演示和举例，示例代码有些冗余，实际生产环境还需进一步的封装和扩展。

#### 1.2.1 Activity


```java

    @Test
    public void testActivity() {

        Definition definition = new Definition();
        definition.addNode(new Start("start"));
        definition.addNode(new Activity("hello") {
            @Override
            protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
                nextState.payload.put("STR", "hello world!");
                return outGoings.iterator().next();
            }
        });
        definition.addNode(new End("end"));

        definition.transtions.add(new Transition("start", "hello", null));
        definition.transtions.add(new Transition("hello", "end", null));

        definition.build();

        Instance instance = new Instance("instanceID", definition);
        instance.start();

        assertEquals("hello world!", instance.latestState().payload.get("STR"));
    }

```

#### 1.2.2 Fork-Join

```java

@Test
    public void testForkJoin() {


        Definition definition = new Definition();
        definition.addNode(new Start("start"));
        definition.addNode(new Fork("fork", "true"::equalsIgnoreCase));
        definition.addNode(new Activity("hello1") {
            @Override
            protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
                nextState.payload.put("hello1", "hello1");
                return outGoings.iterator().next();
            }
        });
        definition.addNode(new Activity("hello2") {
            @Override
            protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
                nextState.payload.put("hello2", "hello2");
                return outGoings.iterator().next();
            }
        });
        definition.addNode(new Activity("hello3") {
            @Override
            protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
                nextState.payload.put("hello3", "hello3");
                return outGoings.iterator().next();
            }
        });
        definition.addNode(new Join("join","fork"));
        definition.addNode(new End("end"));

        definition.transtions.add(new Transition("start", "fork", null));
        definition.transtions.add(new Transition("fork", "hello1", "true"));
        definition.transtions.add(new Transition("fork", "hello2", "true"));
        definition.transtions.add(new Transition("fork", "hello3", "false"));
        definition.transtions.add(new Transition("hello1", "join", null));
        definition.transtions.add(new Transition("hello2", "join", null));
        definition.transtions.add(new Transition("hello3", "join", null));
        definition.transtions.add(new Transition("join", "end", null));


        definition.build();

        Instance instance = new Instance("instanceID", definition);
        instance.start();

        assertEquals("hello1", instance.latestState().payload.get("hello1"));
        assertEquals("hello2", instance.latestState().payload.get("hello2"));
        assertFalse(instance.latestState().payload.containsKey("hello3"));
    }

```


#### 1.2.3 Rx-Tx

```java

@Test
    public void testRxTx() {


        Definition definition = new Definition();
        definition.addNode(new Start("start"));
        definition.addNode(new Fork("fork", "true"::equalsIgnoreCase));

        Map<String,Object> rxOption=new HashMap<>();
        rxOption.put(Rx.KEY_MODEL,Rx.MODEL_LISTEN_AND_FIND);
        rxOption.put(Rx.KEY_MSG,"myMsgName");
        definition.addNode(new Rx("rx",rxOption));

        definition.addNode(new Activity("hello1") {
            @Override
            protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
                nextState.payload.put("hello1", "hello1");
                return outGoings.iterator().next();
            }
        });

        definition.addNode(new Tx("tx",new Msg<>("myMsgName","helloMsg")));


        definition.addNode(new Join("join","fork"));
        definition.addNode(new End("end"));

        definition.transtions.add(new Transition("start", "fork", null));
        definition.transtions.add(new Transition("fork", "rx", "true"));
        definition.transtions.add(new Transition("rx", "hello1", null));
        definition.transtions.add(new Transition("fork", "tx", "true"));
        definition.transtions.add(new Transition("hello1", "join", null));
        definition.transtions.add(new Transition("tx", "join", null));
        definition.transtions.add(new Transition("join", "end", null));


        definition.build();

        Instance instance = new Instance("instanceID", definition);
        instance.start();

        assertEquals("hello1", instance.latestState().payload.get("hello1"));
    }

```

#### 1.2.4 Sub

```java

@Test
    public void testSub() {

        Definition definitionChild = new Definition();
        definitionChild.addNode(new Start("start"));
        definitionChild.addNode(new Activity("hello") {
            @Override
            protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
                nextState.payload.put("STR_CHILD", "hello world!");
                return outGoings.iterator().next();
            }
        });
        definitionChild.addNode(new End("end"));
        definitionChild.transtions.add(new Transition("start", "hello", null));
        definitionChild.transtions.add(new Transition("hello", "end", null));
        definitionChild.build();

        Definition definitionMain = new Definition();
        definitionMain.addNode(new Start("start"));
        definitionMain.addNode(new Activity("hello") {
            @Override
            protected Transition process(FuncDescriptor funcDescriptor, State<Data> nextState, boolean onEnter) {
                nextState.payload.put("STR_MAIN", "hello world!");
                return outGoings.iterator().next();
            }
        });
        definitionMain.addNode(new Sub("sub",definitionChild));
        definitionMain.addNode(new End("end"));
        definitionMain.transtions.add(new Transition("start", "hello", null));
        definitionMain.transtions.add(new Transition("hello", "sub", null));
        definitionMain.transtions.add(new Transition("sub", "end", null));
        definitionMain.build();

        Instance instance = new Instance("instanceID", definitionMain);
        instance.start();

        assertEquals("hello world!", instance.latestState().payload.get("STR_MAIN"));
        assertEquals("hello world!", instance.latestState().payload.get("STR_CHILD"));
    }

```

