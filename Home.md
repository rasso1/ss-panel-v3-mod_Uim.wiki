前端安装
NimaQu edited this page 17 days ago · 46 revisions

本Wiki参考于@zircon所写的安装魔改前端教程
安装面板程序
配置PHP( 宝塔用户 )

宝塔用户可能会在超过某一数量节点的时候出现 Undefined offset :0 in 你的网站路径 这个错误， 这个问题会导致后端无法进行连接，可以按照以下方法解决

在宝塔面板中找到php，点击设置

在禁用函数一栏找到 system proc_open proc_get_status 去除它

在性能调整中，把 PHP 运行模式设置为 静态

在配置修改中 按 Ctrl+F 搜索 display_errors = 改为 Off 后保存

img

web环境配置好后

cd /你的网站目录  例：cd /www/wwwroot/你的网站目录  
apt update
apt install git -y
git clone -b master https://github.com/NimaQu/ss-panel-v3-mod_Uim.git tmp && mv tmp/.git . && rm -rf tmp && git reset --hard
chown -R root:root *
chmod -R 755 *
chown -R www:www storage
php composer.phar install

移除防跨目录移除工具(lnmp用户)

该工具可以快速的移除防跨目录的限制

cd lnmp1.4/tools && ./remove_open_basedir_restriction.sh
开启scandir()函数(lnmp用户)

sed -i 's/,scandir//g' /usr/local/php/etc/php.ini
伪静态

location / {
  try_files $uri $uri/ /index.php$is_args$args;
  }

修改网站目录

/你的网站目录/public;

配置数据库

登陆数据库

mysql -u root -p                                       // 这里需要输入密码
mysql>CREATE DATABASE database_name;                   //新建数据库
mysql>use database_name;                               // 选择数据库
mysql>source /网站目录/sql/glzjin_all.sql;  // 导入.sql文件

配置 sspanel

cd /网站目录
cp config/.config.php.example config/.config.php
vi config/.config.php
lnmp restart

创建管理员并同步用户

php xcat createAdmin          //创建管理员
php xcat syncusers            //同步用户
php xcat initQQWry            //下载IP解析库
php xcat resetTraffic         //重置流量
php xcat initdownload         //下载ssr程式

设置定时任务

执行 crontab -e命令, 添加以下四条

30 22 * * * php /网站目录/xcat sendDiaryMail
0 0 * * * php -n /网站目录/xcat dailyjob
*/1 * * * * php /网站目录/xcat checkjob
*/1 * * * * php /网站目录/xcat syncnode

如果需要自动备份，可模仿以下两例，自行添加一条

例1：每20分钟备份1次（若间隔大于60分钟，看例2）：
*/20 * * * * php -n /网站目录/xcat backup

例2：每20小时备份1次（若间隔大于24小时，自行Google）：
0 */20 * * * php /path/to/your/cron.php

如果需要财务报表，可选添加以下三条

5 0 * * * php -n /网站目录/xcat sendFinanceMail_day
6 0 * * 0 php -n /网站目录/xcat sendFinanceMail_week
7 0 1 * * php -n /网站目录/xcat sendFinanceMail_month

如果需要检测被墙，添加以下一条

*/1 * * * * php -n /网站目录/xcat detectGFW

如果要用到radius，需要添加下面这三条

*/1 * * * * php /网站目录/xcat synclogin
*/1 * * * * php /网站目录/xcat syncvpn
*/1 * * * * php -n /网站目录/xcat syncnas

TG 群组 魔改修改版 频道: https://t.me/sspanel_Uim 询问Google能解决的问题、自己动手能操作试一试解决的问题，Wiki已说明问题，报 issue 没日志( php log / console ) ，一律warn，三次飞机票 提问前请先阅读提问的智慧

如果觉得我们做的不错，烦请多多支持,点我支持开发者
=========================================

SSPanel v3 mod 后端对接
NimaQu edited this page on 14 Aug · 5 revisions

本教程转载自 VINGA 的博客，已获作者授权

    市面上有很多一键部署sspanel v3 mod后端的脚本.但要么不太好使.要么有使用条件.而且安装时间也比较长.于是做了个docker.利用HyperApp即可一键解决

更新记录

    2018.07.27:修复了一个由sed导致的严重bug.目前已经修复.新镜像已经上传.为大家带来不便非常抱歉.已知bug会引发如下问题:
        NODE_ID>100时错乱
        MYSQL_PORT=33066时错乱
    2018.07.23:修改了dockerfile中默认变量的值并且更新了新的镜像.新的默认变量在下表中已经提供.也可以在我的 GitHub仓库 中查看
    2018.02.26: 移除了db分支 ,更新了镜像:增加了单端口限速补丁以及增强了镜像健壮性.
    2018.02.18:完全重构镜像.合并了latest和db分支.现在完全使用原版赵大魔改ssr后端的环境变量.具体设置看文章.注意!!!需要根据新版的环境变量进行修改!!不予向后兼容!!
    2017.12.29:重构镜像.对镜像进行了优化提升了性能.通过增加启动参数--restart=always来提升稳定性.请自行在options中增加.
    2017.12.18:压缩了镜像.
    2017.11.21:增加glzjinmod的链接方式

环境变量

NODE_ID=0                     
SPEEDTEST=6                   
CLOUDSAFE=0                   
AUTOEXEC=0                    
ANTISSATTACK=0                
MU_SUFFIX=zhaoj.in            
MU_REGEX=%5m%id.%suffix       
API_INTERFACE=modwebapi       
WEBAPI_URL=https://zhaoj.in   
WEBAPI_TOKEN=glzjin           
MYSQL_HOST=127.0.0.1          
MYSQL_PORT=3306               
MYSQL_USER=ss                 
MYSQL_PASS=ss                 
MYSQL_DB=shadowsocks          
REDIRECT=github.com           
FAST_OPEN=fals

普通配置:

安装 docker

docker version > /dev/null || curl -fsSL get.docker.com | bash
service docker restart

webapi 方式对接:

docker run -d --name=ssrmu -e NODE_ID=节点ID -e API_INTERFACE=modwebapi -e WEBAPI_URL=需要对接的地址 -e WEBAPI_TOKEN=前端设置的token --network=host --log-opt max-size=50m --log-opt max-file=3 --restart=always fanvinga/docker-ssrmu

数据库方式对接：

docker run -d --name=ssrmu -e NODE_ID=节点ID -e API_INTERFACE=glzjinmod -e MYSQL_HOST=MYSQL地址 -e MYSQL_USER=mysql用户名 -e MYSQL_DB=数据库名 -e MYSQL_PASS=数据库密码 --network=host --log-opt max-size=50m --log-opt max-file=3 --restart=always fanvinga/docker-ssrmu

这样就对接完成了，如果对接不成功，可以查看 log 进行排错（见下方 docker 常见命令）
使用 HyperApp 进行配置(仅 IOS)

    转到商店页面.找到Docker Image然后选择服务器并且保存进入配置界面
    请完全按照下图配置进行填写！

应用设置名称 	内容
Image 	fanvinga/docker-ssrmu
Options 	-e 环境变量名称=你需要的值 -e 环境变量名称=你需要的值 --network=host --restart=always
Command 	
Args 	

    保存并且进行安装.
    现在的ssrmu镜像完全复刻出userapiconfig.py和user-config.json文件里面的所有常见配置选项.只需要使用-e的映射方式.参考相关格式进行填写即可
    注意最后两个变量REDIRECT和FAST_OPEN是user-config.json里面的.如果不知道应该改成什么值.保持默认就行
    注意REDIRECT的可能形式为*:80#127.0.0.1:2333.直接填写 -e REDIRECT=*:80#127.0.0.1:2333即可

docker 常用命令

docker container ls
#查看所有正在运行的 docker 
docker logs -f dockername
#查看选定 docker 的 log
docker rm -f dockername
#删除指定 docker
docker system df
#查看容器使用的磁盘空间
docker system prune -a
#对 docker 进行全面垃圾回收

