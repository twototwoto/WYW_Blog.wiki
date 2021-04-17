 
> 最近项目需要做 **“本地化”**，**“本地化”** 是让app支持多种语言的过程。[附：官方文档](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPInternational/LocalizingYourApp/LocalizingYourApp.html#//apple_ref/doc/uid/10000171i-CH5-SW1)

##### 我将从以下几点介绍本地化内容：

* iOS 本地化Storyboard、Xib、图片、应用显示名称、版权信息。
* 本地化非Interface Builder的文本。

我使用storyboard结合代码创建了如下的一个Demo（QiShareLocalization）。

#### Demo（QiShareLocalization）解读：

* QiShareLocalization对英文和简体中文做了本地化处理。
* QiShareLocalization有一个**启动页面**，启动图显示的文本在英文环境下显示“QiShareLocalization”，在中文环境下显示“奇分享本地化”。
* QiShareLocalization的**首页**显示的**图片**，在英文环境下显示为**“奇分享的Logo图片”**，在中文环境下显示为**“奇分享的二维码图片”**；包括对文本**“首页”**，**“跳转”**，**“奇分享首页”**都做了本地化处理。
* QiShareLocalization**点击跳转后的页面**，对显示的**“奇分享本地化文本"**，**图片**，**应用名称**，**版权信息**都做了本地化处理。

#### Demo效果：

* 简体中文环境：
启动页显示不符合简体中文
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc4616cd?w=264&h=554&f=gif&s=216113)
启动页显示和预期效果相符（`zh-Hans`）
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc58937c?w=260&h=570&f=gif&s=212947)

* 英文环境：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc60dc10?w=264&h=554&f=gif&s=325574)

#### 一、本地化准备工作

##### 1.1 给项目添加本地化语言

* 添加中文简体语言的方式如下：选中项目的`PROJECT ->  Info -> Localizations` 添加简体中文（zh-Hans代表简体中文）

添加简体中文：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc72d044?w=1240&h=555&f=png&s=186573)

Reference Language：
 ![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc6cbb7b)

如果再次添加其他本地化语言，注意File Types可选：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc86d00f)

##### 1.2 Use Base Internationalization

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44bd6edaa1b?w=1240&h=591&f=png&s=111075)

勾选作用：把文本从`.storyboard`和`.xib`文件中分离出来
- 如果不选中`Use Base Internationalization`，那么在添加本地化语言的时候，会创建多个相应语言的`storyboard`、`xib`，那么我们还可以调整不同语言下的界面布局及显示内容。
- 如果选中`Use Base Internationalization`，那么在添加语言的时候，会把当前的`storyboard`、`xib`中的文本提取出来，我们只需要在相应的新增的`.strings`文件中改变对应的文本即可。


1.如果不选中“Use Base Internationalization”操作步骤及生成的文件，
如下所示：

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44bd7a3cf58)

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc6cbb7b)

生成的文件：

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44bd8806537?w=530&h=734&f=png&s=114960)


2. 如果选中“Use Base Internationalization”并且更改LaunchScreen.storyboard的File Types Interface Builder Storyboard后，操作步骤及生成的文件。如下所示：

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44beb464a7f?w=1240&h=555&f=png&s=186574)


![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc86d00f)

* 生成的文件：

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44db8725eb0?w=534&h=1022&f=png&s=171764)

然后我们可以调整`.strings`中的文件或者是调整相应语言的Storyboard都可以达到本地化Storyboard的效果


##### 1.3 Reference Language

* Reference Language指的是新建的语言文件参考的语言，如果新增中文繁体参考中文简体，那么新增的中文繁体的文件将和项目中中文简体中的文件一样。

 ![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc6cbb7b)

##### 1.4 File Types

* 可以选用Localizable strings 也可以使用Interface Builder Storyboard
![File types](https://user-gold-cdn.xitu.io/2018/11/19/1672b44abc86d00f)

经过上述操作，可以调整`.strings`中的文件或者是调整相应语言的`Storyboard`都可以达到本地化`Storyboard`的效果。

#### 二、开始本地化：

##### 2.1 可见文本的本地化

![简体](https://user-gold-cdn.xitu.io/2018/11/19/1672b44fae474ea8?w=1240&h=549&f=png&s=278021)

![英文](https://user-gold-cdn.xitu.io/2018/11/19/1672b44c06efc8b5?w=1240&h=543&f=png&s=278156)

![简体LaunchScreen.storyboard](https://user-gold-cdn.xitu.io/2018/11/19/1672b44fae5398fd?w=1240&h=570&f=png&s=231579)

![英文LaunchScreen.storyboard](https://user-gold-cdn.xitu.io/2018/11/19/1672b44e7cbc4c26?w=1240&h=544&f=png&s=237226)

但是对于启动的Storyboard，我做调整之后，并没有起到效果。后来查到，其实可以创建不同本地化语言相应的启动Storyboard，通过修改`InfoPlist.strings`<sub>（注：这部分内容后边会提到）</sub>中的`UILaunchStoryboardName = "LaunchScreen_zhHans";`指定对应的启动的Storyboard即可做到本地化启动Storyboard的效果。[参考博客](https://blog.csdn.net/YouLing_0809/article/details/53818328)

##### 2.2 iOS本地化App的显示应用名及版权信息

* 准备工作：在`Info.plist`中添加应用显示名及版权信息键值对。
```
<key>NSHumanReadableCopyright</key>
<string>Copyright © 2018-2108 QiShare.</string>
<key>CFBundleDisplayName</key>
<string>$(PRODUCT_NAME)</string>
```
![Info.plist中添加](https://user-gold-cdn.xitu.io/2018/11/19/1672b44e7eb5583e?w=1212&h=200&f=png&s=53244)

* 创建`InfoPlist.strings`，示意图如下：

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44ea6d44276?w=1240&h=524&f=png&s=255422)

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44ea6fd2b97?w=1240&h=502&f=png&s=244804)

* 修改简体中文的`InfoPlist.strings`的文本
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44ea4c4306e?w=1240&h=577&f=png&s=281843)

* 修改英文的`InfoPlist.strings`的文本
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44eca7d3e6b?w=1240&h=546&f=png&s=266475)

* 项目中代码使用：

```data
// 应用显示名
[[[NSBundle mainBundle] localizedInfoDictionary] objectForKey:@"CFBundleDisplayName"];
// 版权信息
[[[NSBundle mainBundle] localizedInfoDictionary] objectForKey:@"NSHumanReadableCopyright"];
```

> 简体中文输出内容：
奇分享本地化
版权 © 2018-2108 奇分享.<br/>
> 英文输出内容：
QiShare Localization
Copyright © 2018-2108 QiShare.

对于上文提到指定相应的本地化启动Storyboard，可以看下列的指定方式：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44ed0f827a7?w=1240&h=589&f=png&s=289073)

至于查看`Info.plist`文件中的`key`可以通过下图`Show Raw Keys/Values`的方式：
![Show Raw Keys/Values](https://user-gold-cdn.xitu.io/2018/11/19/1672b44eda734d0e?w=1240&h=1029&f=png&s=338808)


##### 2.3 iOS 本地化App的图片资源文件

- 本地化图片资源：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44ee572c7d0?w=1240&h=582&f=png&s=147951)

- 添加QiShareLogo简体本地化支持：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44eec9359fa?w=1240&h=583&f=png&s=184284)

- 选中以支持QiShareLogo英文本地化支持：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44f1eb6612e?w=1240&h=627&f=png&s=157643)

- 选中后效果：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44f1c5beb79?w=1240&h=587&f=png&s=161670)

选中相应的图片`Show In Finder`更改英文的本地化图片：
![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44f1030b828?w=1240&h=406&f=png&s=217024)

![](https://user-gold-cdn.xitu.io/2018/11/19/1672b44eface50d2?w=1240&h=411&f=png&s=152163)

项目中获取对应的图片使用：

```objc
 [UIImage imageNamed:@"QiShareLogo"];
```
或
```objc
[[UIImage alloc] initWithContentsOfFile:[[NSBundle mainBundle] pathForResource:@"QiShareLogo" ofType:@"png"]];
```

对于图片的本地化，我目前分享的不包括`Assets.xcassets`中的图片资源，我当前还没找到比较合适的方式。
看了下其他人分享的文章，有通过像**本地化非IB的文本**<sub>（下篇文章分享）</sub>的方式来指定不同的语言环境加载不同的图片。
至于xib的本地化，这次先不分享细节了，如果做了本地化之后，后期又新增的xib，xib的本地化，可以参考图片的本地化，是一样的。

比如：某xib，本地化前
![某xib 本地化前](https://user-gold-cdn.xitu.io/2018/11/19/1672b44f29a6c344?w=1240&h=506&f=png&s=183001)

比如：某xib，本地化后

![某xib 本地化后](https://user-gold-cdn.xitu.io/2018/11/19/1672b44f2db07da0?w=1240&h=507&f=png&s=182122)

工程源码：**[GitHub地址](https://github.com/QiShare/QiLocalization.git)**