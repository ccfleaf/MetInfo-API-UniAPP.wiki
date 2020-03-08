本项目的服务端是米拓的企业建站系统，在没改动系统原有代码上，把API独立出来给前端使用。

代码下载：https://github.com/ccfleaf/MetInfo-API-UniAPP

直接把项目中MetInfo-Api的内容复制到你的MetInfo建站根目录下
|--api  //接口目录
|----class //前端各页面的接口文件
|----index.php //判断并加载页面接口
|--app //应用目录
|----custform //“自定义表单”插件
|----system/include/class/api.php //API父类，接口目录下各页面的接口继承该类 

登录MetInfo后台，在浏览器中输入 http://xxxx/admin/#/app/custform/?c=install&a=dosql 添加一个“自定义表单”插件，并生成“联系公司”所需要的字段，提供给如下前端页面中“公司”相关信息API的使用。
![](http://www.joymo.cc/uploadfile/2020/0302/20200302123037580.png)