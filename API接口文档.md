# API接口文档

+ 任务列表查询接口

接口地址：http://yourhost/?c=status

请求方式：GET

接口返回：

```javascript
{
    "code": 200,
    "msg": "done",
    "data": {
        "pid_file": "12115",
        "task_list": {
            "process_a": {
                "daemon": "*/3 * * * * *",
                "filename": "/usr/local/php_5.6.23/bin/php",
                "params": [
                    "/www/php_crond/examples"
                ],
                "single": true,
                "standard_ouput": "/www/php_crond/logs/a.log",
                "error_output": "/www/php_crond/logs/a.log"
            }
        }
    }
}
```
+ 重新加载任务列表

接口地址：http://yourhost/?c=opt&a=reload

请求方式：GET

接口返回：

```javascript
{"code":200,"msg":"done","data":{"msg":"signal USR2 sent!"}}
```

+ 关闭php_crond


接口地址：http://yourhost/?c=opt&a=shutdown

请求方式：GET

接口返回：

```javascript
{"code":200,"msg":"done","data":{"msg":"signal USR1 sent!"}}
```

+ 新增任务接口

接口地址：http://yourhost/?c=opt&a=add

请求方式：GET

接口返回：
```javascript
{"code":200,"msg":"done","data":{"code":1,"msg":"add task[api_process] success!"}}
```

+ 删除任务接口

接口地址：http://yourhost/?c=opt&a=remove

请求方式：GET

接口返回：
```javascript
{"code":200,"msg":"done","data":null}
```
