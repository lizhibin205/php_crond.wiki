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
        "pid": 12115,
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
{"code":200,"msg":"done","data":{"code":1,"msg":"signal USR2 sent!"}}
```

+ 关闭php_crond


接口地址：http://yourhost/?c=opt&a=shutdown

请求方式：GET

接口返回：

```javascript
{"code":200,"msg":"done","data":{"code":1,"msg":"signal USR1 sent!"}}
```

+ 新增任务接口

接口地址：http://yourhost/?c=opt&a=add

请求方式：GET

接口参数：

task_name，添加的任务名称

daemon，程序的执行时间配置

filename，执行程序路径

params，程序参数

single，是否单任务，是为1，否则为0

standard_ouput，标准输出路径

error_output，错误输出路径

接口返回：
```javascript
{"code":200,"msg":"done","data":{"code":1,"msg":"add task[api_process] success!"}}
```

+ 删除任务接口

接口地址：http://yourhost/?c=opt&a=remove

请求方式：GET

接口参数：
task_name，要删除的任务名称

接口返回：
```javascript
{"code":200,"msg":"done","data":{"code":1,"msg":"remove task[api_process] success!"}}
```
