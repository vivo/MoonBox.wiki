## 使用问题记录以及应对办法
### 1、windos电脑点击录制报错：Error: Unable to access jarfile Files\Java\jdk1.8\jdk1.8.0_192\lib\tools.jar
具体描述：本地启动是通过java -jar 方式拉起agent，如果用户jdk安装目录包含空格，这种方式会截断jdk目录导致找不到文件。