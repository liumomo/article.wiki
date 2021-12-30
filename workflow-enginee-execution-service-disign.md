
## 1. 工作流引擎执行服务的设计与主要实现

工作流引擎执行服务是工作流引擎的核心，可以说，在某些场景下，工作流引擎就是工作流引擎执行服务，这一部分的好坏对一个工作流引擎是至关重要的。
这一章介绍如何设计一个实用的工作流引擎执行服务，并给出主要实现。

### 1.1 设计

工作流引擎执行服务一般分为两大部分，一个是流程定义，一个是流程执行，及其由它们引出的其他配套机制。
接下来，分别进行介绍。


#### 1.1.1 流程定义

流程定义，即：定义一个流程的流转过程。

宏观上讲，一个流程是由流程节点及节点之间的走向决定的，所以这里就抽象出两个概念：节点、边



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




