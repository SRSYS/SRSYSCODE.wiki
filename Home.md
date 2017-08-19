## Bonjour！！！欢迎来到简易查分系统维基

### 当前开发环境：
*   Python 3.6.2
*   Django 1.11.4
*   Mysqlclient 1.3.10 
*   Pillow 4.2.1
*   环境变量配置：  
　　　C:\Users\asus\AppData\Local\Programs\Python\Python36-32\Scripts\;  
　　　C:\Users\asus\AppData\Local\Programs\Python\Python36-32\；  

* 用了一个很老的第三方验证码生成库 DjangoVerifyCode，修改了一下使之适应现在的最新 Pillow 、Python 版本，请解压仓库中的DjangoVerifyCode改-Py3.zip ,将解压后的文件夹放在 \Python\Python36-32\Lib\site-packages 中
### 启动服务：
* 点击 RunServer.bat 可启动服务。目前设置的发布端口为 8000,可在 RunServer.bat 中进行更改
* 本机启动服务后，浏览器输入：http://127.0.0.1:8000/ 进行查分访问
* 本机启动服务后，浏览器输入：http://127.0.0.1:8000/admin 进行后台访问
* 注意：配置服务端时，请将　\Lib\site-packages\django\contrib\admin\sites.py 中　AdminSite　类中的　site_title　、　site_title　和　site_header　设置为：   
 
　　　　site_title = ugettext_lazy(u'分数管理后台')   

　　　　site_header = ugettext_lazy(u'蓝天模考分数管理系统')   

　　　　index_title = ugettext_lazy(u'蓝天模考分数管理系统')　 　

　　　　否则后台管理页面显示会不正常
*
### 完成度（2017.8.19）：
* 查分功能
* 验证码功能
* 后台增删查改功能，简易的按分数排序以及后台用户管理
* 广告显示、增删功能
* 移植到 Py3 平台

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
    │      │  
    │      └─_notes
    │              result.html.mno
    │              
    └─网页页面开发模板　　　　　　     ＃与客户敲定的网页页面最后该长的样子
    │              
    └─DjangoVerifyCode改-Py2.zip　　  ＃修改过的第三方验证码生成库(Py2版本)
    │              
    └─DjangoVerifyCode改-Py3.zip　　  ＃修改过的第三方验证码生成库(Py3版本)  

```
