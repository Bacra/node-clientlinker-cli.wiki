## Flows Example

```
exports = module.exports = flows;
function flows(runtime, callback)
{
	return callback.next();
}

// 可选接口
// 获取client下的method列表
exports.methods = function(client)
{
	return Promise.resolve(['.. method list ..']);
};
// 自动初始化client
exports.initConfig = function(linkerOptions)
{
	return Promise.resolve(['.. client list ..']);
};
```

### runtime

| Prototype          | Description                        |
|--------------------|------------------------------------|
| `action`           | `linker.run()` 参数1，模块及调用方法  |
| `query`            | `linker.run()` 参数2，路由信息       |
| `body`             | `linker.run()` 参数3，请求主体       |
| `options`          | `linker.run()` 参数4，请求配置       |
| `method`           | 从`action` 解析到的调用方法          |
| `env`             | 运行中中间件产生的数据变量，例如：`env.source`表示执行来源，当前有`run` `httpproxy` `cli`三个取值；`env.httpproxyLevel`表示httpproxy执行次数      |
| `client`           | client 模块对象                     |
| `linker`           | linker 模块对象                     |
| `promise`          | `run`执行的Promise对象              |
| `timing`           | 最后一次重试[耗时时间信息](#flowruntiming)             |
| `retry`            | 数组，包含重试的[FlowsRun对象](#flowsrun)          |
| `navigationStart`  | 运行开始时间，属于timing一部分        |
| `lastFlow()`       | 获取当前最后执行的flow的[callback信息](#callback)  |


### callback

| Prototype 		        | Description             |
|---------------------------|-------------------------|
| `callback(err, data)`     | 返回错误信息和内容        |
| `promise`                 | flow执行的Promise对象    |
| `flow`                    | flow对象                 |
| `timing`                  | flow执行过程中的[时间信息](#flowtiming)   |
| `resolve(data)`           | `promise.reslove`       |
| `reject(err)`             | `promise.reject`        |
| `next()`                  | 执行下一个flow，并且返回Promise对象  |
| `nextAndResolve()`        | 同`next`，并且自动在下一个flow Promise resolve后执行`callback`   |


### flowTiming

| Prototype       | Description    |
|-----------------|----------------|
| `start`         | 开始时间        |
| `end`           | 结束时间        |


### FlowsRun

| Prototype       | Description    |
|-----------------|----------------|
| `runnedFlows`   | 数组，包含正在或者已经执行的flow的[callbak信息](#callback)        |
| `timing`        | [FlowRunTiming](#flowruntiming)        |
| `promise`       | 主Promise对象   |
| `lastFlow()`    | 获取当前最后执行的flow的[callback信息](#callback)  |


### FlowRunTiming

一次重试的起始和结束时间

| Prototype                 | Description             |
|---------------------------|-------------------------|
| `flowsStart`              | `flowsRun.run`开始时间    |
| `flowsEnd`                | `flowsRun.run`结束时间    |

