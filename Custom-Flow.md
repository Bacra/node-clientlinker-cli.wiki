## Flows Example

```
exports = module.exports = flows;
function flows(runtime, callback)
{
	callback.next();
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

| Prototype       | Description                        |
|-----------------|------------------------------------|
| `methodKey`     | `linker.run()` 参数1，模块及调用方法  |
| `query`         | `linker.run()` 参数2，路由信息       |
| `body`          | `linker.run()` 参数3，请求主体       |
| `runOptions`    | `linker.run()` 参数4，请求配置       |
| `methodName`    | 从`methodKey` 解析到的调用方法       |
| `client`        | client 模块对象                     |
| `promise`       | `run`执行的Promise对象                     |
| `timing`        | [耗时时间信息](#timing)             |
| `retry`         | 已重试次数                          |


### callback

| Prototype 		        | Description             |
|---------------------------|-------------------------|
| `callback(err, data)`     | 返回错误信息和内容        |
| `promise`                 | flow执行的Promise对象    |
| `resolve(data)`           | `promise.reslove`       |
| `reject(err)`             | `promise.reject`        |
| `next(async)`             | 执行下一个flow，并且返回Promise对象，`!async`则自动在下一个flow Promise resolve后，自动执行`callback`  |

### timing

| Prototype 		        | Description             |
|---------------------------|-------------------------|
| `navigationStart`         | `run` 调用时间           |
| `lastFlowStart`           | 最后一个flow执行开始时间   |
| `lastFlowEnd`             | 最后一个flow执行结束时间   |
| `flowsStart`              | 第一个flow执行开始时间    |
| `flowsEnd`                | 第一个flow执行结束时间    |
| `flowStart_*`             | 具体flow执行开始时间      |
| `flowEnd_*`               | 具体flow执行结束时间      |

