打开命令行，执行以下操作

mkdir bin
cd bin
touch capture.txt
open capture.txt
 
 

输入一下内容：

#! /usr/local/bin/python3
import os, sys
import datetime
file, start, end, target = sys.argv[1:]
h0, m0, s0 = [int(i) for i in start.split(":")]
h1, m1, s1 = [int(i) for i in end.split(":")]
t0 = datetime.datetime(2016, 1, 1, h0, m0, s0)
t1 = datetime.datetime(2016, 1, 1, h1, m1, s1)
delta = str(t1 - t0)
c = "ffmpeg -i {} -ss {} -t {} -acodec copy -vcodec copy {}"
os.system(c.format(file, start, delta, target))
保存文本 ，command + s

继续在命令行里执行以下命令

chmod 775 ~/bin/capture.txt
下面截取视频：

./capture.txt 你要截取的视频的路径 00:00:00 00:10:00 保存的截取后的视频的路径+文件名



 1023  mkdir bin
 1024  cd bin
 1025  touch capture.txt
 1026  open capture.txt
 1027  cd ..
 1028  chmod 775 bin/capture.txt
 1029  cd bin
 1031  ./capture.txt /Users/instar/Downloads/002.mp4 00:49:10 00:51:00 ./test.mp4
 1032  python
 1033  /usr/bin/python
 1034  open capture.txt
#! /usr/bin/python
import os, sys
import datetime
file, start, end, target = sys.argv[1:]
h0, m0, s0 = [int(i) for i in start.split(":")]
h1, m1, s1 = [int(i) for i in end.split(":")]
t0 = datetime.datetime(2016, 1, 1, h0, m0, s0)
t1 = datetime.datetime(2016, 1, 1, h1, m1, s1)
delta = str(t1 - t0)
c = "ffmpeg -i {} -ss {} -t {} -acodec copy -vcodec copy {}"
os.system(c.format(file, start, delta, target))


 1035  ./capture.txt /Users/instar/Downloads/002.mp4 00:49:10 00:51:00 ./test.mp4
 1036  brew install ffmpeg
 1037  ./capture.txt /Users/instar/Downloads/002.mp4 00:49:10 00:51:00 ./test.mp4
 1038  ls
