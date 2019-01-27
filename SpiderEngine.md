SpiderEngine 可以管理引擎中的爬虫，包括爬虫的生命周期。
![](https://github.com/fengzhizi715/NetDiscovery/blob/master/images/SpiderEngine.png)

还可以对当前服务器的CPU和内存进行实时监控
![](https://github.com/fengzhizi715/NetDiscovery/blob/master/images/metrics_dashboard.png)


### 2.1 获取某个爬虫的状态
http://localhost:{port}/netdiscovery/spider/{spiderName}

类型：GET

### 2.2 获取SpiderEngine中所有爬虫的状态
http://localhost:{port}/netdiscovery/spiders/

类型：GET

### 2.3 修改某个爬虫的状态
http://localhost:{port}/netdiscovery/spider/{spiderName}/status

类型：POST

参数说明：

```java
{
    "status":2   //让爬虫暂停
}
```

|status       | 作用        |
|:-------------|:-------------|
|2|让爬虫暂停|
|3|让爬虫从暂停中恢复|
|4|让爬虫停止|
