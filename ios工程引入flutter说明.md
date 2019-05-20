Welcome to the IosProject-Import-Flutter wiki!

可以参考众多博客：
https://www.jianshu.com/p/5f4aaa72d509?utm_campaign=maleskine&utm_content=note&utm_medium=seo_notes&utm_source=recommendation

https://blog.csdn.net/weixin_33788244/article/details/86944834

https://www.jianshu.com/p/10237bf13789  【此博文最新】

基本就这几个步骤：
1. 需要在现有ios工程目录（假设为ios_demo）的同级新建一个flutter_module目录(也即创建一个flutter的module项目)
2. 在ios_demo工程里新建三个xcodeconfig文件，Debug.xcodeconfig  Release.xcodeconfig  Flutter.xcodeconfig并按教程填好内容
3. ![]( https://upload-images.jianshu.io/upload_images/790890-375e72faba470ec9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/982)
4. 设置 Flutter 的脚本
   ![](https://upload-images.jianshu.io/upload_images/790890-b7926ea2a3e13ad4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000)
5. 修改Flutter脚本 [我主要遇到的坑就是这个Flutter脚本]