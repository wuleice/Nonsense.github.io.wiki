1，解压文件：

filename.zip的解压:
unzip filename.zip

filename.tar.gz的解压:
tar -zxvf filename.tar.gz

filename.tar.bz2的解压
tar -jxvf filename.tar.bz2

2，目录下的所有文件中查找字符串：

find .| xargs grep -ri "class"

3，从远处复制文件到本地目录：

$scp root@10.6.159.147:/opt/soft/demo.tar /opt/soft/

4，从远处复制到本地：

$scp -r root@10.6.159.147:/opt/soft/test /opt/soft/

5，上传本地文件到远程机器指定目录：

$scp /opt/soft/demo.tar root@10.6.159.147:/opt/soft/scptest

6，上传本地目录到远程机器指定目录：

$scp -r /opt/soft/test root@10.6.159.147:/opt/soft/scptest