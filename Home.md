## 使用问题记录以及应对办法
### 1、录制报错：Error: Unable to access jarfile xxx\tools.jar
**具体描述：** 本地启动是通过java -jar 方式拉起agent，如果用户jdk安装目录包含空格，这种方式会截断jdk目录导致找不到文件。例如下面用户安装目录
D:\Program Files\Java\jdk1.8\jdk1.8.0_192   Program Files目录就存在这个问题。

**解决办法：** 1、修改jdk安装路径，不要包括空格  2、使用git bash通过shell方式启动启动，具体参考用户手册