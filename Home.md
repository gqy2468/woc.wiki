WOC是rschome.com基于zend framework1.6框架所开发的一款开源简易站群管理系统。它允许进行网站管理、主机管理、域名管理、数据库管理、邮箱管理以及用户管理、角色管理、权限管理等一系列功能。目前版本为V1.2，新版本正在开发中，同时欢迎大家参与到开发中来！

升级说明：

* 1.1在1.0的基础上进行了代码规范并增加了配置数据缓存，以提高访问速度
* 注意：升级时要重新建立安装路径，此外在linux系统中安装时请注意设置cache目录的读写权限为0777
* 1.2在1.1的基础上增加了缓存管理，并且提供了smarty模板引擎支持
* 注意：升级时可以对1.1的文件进行覆盖，此外在linux系统中安装时请注意设置cache，app/design/cache，app/design/compile三个目录的读写权限为0777；系统默认使用smarty模板引擎；若要取消smarty，请修改配置文件app\etc\config.xml，将其中的smarty改为zend，并清空cache目录下的缓存文件

![](http://www.oschina.net/uploads/img/201102/10224608_rcWd.jpg)

![](http://www.oschina.net/uploads/img/201102/10224608_grLA.jpg)