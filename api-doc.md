
## 
### 接口地址
**127.0.0.1:9000/admin/app-list**

### 请求参数
```
{
    "pageNum":1,
    "pageSize":10,
    "applicationName":"",
    "clientId":""
}
```

### 接口响应
```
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