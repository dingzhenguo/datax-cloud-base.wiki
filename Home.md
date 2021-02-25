Welcome to the datax-cloud-base wiki!
部署环境centos7
安装mysql5.8数据库可参考
mysql5.8安装
redis
可参考redis5.x安装
mysql中创建data_cloud_base和data_cloud_quartz数据库
导入dbs下的data_cloud_base.sql和data_cloud_quartz.sql数据库文件
修改datax-config/resources/config下datax-auth-dev.yml、datax-service-codegen-dev.yml、datax-service-email-dev.yml、datax-service-file-dev.yml、datax-service-quartz-dev.yml、datax-service-system-dev.yml配置文件中redis和mysql用户名和密码部分


依次启动datax-eureka、datax-config、datax-gateway、datax-auth、system-service、quartz-service下的服务


启动前端，进入datax-ui目录下，输入命令npm run serve
前端启动端口可修改vue.config.js中

默认用户名密码：admin/123456