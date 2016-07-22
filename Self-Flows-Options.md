## Flow:confighandler

### clientOptions

`confighandler`：设置client自定义的方法

```
// example
clientName: {
	confighandler: {
		methodName: function(query, body, callback, runOptions)
		{
			... do something ...
			callback();
		}
	}
}
```


## Flow:httpproxy


### clientOptions

`httpproxy`
`httpproxyHeaders`
`httpproxyTimeout`
`httpproxyProxy`
`httpproxyErrorNext`
`httpproxyKey`
`httpproxyKeyRemain`

### runOptions

`timeout`




## Flow:localfile

### linkerOptions

`localfileDir`

### clientOptions

`localfile`




## Flow:logger


### clientOptions

`logger`




## Flow:pkghandler

### linkerOptions

`pkghandlerDir`

### clientOptions

`pkghandler`
