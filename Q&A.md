- Q: 运行run complex.sh的时候无法运行
- A: 查看一下是否禁用了proc_open, complex.sh 中使用proc_open启动了一个web server， 如果禁用或不支持的化， 无法正常启动。

- Q:运行sh run.sh 的时候会下载一个zipkin的包
- A:示例中需要启动zipkin server， 需要通过这种方式将数据直观显示出来。
