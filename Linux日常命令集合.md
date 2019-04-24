1，解压文件：\n
filename.zip的解压:
unzip filename.zip

filename.tar.gz的解压:
tar -zxvf filename.tar.gz

2，目录下的所有文件中查找字符串
find .| xargs grep -ri "class"