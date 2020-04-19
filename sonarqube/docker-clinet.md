# Docker容器的代码审查客户端
> 项目根路径下添加两个文件

### docker-compose.yml
- SONAR_HOST_URL sonarqube的服务安装地址
- SONAR_TOKEN 代码审查的token

```
version: "3.3"
services:
  sonarqube_client:
    image: sonarsource/sonar-scanner-cli:4.3
    container_name: sonarqube_client
    volumes:
      - "$PWD:/usr/src"
    user: root
    environment:
      SONAR_HOST_URL: http://49.7.127.246:9000
      SONAR_TOKEN: e00d5ac6b4cbc9ea70382e76e09515edae2400b9

```

### sonar-project.properties

```
#projectKey是项目的唯一标识，不能出现重复，可随意起
sonar.projectKey=mill1
# this is the name displayed in the SonarQube UI，不能是中文
sonar.projectName=love
# 项目的版本号
sonar.projectVersion=0.1
# 项目的代码的编码格式
sonar.sourceEndcoding=UTF-8
# 项目的语言
sonar.language=java
# 项目的源代码目录
sonar.sources=src
# 项目的编译生成的class文件的所在目录
sonar.java.binaries=target/test-classes

```