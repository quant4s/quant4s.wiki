# 安装说明

以windows 7 为例

1. 安装JDK1.8

    略过

2. 安装Maven

    略过

3. 安装zeromq

    略过

4. 安装、运行quant4s 服务器端

     下载源代码

    从http://github.com/quant4s/quant4s 下载源代码。

     进入到源代码目录

     用maven 编译、打包

    `mvn package`

    注意： 1 第一次运行MVN 命令，会从互联网下载需要的第三方jar 包，需要保持良好的网络环境。 2 `mvn package` 命令 会执行所有的单元测试， 如果觉得时间太长， 可以把单元测试代码删除以后在执行`mvn package`
