Welcome to the tuntox wiki!


On Debian linux
https://github.com/irungentoo/toxcore/blob/master/INSTALL.md
apt-get install build-essential libtool autotools-dev automake checkinstall check git yasm
whereis libsodium
如果没有的话，参照教材安装libsodium

编译toxcore
git clone git://github.com/irungentoo/toxcore.git
cd toxcore
autoreconf -i
./configure
make
make install


apt-get install cscope
编译tuntox
git clone https://github.com/gjedeer/tuntox.git
cd tuntox
make
默认为静态编译，不支持域名连接


作为服务器端运行：
./tuntox
运行此程序后，提示信息：
2015-08-25 09:29:08: [INFO]     Tuntox built from git commit 83790e5faf3de5ddb447e29ebe3490bdc30b1624
2015-08-25 09:29:08: [WARNING]  File not found (/etc/tuntox/tox_save)
2015-08-25 09:29:08: [WARNING]  Could not open save file
2015-08-25 09:29:08: [WARNING]  Could not open save file
2015-08-25 09:29:08: [WARNING]  Shared secret authentication is not used - skilled attackers may connect to your tuntox server
2015-08-25 09:29:08: [INFO]     Using Tox ID: CDF53C094D00B194CB0890AB92E277374C566F5713EDA71213C1B7C5AEE83A244929CF1A921B
2015-08-25 09:29:17: [INFO]     Connection status changed: An UDP connection has been established

./tuntox -C /path/to/the/config/directory/
添加到/etc/init.d/rc.local作为开机启动的命令：
/path/to/tuntox &

作为客户端运行：
./tuntox -i <ToxID> -L 2222:127.0.0.1:22
把127.0.0.1修改为远程服务器IP地址

ssh -p 2222 myuser@localhost
现在你运行本地2222端口就是运行远程服务器的22端口

./tuntox -s
工作在安全模式加上 -s 参数

-L A:B:C
转发B机器上的C端口，到localhost的A端口


apt-get install socat

服务器端运行：
socat -d -d 'TCP-LISTEN:9876' 'TUN:10.20.30.41/24,up'


客户端运行：
socat -d -d TUN:10.20.30.40/24,up 'SYSTEM:./tuntox -P 127.0.0.1@9876 -i 86e70ffe9f835b12667d296f2df9c307ba1aff06'


mkdir /etc/tuntox
chmod 777 /etc/tuntox




on archlinux GUI
pacman -S libsodium
pacman -S toxcore

编译toxcore，pacman -S toxcore并不行
git clone git://github.com/irungentoo/toxcore.git
cd toxcore
autoreconf -i
./configure
make
make install


pacman -S base-devel
pacman -S cscope
pacman -S librtfcomp
http://sourceforge.net/projects/synce/
http://slackbuilds.org/slackbuilds/12.2/libraries/librtfcomp.tar.gz
http://slackbuilds.org/repository/12.2/libraries/librtfcomp/
wget http://downloads.sourceforge.net/synce/librtfcomp-1.1.tar.gz
tar xf librtfcomp-1.1.tar.gz
cd librtfcomp-1.1
./configure
make
make install

编译tuntox
git clone https://github.com/gjedeer/tuntox.git
cd tuntox
make
默认为静态编译，不支持域名连接


https://github.com/gjedeer/tuntox/releases
https://github.com/gjedeer/tuntox/releases/download/0.0.4/tuntox-x86
wget https://github.com/gjedeer/tuntox/releases/download/0.0.4/tuntox-x64
chmod +x tuntox-x64

作为客户端运行：
./tuntox-x64 -i <ToxID> -L 2222:127.0.0.1:22
把127.0.0.1修改为远程服务器IP地址


pacman -S socat

作为客户端运行：
socat -d -d TUN:10.20.30.40/24,up 'SYSTEM:./tuntox-x64 -P 127.0.0.1@9876 -i 86e70ffe9f835b12667d296f2df9c307ba1aff06'
把127.0.0.1修改为远程服务器IP地址，tox id 修改为远程服务器上显示的



Full madness mode: tunnelling VPN over SSH over Tox

socat -d -d TUN:10.20.30.40/24,up 'SYSTEM:ssh root@localhost -o ProxyCommand=\"./tuntox -P "127.0.0.1:22" -d -i 86e70ffe9f835b12667d296f2df9c307ba1aff06\" socat -d -d  - "TUN:10.20.30.41/24,up"'



pacman -S yaourt
yaourt -S utox-git
or
yaourt -S qtox-git
/home/XXX/.config/tox_save.tox

远程转发
ssh -L 9090:remote-secret.com:8080 my-remote-host.com
此时访问本地的9090端口就相当于用远程服务器my-remote-host.com访问remote-secret.com:8080。 
如果写成-L 9090:localhost:8080，就是把远程服务器的8080端口映射到本地的9090端口了
默认情况下，本地转发的端口只能在本机上访问，要想允许外部访问，请添加-g选项。

本地转发
ssh -R 9090:local-secret.com:8080 my-remote-host.com
访问my-remote-host.com:9090就等同于用本机访问local-secret.com:8080。

类似本地转发，远程转发的端口默认也只能在远程服务器本机上访问，要想允许外部访问，可改写为-R *:9090:local-secrent.com:8080，并确保在服务器的sshd_config中打开了GatewayPorts选项。

动态转发动态地将各种数据转发到远程端口。实际上相当于在本地电脑的指定端口开了一个SOCKS代理。如： 
ssh -D 9090 my-remote-host.com
本地的9090端口就是一个SOCKS代理了。 

可以修改/etc/ssh/sshd_config配置文件

ssh -qTfnN -D 命令参数
-q Quiet mode. 安静模式，忽略一切对话和错误提示。
-T Disable pseudo-tty allocation. 不占用 shell 了。
-f Requests ssh to go to background just before command execution. 后台运行，并推荐加上 -n 参数。
-n Redirects stdin from /dev/null (actually, prevents reading from stdin). -f 推荐的，不加这条参数应该也行。
-N Do not execute a remote command. 不执行远程命令，专为端口转发度身打造。