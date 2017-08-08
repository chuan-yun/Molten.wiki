# 怎样使用示例

## 原理

通过脚本启动了zipkin server, 将trace info 发送到zipkin server开启http collector (http://127.0.0.1:9411/api/v1/spans),  

当前Molten生成span信息完全符合zipkin格式， 因此能够通过zipkin server展示出来。

## 依赖

- 如果存在docker， docker pull docker.io/openzipkin/zipkin:last，如果zipkin server 没有启动， docker run -d -p 9411:9411 openzipkin/zipkin

- 不存在docker， 从zipkin源站获取zipkin.jar， 启动`java -jar zipkin.jar --logging.level.zipkin=DEBUG 2>&1 >/dev/null &`

- run.sh/complex.sh中运行php脚本，将生成的信息传递到zipkin server中。