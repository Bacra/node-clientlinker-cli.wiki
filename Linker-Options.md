## Linker Options

| Options                 | Description                             |
|-------------------------|-----------------------------------------|
| `flows`                 | 启用这些系统组件，同时作为`clientDefaultOptions.flows`默认值 |
| `clients`               | 注册独立的clients配置                     |
| `customFlows`           | 自定义flows流程                          |
| `clientDefaultOptions`  | client的默认配置                         |


## clientDefaultOptions

linker 自带处理的client默认配置

| Options            | Description                   | Default |
|--------------------|-------------------------------|---------|
| `debug`            | debug模式                      | false   |
| `retry`            | 接口失败重试次数                | null    |
| `anyToError`       | 将所有错误信息转化为Error对象    | false   |
| `exportErrorInfo`  | 输出更多错误信息，例如fromClient | false  |

[点击查看](https://github.com/Bacra/node-clientlinker/wiki/Self-Flows-Options) 更多自带flow的默认配置
