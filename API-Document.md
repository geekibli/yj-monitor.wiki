
# 服务信息统计
统计cpu使用情况，磁盘使用情况，系统负载等信息  
https://echarts.apache.org/examples/zh/editor.html?c=line-smooth  

## 接口地址

**POST localhost:9000/admin/server/polyline**

## 请求参数


| 参数 | 类型 | 选项 |
| ---- | ---- | ---- |
| fromDate | date |  默认14天前 |
| toDate | date | 默认当前时间 |
| clientId | string | 必填 |

## 接口响应
```json
{
	"code": 200,
	"data": {
		"createTime": [
			"2022-01-28T06:52:12.000+00:00",
			"2022-01-28T06:52:42.000+00:00",
			"2022-01-28T06:53:12.000+00:00",
			"2022-01-28T06:53:42.000+00:00",
			"2022-01-28T06:54:12.000+00:00",
			"2022-01-28T06:54:42.000+00:00"
		],
		"totalDisk": [
			250685575168,
			250685575168,
			250685575168,
			250685575168,
			250685575168,
			250685575168
		],
		"freeDisk": [
			17145937920,
			17145229312,
			17145163776,
			17144111104,
			17144078336,
			17143042048
		],
		"systemLoadAverage": [
			4.36376953,
			3.16796875,
			3.73486328,
			3.24414062,
			3.66699219,
			3.38085938
		],
		"cpuTotal": [
			0,
			0,
			0,
			0,
			0,
			0
		],
		"cpuSys": [
			6.19,
			5.85,
			6.45,
			5.99,
			3.87,
			7.1
		],
		"cpuUser": [
			13.37,
			9.59,
			8.31,
			9.11,
			6.23,
			7.72
		],
		"cpuFree": [
			80.45,
			84.56,
			85.24,
			84.89,
			89.9,
			85.18
		],
		"cpuWait": [
			0,
			0,
			0,
			0,
			0,
			0
		]
	}
}
```

# 线程信息统计曲线  
https://echarts.apache.org/examples/zh/editor.html?c=line-smooth  
## 接口地址

**POST localhost:9000/admin/thread/polyline**  


## 请求参数

| 参数 | 类型 | 选项 |
| ---- | ---- | ---- |
| fromDate | date |  默认14天前 |
| toDate | date | 默认当前时间 |
| clientId | string | 必填 |

## 接口响应

```json
{
  "code": 200,
  "data": {
    "createTime": [
      "2022-01-25T10:22:32.000+00:00",
      "2022-01-25T10:23:05.000+00:00",
      "2022-01-28T06:54:41.000+00:00"
    ],
    "totalStartThreadCount": [
      101,
      173,
      376
    ],
    "threadCount": [
      21,
      26,
      39
    ],
    "peakCount": [
      21,
      27,
      40
    ],
    "daemonCount": [
      16,
      21,
      24
    ]
  }
}
```


# 应用列表

## 接口地址
**POST 127.0.0.1:9000/admin/app-list**

## 请求参数
```json
{
    "pageNum":1,
    "pageSize":10,
    "applicationName":"",
    "clientId":""
}
```

## 接口响应
```json
{
	"code": 200,
	"data": {
		"applicationList": [
			{
				"id": 1,
				"clientId": "yjmonitorcore001",
				"clientAddress": "",
				"applicationName": "ds-monitor-core",
				"systemType": "Mac OS X",
				"loadTimes": 3,
				"createTime": "2022-01-25T10:21:58.000+00:00",
				"updateTime": "2022-01-25T10:38:23.000+00:00",
				"online": false
			},
			{
				"id": 2,
				"clientId": "yjmonitorcore002",
				"clientAddress": "/127.0.0.1:65312",
				"applicationName": "ds-monitor-core",
				"systemType": "Mac OS X",
				"loadTimes": 8,
				"createTime": "2022-01-25T10:39:59.000+00:00",
				"updateTime": "2022-01-25T11:24:22.000+00:00",
				"online": true
			}
		],
		"total": 2,
		"page": 1
	}
}
```



# 服务器列表
## 接口地址
**`GET 127.0.0.1:9000/admin/server/list`**

## 请求参数

// TODO V1: 暂时可以获取服务器列表信息 

## 接口响应

```json
{
	"code": 200,
	"data": [
		{
			"serverType": "Mac OS X",
			"availableProcessors": 8,
			"arch": "x86_64",
			"systemLoadAverage": "2.87548828125",
			"userName": "gaolei",
			"userCountry": "CN",
			"sunManagementCompile": "HotSpot 64-Bit Tiered Compilers",
			"jvmName": "Java HotSpot(TM) 64-Bit Server VM",
			"jvmInfo": "mixed mode",
			"diskTotal": "233.47 GB",
			"diskFree": "16.14 GB",
			"diskThreshold": "10.00 MB",
			"systemCpuUsage": "0.1286031042128603",
			"serverHost": "192.168.50.154"
		}
	]
}
```

# 异常日志列表

## 接口地址
**POST localhost:9000/admin/exception/pageList**


## 请求参数

|  参数   | 类型  | 选项 |
|  ----  | ----  | ---- |
| pageNum  | int |  必填 |
| pageSize  | int | 必填 |
| className | string | 非必填 |
| method | string | 非必填 |



## 接口响应
```json
{
	"data": {
		"logList": [
			{
				"id": 1,
				"traceId": "",
				"clientId": "",
				"clientAddress": "",
				"message": "502:Bad gateway",
				"className": "com.yj.monitor.admin.controller.TestController",
				"methodName": "test",
				"stackTrace": "[{\"className\":\"com.yj.monitor.admin.controller.TestController\",\"fileName\":\"TestController.java\",\"lineNumber\":24,\"methodName\":\"test\",\"nativeMethod\":false},{\"className\":\"sun.reflect.NativeMethodAccessorImpl\",\"fileName\":\"NativeMethodAccessorImpl.java\",\"lineNumber\":-2,\"methodName\":\"invoke0\",\"nativeMethod\":true},{\"className\":\"sun.reflect.NativeMethodAccessorImpl\",\"fileName\":\"NativeMethodAccessorImpl.java\",\"lineNumber\":62,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"sun.reflect.DelegatingMethodAccessorImpl\",\"fileName\":\"DelegatingMethodAccessorImpl.java\",\"lineNumber\":43,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"java.lang.reflect.Method\",\"fileName\":\"Method.java\",\"lineNumber\":498,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"org.springframework.web.method.support.InvocableHandlerMethod\",\"fileName\":\"InvocableHandlerMethod.java\",\"lineNumber\":205,\"methodName\":\"doInvoke\",\"nativeMethod\":false},{\"className\":\"org.springframework.web.method.support.InvocableHan",
				"createTime": "2022-01-29T06:16:22.000+00:00",
				"updateTime": "2022-01-29T06:16:22.000+00:00",
				"isDeleted": 0
			},
			{
				"id": 2,
				"traceId": "",
				"clientId": "",
				"clientAddress": "",
				"message": "502:Bad gateway",
				"className": "com.yj.monitor.admin.controller.TestController",
				"methodName": "test",
				"stackTrace": "[{\"className\":\"com.yj.monitor.admin.controller.TestController\",\"fileName\":\"TestController.java\",\"lineNumber\":24,\"methodName\":\"test\",\"nativeMethod\":false},{\"className\":\"sun.reflect.NativeMethodAccessorImpl\",\"fileName\":\"NativeMethodAccessorImpl.java\",\"lineNumber\":-2,\"methodName\":\"invoke0\",\"nativeMethod\":true},{\"className\":\"sun.reflect.NativeMethodAccessorImpl\",\"fileName\":\"NativeMethodAccessorImpl.java\",\"lineNumber\":62,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"sun.reflect.DelegatingMethodAccessorImpl\",\"fileName\":\"DelegatingMethodAccessorImpl.java\",\"lineNumber\":43,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"java.lang.reflect.Method\",\"fileName\":\"Method.java\",\"lineNumber\":498,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"org.springframework.web.method.support.InvocableHandlerMethod\",\"fileName\":\"InvocableHandlerMethod.java\",\"lineNumber\":205,\"methodName\":\"doInvoke\",\"nativeMethod\":false},{\"className\":\"org.springframework.web.method.support.InvocableHan",
				"createTime": "2022-01-29T06:16:34.000+00:00",
				"updateTime": "2022-01-29T06:16:34.000+00:00",
				"isDeleted": 0
			},
			{
				"id": 3,
				"traceId": "",
				"clientId": "",
				"clientAddress": "",
				"message": "502:Bad gateway",
				"className": "com.yj.monitor.admin.controller.TestController",
				"methodName": "test",
				"stackTrace": "[{\"className\":\"com.yj.monitor.admin.controller.TestController\",\"fileName\":\"TestController.java\",\"lineNumber\":24,\"methodName\":\"test\",\"nativeMethod\":false},{\"className\":\"sun.reflect.NativeMethodAccessorImpl\",\"fileName\":\"NativeMethodAccessorImpl.java\",\"lineNumber\":-2,\"methodName\":\"invoke0\",\"nativeMethod\":true},{\"className\":\"sun.reflect.NativeMethodAccessorImpl\",\"fileName\":\"NativeMethodAccessorImpl.java\",\"lineNumber\":62,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"sun.reflect.DelegatingMethodAccessorImpl\",\"fileName\":\"DelegatingMethodAccessorImpl.java\",\"lineNumber\":43,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"java.lang.reflect.Method\",\"fileName\":\"Method.java\",\"lineNumber\":498,\"methodName\":\"invoke\",\"nativeMethod\":false},{\"className\":\"org.springframework.web.method.support.InvocableHandlerMethod\",\"fileName\":\"InvocableHandlerMethod.java\",\"lineNumber\":205,\"methodName\":\"doInvoke\",\"nativeMethod\":false},{\"className\":\"org.springframework.web.method.support.InvocableHan",
				"createTime": "2022-01-29T06:16:40.000+00:00",
				"updateTime": "2022-01-29T06:16:40.000+00:00",
				"isDeleted": 0
			}
		],
		"page": 1,
		"total": 3
	}
}
```








