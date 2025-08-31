# 迁移到版本 5

在版本 5 中，我们将状态机使用分为三个不同的步骤：
- 定义状态机
- 从定义创建状态机
- 运行状态机

现在可以从现有定义快速创建状态机。

版本 5 之前的示例状态机：
```c#
var machine = new PassiveStateMachine<States, Events>("my state machine");

machine
    .In(States.Off)
    .On(Events.TurnOn)
        .Goto(States.On)
        .Execute(SayHello);

machine
    .In(States.On)
    .On(Events.TurnOff)
        .Goto(States.Off)
        .Execute(SayBye);

machine
    .Initialize(States.Off);

machine
    .Start();
```

在版本 5 中，相同的状态机如下所示：
```c#
// 创建定义构建器
var builder = new StateMachineDefinitionBuilder<States, Events>();

builder
    .In(States.Off)
    .On(Events.TurnOn)
        .Goto(States.On)
        .Execute(SayHello);

builder
    .In(States.On)
    .On(Events.TurnOff)
        .Goto(States.Off)
        .Execute(SayBye);

builder
    .WithInitialState(States.Off); // 初始状态现在在定义时设置

// 创建定义以便稍后从中生成状态机
var definition = builder
    .Build();

// 从同一定义创建您需要的任意数量的状态机
var machine =    
    .CreatePassiveStateMachine("my state machine"); // 您也可以创建主动状态机

machine
    .Start();
```

确保您使用正确的 `StateMachineDefinitionBuilder`：
- 来自命名空间 `Appccelerate.StateMachine.Machine` 用于**不**支持 async/await 的状态机
- 来自命名空间 `Appccelerate.StateMachine.AsyncMachine` 用于**支持** async/await 的状态机

## 扩展 API 中的更改

版本 5 中也更改了扩展 API。
不是可变状态，而是将状态定义传递给扩展。
