> 前言
>
> 笔者最近尝试把 iPhone 6 越狱（Jailbreak）了。下文中笔者提到越狱和 Jailbreak 是一个意思。
>
> iOS越狱（英语：iOS Jailbreaking）是获取[iOS设备](https://zh.wikipedia.org/wiki/IOS%E8%AE%BE%E5%A4%87%E5%88%97%E8%A1%A8)的[Root权限](https://zh.wikipedia.org/wiki/%E8%B6%85%E7%BA%A7%E7%94%A8%E6%88%B7)的技术手段。摘抄自维基百科[越狱 (iOS)](https://zh.wikipedia.org/wiki/越獄_(iOS))
>
> 
>
> Jailbreak 这件事，笔者在18年国庆节期间就想做过。后来因为部分原因没有做；
>
> 直到20年9月下旬又有过类似想法，不过当时笔者当时刚好最新升级了iOS14，当时的 Jailbreak 太不完善，当时把手头的一个 iPhone 6s 进行了 Jailbreak。不过是非完美越狱（重启手机失去越狱状态）；
>
> 最近笔者终于又在同事那里低价购买了一部系统版本为 `12.4.4`  的 `iPhone6`，使用 `checkra1n` 进行了 Jailbreak 操作。不过笔者发现操作结果依然是非完美越狱，不过比上次的 iPhone 6s 越狱结果要更加稳定。
>
> 
>
> 下边笔者介绍下系统版本为 12.4.4  的 iPhone6 的 Jailbreak 流程。整体流程比较简单。

### 零、名词解释

#### 1. 越狱（Jailbreak）

iOS 越狱（iOS Jailbreaking）是获取[iOS设备](https://zh.wikipedia.org/wiki/IOS%E8%AE%BE%E5%A4%87%E5%88%97%E8%A1%A8)的[Root权限](https://zh.wikipedia.org/wiki/%E8%B6%85%E7%BA%A7%E7%94%A8%E6%88%B7)的技术手段。

#### 2. 越狱类别

##### 2.1 完美越狱

> 完美越狱（Untethered Jailbreak），指 iOS 设备重启后，仍保留完整越狱状态。

##### 2.2 不完美越狱

> 不完美越狱（Tethered Jailbreak），指的是，当处于此状态的iOS设备开机重启后，之前进行的越狱程序就会失效，用户将失去 Root 权限，需要将设备连接电脑来使用等越狱软件进行引导开机以后，才可再次使用越狱程序。否则设备将无法正常引导。

##### 2.3 半不完美越狱

> 半不完美越狱（Semi-tethered Jailbreak），指设备在重启后，将丢失越狱状态，并恢复成未越狱状态。如果想要恢复越狱环境，必须连接计算机并在越狱工具的引导下引导来恢复越狱状态。

##### 2.4 半完美越狱

> 半完美越狱（Semi-untethered Jailbreak），指设备在重启后，将丢失越狱状态；而若想要再恢复越狱环境，只需在设备上进行某些操作即可恢复越狱。

上述越狱类别摘抄自维基百科[越狱 (iOS)](https://zh.wikipedia.org/wiki/越獄_(iOS))

笔者使用的 checkra1n 进行 jailbreak 的结果是进入了半不完美越狱的状态，如果重启 iPhone6 就需要使用 checkra1n 重新引导手机重新进入 Jailbreak 状态。

### 一、Jailbreak 工具

#### 1. checkra1n

checkra1n：https://checkra.in

> checkra1n is a community project to provide a high-quality semi-tethered jailbreak to all, based on the [‘checkm8’](https://twitter.com/axi0mX/status/1177542201670168576) bootrom exploit. 摘抄自[checkra1n](https://checkra.in)
>
> 
> checkra1n是一个社区项目，旨在基于“ checkm8” bootrom漏洞向所有人提供高质量的半不完美越狱。
> 

> Jailbreak for iPhone 5s through iPhone X, iOS 12.0 and up
>
> Jailbreak 支持系统版本大于等于iOS12.0 iPhone 5s 到 iPhone X 的设备越狱。

#### 2. unc0ver

unc0ver：https://unc0ver.dev

> unc0ver is a jailbreak, which means that you can have the freedom to do whatever you would like to do to your iOS device. Allowing you to change what you want and operate within your purview, unc0ver unlocks the true power of your iDevice.
>
> unc0ver是越狱工具，这意味着您可以自由地对iOS设备执行任何您想做的事情。 unc0ver允许您更改您想要的内容并在您的权限范围内操作，它可以释放iDevice的真正威力。

unc0ver 目前可支持 iOS11.0 - iOS14.3 的 iOS 设备越狱。

#### 3. 我的 iOS 设备是否可越狱

另外这里附一个可以查看指定系统版本的执行型号的 iOS 设备是否支持越狱的网址：

[Can I Jailbreak?](https://canijailbreak.com)

![Can I Jailbreak?](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/9ebd44dd3b654e62be1e448090674105~tplv-k3u1fbpfcp-watermark.image)

### 三、使用 checkra1n 越狱过程

#### 1. 启动 checkra1n 

![启动 checkra1n ](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/2fa38747bdfa4b83a7444d863f1d566a~tplv-k3u1fbpfcp-watermark.image)
#### 2. start

![start checkra1n](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/153fcb0324d641029d72d171a91b69a0~tplv-k3u1fbpfcp-watermark.image)
#### 3. 即将进入 recovery mode


![即将进入 recovery mode](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/b00b2a22b99440e392a19fa75ac0a062~tplv-k3u1fbpfcp-watermark.image)
#### 4. 即将进入 DFU Mode

![即将进入 DFU Mode](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/dac121c50c2c4255ae84a6d7f7fd4277~tplv-k3u1fbpfcp-watermark.image)


![即将进入 DFU Mode2](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/eaef5fc258bd4106b75f1e9cf0435950~tplv-k3u1fbpfcp-watermark.image)

![即将进入 DFU Mode3](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3aa108b5f7c140bfaca3d438900054ed~tplv-k3u1fbpfcp-watermark.image)
#### 5. 安装越狱Base System、cydia App及所需插件

上述步骤操作完毕后，我们会发现 iPhone  上也安装了 checkra1n 的 App；

然后我们打开 checkra1n 下载越狱系统并会默认安装 Cydia。

![打开 checkra1n](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/92f4d8dcd8a14562b1cb0b88b61d5d4e~tplv-k3u1fbpfcp-watermark.image)
下载完越狱的Base System 及Cydia App 后。


![下载完越狱的Base System 及Cydia App1](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/96ae7e1e641241de8a502c4b8e29332c~tplv-k3u1fbpfcp-watermark.image)
![下载完越狱的Base System 及Cydia App1](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/ebaf71887fd14d1cbe3dbc4a233470df~tplv-k3u1fbpfcp-watermark.image)


打开 Filza File Manager 效果图如下：

![Filza File Manager](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/8e6bd6bb20ec430fbfaeb82550a52d62~tplv-k3u1fbpfcp-watermark.image)
成功安装 cydia 后，我们就可以安装插件了，如安装 Filza File Manager、Apple File Conuit 2、AppSync Unified 等。



### 四、iOS 设备越狱后可以做什么

笔者目前还没有什么应用场景。目前笔者了解到的越狱后我们可以做以下事情。

如：

#### 1. UI 方面

我们可以使用 Reveal App 查看下载的其他 App 的层级，查看其它 App 实现的方式。

#### 2.  安全方面

越狱后，可以在逆向的方向上发力。安审流程的工作人员都会比较精通逆向，为了查看 App 是否有漏洞。

#### 3. 其它

> 安装[App Store](https://zh.wikipedia.org/wiki/App_Store_(iOS))以外未经过签名的应用、修改SpringBoard、运行[Shell](https://zh.wikipedia.org/wiki/Shell)程序等 摘抄自维基百科[越狱 (iOS)](https://zh.wikipedia.org/wiki/越獄_(iOS))



### 五、参考学习网址

- [越狱 (iOS)](https://zh.wikipedia.org/wiki/越獄_(iOS))
- checkra1n：https://checkra.in
- unc0ver：https://unc0ver.dev