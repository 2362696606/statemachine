# 教程
示例使用定义可用状态和事件的枚举 `States` 和 `Events`。

## 定义状态机
我们使用 `StateMachineDefinitionBuilder` 来定义我们的状态机。对于支持 async/await 的状态机使用 `AsyncMachine` 命名空间中的那个，对于不支持 async/await 的状态机使用 `Machine` 命名空间中的那个。

```c#
var builder = new StateMachineDefinitionBuilder<int, int>();
```

### 定义转换

#### 简单转换

```c#
builder.In(States.A)
   .On(Events.B).Goto(States.B);
```

如果状态机处于状态 `A` 并接收到事件 `B`，则它执行到状态 `B` 的转换。

#### 带动作的转换

```c#
builder.In(States.A)
    .On(Events.B)
        .Goto(States.B)
        .Execute(() => { /* 在这里做某事 */ });
```

动作用 `Execute` 定义。可以在单个转换上定义多个动作。动作按定义的相同顺序执行。动作定义为委托。因此，您可以使用 lambda 表达式或普通委托。

支持以下签名：

```c#
Execute<T>(Action<T> action) // 获取传递给 Fire 的参数访问权限
Execute(Action) // 用于不需要访问传递给 Fire 的参数的动作
Execute<T>(Func<T, Task> action) // 仅异步机器，获取传递给 Fire 的参数访问权限
Execute(Func<T> action) // 仅异步机器，用于不需要访问传递给 Fire 的参数的动作
```

动作可以使用传递给状态机 `Fire` 方法的事件参数。
如果您指定为泛型参数类型的类型与事件一起传递的参数不匹配，则会抛出异常。

#### 带守卫的转换

```c#
builder.In(States.A)
    .On(Events.B)
        .If(arguments => false).Goto(States.B1)
        .If(arguments => true).Goto(States.B2);
```

守卫用于决定如果为状态上的单个事件定义了多个转换，则采用哪个转换。守卫可以使用传递给状态机 `Fire` 方法的事件参数。
采用第一个守卫返回 `true` 的转换。

守卫的签名如下：

```c#
If<T>(Func<T, bool> guard) // 获取传递给 Fire 的参数访问权限
If<T>(Func<T, Task<bool>> guard) // 仅异步机器，获取传递给 Fire 的参数访问权限
If(Func<bool> guard) // 用于不需要访问传递给 Fire 的参数的守卫
If(Func<Task<bool>> guard) // 仅异步机器，用于不需要访问传递给 Fire 的参数的守卫
```

#### 进入和退出动作

```c#
builder.In(States.A)
    .ExecuteOnEntry(() => { /* 执行进入动作内容 */ }
    .ExecuteOnExit(() => { /* 执行退出动作内容 */ };
```

当执行转换时，首先执行当前状态的退出动作。然后执行转换动作。最后，执行新当前状态的进入动作。

进入和退出动作的签名如下：

```c#
ExecuteOnEntry(Action action)
ExecuteOnEntry<T>(Action<T> action) // 获取传递给 Fire 的参数访问权限
ExecuteOnEntry(Func<Task> action) // 仅异步机器
ExecuteOnEntry<T>(Func<T, Task> action) // 仅异步机器，获取传递给 Fire 的参数访问权限
```

#### 内部和自身转换
内部和自身转换是从状态到自身的转换。

当执行内部转换时，状态不会退出，即不执行退出或进入动作。
当执行自身转换时，状态会退出并重新进入，即执行退出和进入动作（如果有的话）。

```c#
builder.In(States.A)
    .On(Events.Self).Goto(States.A) // 自身转换
    .On(Events.Internal)            // 内部转换
```

### 定义层次结构
以下示例定义了 `B1`、`B2` 和 `B3` 是状态 `B` 的子状态。
`B1` 被定义为状态 `B` 的初始子状态。

```c#
builder.DefineHierarchyOn(States.B)
    .WithHistoryType(HistoryType.None)
	.WithInitialSubState(States.B1)
	.WithSubState(States.B2)
	.WithSubState(States.B3);
```

#### 历史类型
在定义层次结构时，您可以定义重新进入状态时使用哪种历史类型：
- None：状态进入其初始子状态。子状态本身进入其初始子状态，依此类推，直到达到最内层的嵌套状态。
- Deep：状态进入其最后活动的子状态。子状态本身进入其最后活动的状态，依此类推，直到达到最内层的嵌套状态。
- Shallow：状态进入其最后活动的子状态。子状态本身进入其初始子状态，依此类推，直到达到最内层的嵌套状态。

### 初始化状态机
状态机需要知道它应该从哪个状态开始。

```c#
builder.WithInitialState(States.A)
```

## 构建定义
然后我们构建我们的定义：

```c#
var definition = builder.Build()
```

然后可以使用该定义来生成状态机 - 您需要多少就生成多少。
例如，您可以将定义作为单例存储在 ASP.NET 后端中，并为每个新请求创建一个状态机。

## 创建、启动和停止状态机
一旦您定义了状态机，就可以开始使用它。
创建被动或主动状态机，支持或不支持 async/await：

```c#
var machine = definition.CreatePassiveStateMachine() // 创建被动状态机
```

```c#
var machine = definition.CreateActiveStateMachine() // 创建主动状态机
```

一旦启动状态机，它将执行触发到它上面的事件：

```c#
machine.Start();
```

只有在状态机启动时才处理事件。但是，您可以在启动状态机之前排队事件。一旦启动状态机，它就会开始执行事件。

要暂停事件处理，可以停止状态机：

```c#
machine.Stop();
```

如果您愿意，可以然后再次启动状态机，然后停止它，再次启动，依此类推。

## 触发事件
要让状态机工作，您向它发送事件：

```c#
machine.Fire(Events.B);
```

这会将事件 `B` 触发到状态机上，它将对其当前状态执行此事件的相应转换。

您还可以向状态机传递一个参数，该参数可以被转换动作和守卫使用：

```c#
machine.Fire(Events.B, anArgument);
```

另一种可能性是发送优先级事件：

```c#
machine.FirePriority(Events.B);
```

在这种情况下，事件 `B` 被排在所有排队事件的前面。这在错误场景中特别有用，可以立即转到错误状态，而不首先执行任何其他已排队的事件。

教程到此结束。有关特定主题的更多详细信息，请参阅文档的其余部分。

编码愉快！
