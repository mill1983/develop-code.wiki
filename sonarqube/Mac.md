# Mac下使用sonar-scaner

### 下载和解压

```
# curl -O www.liuxiaoyi.com.cn/sonar-scanner-cli-4.2.0.1873-macosx.zip
# mv sonar-scanner-cli-4.2.0.1873-macosx.zip /usr/local
# unzip sonar-scanner-cli-4.2.0.1873-macosx.zip

```

### 修改配置文件

```
# ln -s /usr/local/sonar-scanner-4.2.0.1873-macosx/bin/sonar-scanner /usr/local/bin/sonar-scanner
# vim /usr/local/sonar-scanner-4.2.0.1873-macosx/conf/sonar-scanner.properties

```

> 添加server地址和token

```
#----- Default SonarQube server
sonar.host.url=http://sonar:9000
sonar.login=e00d5ac6b4cbc9ea70382e76e09515edae2400b9

#----- Default source code encoding
#sonar.sourceEncoding=UTF-8
```

> 最后配置hosts添加`sonar`的映射

### 代码审查

在项目根路径下添加`sonar-project.properties`项目配置文件. 然后只需要到项目跟路经下执行.

```
sonar-scanner 
```