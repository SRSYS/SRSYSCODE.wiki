## Bonjour！！！欢迎来到简易查分系统维基

### 当前开发环境：
*   Python 2.7.13
*   Django 1.11.1
*   Mysqlclient 1.3.10 
*   环境变量配置：  
　　　C:\Python27;  
　　　C:\Python27\Lib\site-packages\;  
　　　C:\Python27\Scripts;  
　　　C:\Python27\Lib\site-packages\Django-1.11.1-py2.7.egg\EGG-INFO\scripts;

### 启动服务：
* 点击 RunServer.bat 可启动服务。目前设置的发布端口为 8000,可在 RunServer.bat 中进行更改
* 浏览器输入：http://127.0.0.1:8000/ 进行访问
* 浏览器输入：http://127.0.0.1:8000/admin 可进行后台访问（后台测试用账号密码请问开发者索取）

### 如何测试
　　 目前数据库中已经有三条记录，可用于测试
>#### 　　 记录一：
> 　　　　考生姓名：钟晓斌   

> 　　　　准考证号：1234567890   


>#### 　　 记录二：
> 　　　　考生姓名：迪迦   

> 　　　　准考证号：1111111111


>#### 　　 记录三：
> 　　　　考生姓名：大疆   

> 　　　　准考证号：9876543210
### 仓库文件关系说明
　　　＊仅说明重要文件
```

 SRSYSCODE
    │  Readme.txt　　　　　　　　＃包含配置方法及文件说明
    │  
    ├─SRSYS　　　　　　　　　　 　＃Django工程文件夹
    │  │  db.sqlite3
    │  │  manage.py
    │  │  RunServer.bat　　　　　＃启动服务
    │  │  
    │  ├─Database
    │  │      Score_Graph.db　　＃数据库文件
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
    │  │      
    │  └─templates　　　　　　　＃模板存放处
    │      │  index.html　　　　＃首页模板
    │      │  result.html　　　＃结果页模板
    │      │  
    │      └─_notes
    │              result.html.mno
    │              
    └─网页页面开发模板　　　　　　＃与客户敲定的网页页面最后该长的样子
```