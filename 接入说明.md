Welcome to the IosProject-Import-Flutter wiki!

可以参考众多博客：
https://www.jianshu.com/p/5f4aaa72d509?utm_campaign=maleskine&utm_content=note&utm_medium=seo_notes&utm_source=recommendation

https://blog.csdn.net/weixin_33788244/article/details/86944834

https://www.ctolib.com/jiisd-YHFlutterAdapter.html 【号称三行代码接入flutter】

https://www.jianshu.com/p/10237bf13789  【此博文最新】

因为flutter会不定期更新，最好以其官方文档为主：https://github.com/flutter/flutter/wiki/Add-Flutter-to-existing-apps#ios

基本就这几个步骤：
1. 需要在现有ios工程目录（假设为ios_demo）的同级新建一个flutter_module目录(也即创建一个flutter的module项目)
2. 在ios_demo工程里新建三个xcodeconfig文件，Debug.xcodeconfig  Release.xcodeconfig  Flutter.xcodeconfig并按教程填好内容
3. ![]( https://upload-images.jianshu.io/upload_images/790890-375e72faba470ec9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/982)
4. 设置 Flutter 的脚本
   ![](https://upload-images.jianshu.io/upload_images/790890-b7926ea2a3e13ad4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000)
5. 修改Flutter脚本 [我主要遇到的坑就是这个Flutter脚本]
   默认自己的Xcode Run Script编译好的framework并不在项目中，而在你创建flutter module文件夹下。
代码中有判断，进行生成的目录，需要注释代码让其生成在当前项目目录。
终端执行命令

open $FLUTTER_ROOT/packages/flutter_tools/bin/xcode_backend.sh

注释代码
![](https://upload-images.jianshu.io/upload_images/790890-802829018ee61de6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/437)
