我正在将文档从 www.appccelerate.com（那里的文档不是最新的 :-( ）迁移到这里，因为在这里更新文档更省时。

## 功能特性

- 使用枚举、整数、字符串或您自己的类作为状态和事件 - 形成单类状态机。
- 转换、进入和退出动作。
- 转换守卫
- 具有历史行为的分层状态，可以始终初始化到相同状态或最后活动状态。
- 支持 async/await
- 流畅的定义语法。
- 被动状态机同步处理状态转换。
- 主动状态机在状态机的工作线程上异步处理状态转换。
- 主动状态机是线程安全的
- 当前状态、排队事件和历史状态可以被持久化
- 扩展支持以扩展状态机的功能。
- 可扩展的详细日志记录简化了调试。
- 状态机报告可以是文本、csv 或 yEd 图表。或者编写您自己的报告。

## 状态机

Appccelerate 包含四种不同的状态机：
- 被动状态机
- 主动状态机
- 异步被动状态机
- 异步主动状态机

异步和非异步变体都实现了称为 `IStateMachine` 的接口。为了更好的可测试性和灵活性，我建议您仅通过接口引用您的状态机，并使用依赖注入来获取任一实现。然后您可以在测试中使用被动状态机作为主动状态机的替代品，以简化测试，因为所有内容都在同一线程上运行。

### 状态和事件
状态机使用状态和事件来定义。状态和事件必须是 `IComparable`（`enum`、`int`、`string`、...）。如果您有一组已知的状态和事件，那么我建议您使用枚举，这会使代码更具可读性。如果您计划在状态机中构建一些灵活性（例如在基类中添加状态、转换），那么您最好使用"开放"类型，如 `string` 或 `integer`。

### 转换
转换是状态切换，在响应触发到状态机的事件时执行。您可以按状态和事件定义采用哪个转换，因此定义要转到哪个状态。

### 动作
您可以在转换上或状态的进入或退出时定义动作。转换动作在响应事件而采用转换时执行。状态的进入和退出动作在状态机由于采用的转换而进入或退出状态时执行。在分层状态的情况下，可以执行多个进入和退出动作。

### 守卫
守卫让您可以根据布尔条件决定执行哪个转换。当事件被触发到状态机上时，它会获取当前状态中为该触发事件定义的所有转换，并执行第一个守卫返回 true 的转换。

### 扩展
扩展可用于扩展状态机的功能。它们提供了例如编写日志记录器的简单方法。

### 报告
开箱即用，Appccelerate 提供了文本报告、csv 报告和 yEd 图表报告器。您可以通过仅实现 `IStateMachineReport` 来添加自己的报告。

## 简单示例状态机

```c#
public class SimpleStateMachine
{
    private enum States
    {
        On,
        Off
    }

    private enum Events
    {
        TurnOn,
        TurnOff
    }

    private readonly PassiveStateMachine<States, Events> machine;

    public SimpleStateMachine()
    {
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
            .WithInitialState(States.Off);

        machine = builder
            .Build()
            .CreatePassiveStateMachine();

        machine.Start();
    }

    public void TurnOn()
    {
        machine
            .Fire(
                Events.TurnOn);
    }

    public void TurnOff()
    {
        machine
            .Fire(
                Events.TurnOff);
    }

    private void SayHello()
    {
        Console.WriteLine("hello");
    }

    private void SayBye()
    {
        Console.WriteLine("bye");
    }
}
```

## 更多文档

- [教程](documentation/tutorial.zh-CN.md)
- [示例](documentation/example.zh-CN.md)
- [迁移到 V5.x](documentation/migratingToV5.zh-CN.md)
