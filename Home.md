## Bonjour！！！欢迎来到简易查分系统维基

### 当前开发环境：
*   Python 3.6.2
*   Django 1.11.4
*   Mysqlclient 1.3.10 
*   Pillow 4.2.1
*   环境变量配置：  
　　　C:\Users\asus\AppData\Local\Programs\Python\Python36-32\Scripts\;  
　　　C:\Users\asus\AppData\Local\Programs\Python\Python36-32\；  

### 启动服务：
* 点击 RunServer.bat 可启动服务。目前设置的发布端口为 8000,可在 RunServer.bat 中进行更改
* 本机启动服务后，浏览器输入：http://127.0.0.1:8000/ 进行查分访问
* 本机启动服务后，浏览器输入：http://127.0.0.1:8000/admin 进行后台访问

### 完成度（2017.9.23）：
* 查分功能
* 验证码功能
* 后台增删查改功能，简易的按分数排序以及后台用户管理
* 广告显示、增删功能
* 移植到 Py3 平台
* 融入 DjangoVerifyCode 模块到工程
* 按照老司机的代码进行部分修改以及融入 base_site.html，网页改用utf-8
* Fix 了安卓显示不正常，输入法平推的 BUG
* 按照微信官方基础样式库美化了一下页面
* 增加判空处理功能
### 如何测试
　　 目前数据库中已经有三条记录，可用于测试，如需进行后台测试，请向开发者拿后台测试用账号密码
>#### 　　 记录一：
> 　　　　考生姓名：钟晓斌   

> 　　　　准考证号：1234567890   


>#### 　　 记录二：
> 　　　　考生姓名：迪迦   

> 　　　　准考证号：1111111111


>#### 　　 记录三：
> 　　　　考生姓名：大疆   

> 　　　　准考证号：9785482076
　　
### 仓库文件关系说明
　　　＊仅说明重要文件
```
SRSYSCODE
    │  Readme.txt　　　　　　　　＃包含配置方法及文件说明
    │
    ├─SRSYS　　　　　　　　　　　　＃Django工程文件夹
    │  │  manage.py
    │  │  RunServer.bat　　　　　＃启动服务
    │  │  Updatedata.bat　　　　　＃更新表结构
    │  │
    │  ├─DjangoVerifyCode       ＃验证码模块
    │  │
    │  ├─Mysqldb　　　　　　　　　＃Mysql数据库APP
    │  │  │  admin.py　　　　　　＃模型注册及后台页面设置
    │  │  │  admin.pyc
    │  │  │  apps.py
    │  │  │  models.py　　　　　　＃模型定义
    │  │  │  models.pyc
    │  │  │  tests.py
    │  │  │  views.py
    │  │  │  __init__.py
    │  │  │  __init__.pyc
    │  │  │
    │  │  └─migrations
    │  │          0001_initial.py
    │  │          0001_initial.pyc
    │  │          __init__.py
    │  │          __init__.pyc
    │  │
    │  ├─SRSYS
    │  │      index.py　　　　　＃首页请求处理
    │  │      login.py　　　　　＃登陆请求处理（查询数据库及跳到结果页）
    │  │      login.pyc
    │  │      settings.py
    │  │      settings.pyc
    │  │      urls.py
    │  │      urls.pyc
    │  │      view.py
    │  │      view.pyc
    │  │      wsgi.py
    │  │      wsgi.pyc
    │  │      __init__.py
    │  │      __init__.pyc
    │  │      Upload\advert   #广告上传文件夹
    │  │
    │  │
    │  └─templates　　　　　　　＃模板存放处
    │      │  index.html　　　　＃首页模板
    │      │  result.html　　　＃结果页模板
    │      │  admin            #自定义 Django 后台外观
    │      │  
    │      └─_notes
    │              result.html.mno
    │              
    └─网页页面开发模板　　　　　　      ＃与客户敲定的网页页面最后该长的样子              
    │              
    └─DjangoVerifyCode改-Py2.zip　　 ＃修改过的第三方验证码生成库(Py2版本)
    │              
    └─DjangoVerifyCode改-Py3.zip　　  ＃修改过的第三方验证码生成库(Py3版本)  

```
