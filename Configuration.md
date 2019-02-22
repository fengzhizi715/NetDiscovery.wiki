在 resources 文件夹下，可以通过配置 application.yaml 或 application.properties 文件，来配置爬虫。

## yaml

```
spider:
  config:
    autoProxy: false
    initialDelay: 0
    maxRetries: 3
    retryDelayMillis: 1000
    useConsolePipeline: true

  queue:
    # default、disruptor
    type: default

  downloader:
    # vertx、urlConnection、file
    type: vertx
    vertx:
      options:
        keepAlive: true
        reuseAddress: true
        followRedirects: true
        connectTimeout: 10000
        idleTimeout: 10
        maxWaitQueueSize: 10
```

## properties

```
spider.config.autoProxy=false
spider.config.initialDelay=0
spider.config.maxRetries=3
spider.config.retryDelayMillis=1000
spider.config.useConsolePipeline=true

spider.queue.type=default
```