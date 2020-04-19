## 浏览器打开项目主页
打开页面 `http://你的IP:10080/install`
## 填写配置信息
![](../gogs_install_images/1.jpg)

#### 主机名和端口需要进行修改，将影响到代码的clone地址
![](../gogs_install_images/2.jpg)

#### 可选配置禁止用户注册
![](../gogs_install_images/3.jpg)
## 使用仓库

创建仓库然后使用都没有什么特别要说明的。唯一就是免密登陆的问题,gogs不会自动生成公钥管理文件，而需要手动生成。步骤如下:

1. 打开管理面板

![](../gogs_install_images/4.jpg)


2. 生成`authorized_keys`文件

![](../gogs_install_images/5.jpg)


3. 用户设置-> SSH密钥

4. 测试免密登陆
```
ssh -T  git@你的IP -p10022
```

![](../gogs_install_images/6.jpg)