
> 笔者最近看了DarkMode相关的内容。本文将会讲解亮/暗模式切换时statusBar（状态栏）、UIActivityIndicatorView（活动指示器视图）、文字绘制颜色及设置layer,border颜色、UIVisualEffectView。

### StatusBar

打算做DarkMode适配的开发者需要注意使用的statusBar的类型。

- 使用UIStatusBarStyleLightContent类型statusBar的开发者需要注意Light模式下，状态栏部分的内容是无法看清的。

- 接下来想使用UIStatusBarStyleDarkContent类型statusBar的开发者需要注意Dark模式下，状态栏部分的内容是无法看清的。

- 除了我们想要App或某些界面只能支持DarkMode或者支持LightMode的情况，我们要使用UIStatusBarStyleDefault类型的statusBar。

不同类型的状态栏在亮、暗模式下的相关示意图如下：

![qiLightStatusBar1.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef69403d7fa?w=812&h=140&f=png&s=29254)

![qiLightStatusBar2.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef693e0d669?w=816&h=142&f=png&s=36167)

![qiLightStatusBar3.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef694101f28?w=816&h=138&f=png&s=49128)

![qiDarkStatusBar11.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef69436b630?w=820&h=142&f=png&s=75683)

![qiDarkStatusBar22.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6944c2eee?w=820&h=134&f=png&s=67130)

![qiDarkStatusBar33.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef69fc908eb?w=808&h=144&f=png&s=107131)



示例代码

```objc
- (UIStatusBarStyle)preferredStatusBarStyle {
    
    return UIStatusBarStyleDefault;
}
```
更多状态栏显示样式的内容，大家可以查看[dac_1033](https://www.jianshu.com/u/455ee5a3828a)的[关于iOS 状态栏、导航栏的几处笔记](https://juejin.im/post/6844903812931518471)


### UIActivityView

使用UIActivityIndicatorView的UIActivityIndicatorViewStyleWhiteLarge的开发者需要注意，UIActivityIndicatorViewStyleWhiteLarge样式的UIActivityIndicatorView无法在DarkMode模式下基本看不见。其中MBProgressHUD使用过UIActivityIndicatorView，不过因为MBProgressHUD在外侧嵌套了一层黑色容器视图，所以在Dark模式下运行效果尚可。

推荐开发者使用UIActivityIndicatorViewStyleLarge或UIActivityIndicatorViewStyleMedium类型的UIActivityIndicatorView。

相关示意图如下，可看出只有中间的UIActivityIndicatorViewStyleLarge类型的UIActivityIndicatorView可以再亮、暗模式下均能正常使用，当然开发者也可以选择去改变UIActivityIndicatorView的tintColor来适配DarkMode。

![QiActivityView1.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6bcf4fca5?w=346&h=138&f=png&s=37852)

![QiActivityView2.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6befb31f8?w=444&h=146&f=png&s=13714)

![QiActivityView3.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6c27ced0a?w=428&h=164&f=png&s=9259)

示例代码

```objc
    UIActivityIndicatorView *indicatorView = [[UIActivityIndicatorView alloc] initWithActivityIndicatorStyle:UIActivityIndicatorViewStyleLarge];
```



### 绘制文字颜色和CGColor

#### 绘制文字颜色

如果我们使用drawRect绘制属性字符串时，没有指定颜色，系统会默认为文字颜色为黑色。或者之前我们设置的是较暗的一个颜色。相关情况在Dark模式下，相应文字基本会看不清楚。

示意图如下：

![QiDrawTextColorUnNormal.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6c361fa5a?w=800&h=204&f=png&s=32518)

![QiDrawTextColorNormal.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6c8d222e0?w=814&h=226&f=png&s=57637)




那么为了绘制的文字在切换亮/暗模式的时候可以正常显示，我们需要指定绘制的文字的颜色。比如明确设置

```objc
textAttris[NSForegroundColorAttributeName] = [UIColor labelColor];
```

##### 注意字符串属性字典nil Value

因为指定字符串属性字典的方式不同，当创建字符串的属性字典的时候，大家可能会遇到如下的一个问题。

```
exception：*** -[__NSPlaceholderDictionary initWithObjects:forKeys:count:]: attempt to insert nil object from objects[0]
```

上述错误是往字典中插入nil的一种异常提示。即此时，我们要注意[UIColor colorNamed:@"colorName"] 的值不为空。

```objc
    if (@available(iOS 13.0, *)) {
        UIColor *forgroundColor = [UIColor colorNamed:@"colorName"];
        if (forgroundColor) {
            NSAttributedString *attriString = [[NSAttributedString alloc] initWithString:@"QiShare" attributes:@{NSForegroundColorAttributeName: forgroundColor}];
            NSLog(@"属性字符串%@", attriString);
        }
    }
```



#### CGColor

使用到CGColor的部分，如设置Layer颜色，border颜色。设置Layer颜色会发现在亮、暗模式切换的时候，不能顺利地得以切换，可以在适当的时机进行颜色设置，笔者认为可以在traitCollectionDidChange的时候多设置一次相应的颜色以避免某些切换不流畅现象。

相关示意图如下。

![QiLayerBorderColor1.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6e3d2739f?w=530&h=276&f=png&s=10086)

![QiLayerBorderColor2.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6d2efad64?w=506&h=250&f=png&s=1111)

截图中的2个视图，上边的视图不能随着亮/暗模式做相应切换。下边的视图可以随着亮/暗模式做相应切换。

相关实现可以在`- (void)traitCollectionDidChange:(UITraitCollection *)previousTraitCollection` 中操作。

示例代码：

```objc
- (void)traitCollectionDidChange:(UITraitCollection *)previousTraitCollection {
    
    if ([self.traitCollection hasDifferentColorAppearanceComparedToTraitCollection:previousTraitCollection]) {
        self.normalColorLayer.backgroundColor = [UIColor colorWithDynamicProvider:^UIColor * _Nonnull(UITraitCollection * _Nonnull traitCollection) {
            if (traitCollection.userInterfaceStyle == UIUserInterfaceStyleDark) {
                return [UIColor redColor];
            } else {
                return [UIColor blueColor];
            }
        }].CGColor;
        self.normalColorLayer.borderColor = [UIColor systemBackgroundColor].CGColor;
    }
}
```



### UIVisualEffectView

关于UIVisualEffectView，笔者了解得比较少，[Xs·H](https://www.jianshu.com/c/b3bd94559163) 也提到相关场景还有应用退到后台的时候的模糊遮罩。根据官方Demo和文档做了如下效果的图，大家有需要可以下载[QiDarkMode](https://github.com/QiShare/QiDarkMode)查看相关代码实现。

> 官方文档相关描述：
> Visual-effect views add transparency to your background views, which gives your UI more visual depth than if the backgrounds were opaque. To ensure that your content remains visible, visual-effect views blur the background content subtly and add vibrancy effects to adjust the colors of your foreground content automatically. The system updates these effects dynamically, ensuring that your app's content remains visible when the underlying content changes.

![QiVisualEffectView.png](https://user-gold-cdn.xitu.io/2019/9/26/16d6cef6de27bb15?w=1050&h=1692&f=png&s=812333)

示例代码：

```objc
   // 创建UIVisualEffectView
    UIBlurEffect *blurEffect = [UIBlurEffect effectWithStyle:UIBlurEffectStyleSystemThinMaterial];
    UIVisualEffectView *visualEffectView = [[UIVisualEffectView alloc] initWithEffect:blurEffect];
    visualEffectView.frame = CGRectMake(.0, 100.0, CGRectGetWidth(self.view.frame), 150.0);
    [self.view addSubview:visualEffectView];
    
    // 创建UIVibrancyEffect
    UIVibrancyEffect *vibrancyEffect =
    [UIVibrancyEffect effectForBlurEffect:blurEffect style:UIVibrancyEffectStyleSecondaryLabel];
    UIVisualEffectView *vibrancyView = [[UIVisualEffectView alloc] initWithEffect:vibrancyEffect];
    [visualEffectView.contentView addSubview:vibrancyView];
    vibrancyView.frame = visualEffectView.bounds;
    vibrancyView.frame = CGRectMake(.0, .0, CGRectGetWidth(visualEffectView.frame), CGRectGetHeight(visualEffectView.frame) * 0.5);
    
    UILabel *label = [UILabel new];
    label.font = [UIFont preferredFontForTextStyle:UIFontTextStyleLargeTitle compatibleWithTraitCollection:self.traitCollection];
    label.text = @"Vibrant Label1";
    [vibrancyView.contentView addSubview:label];
    label.frame = vibrancyView.bounds;
```



### 其他

#### 固定设置App或某些界面亮/暗模式

- 固定设置App亮/暗模式

固定亮模式：设置info.plist文件中的User Interface Style为"Light"

固定暗模式：设置info.plist文件中的User Interface Style为"Dark"

- 固定某些页面为亮/暗模式

方式：相应控制器重写overrideUserInterfaceStyle。

固定亮模式：

```objc
- (UIUserInterfaceStyle)overrideUserInterfaceStyle {

    return UIUserInterfaceStyleLight;
}
```



固定暗模式：

```objc
- (UIUserInterfaceStyle)overrideUserInterfaceStyle {

    return UIUserInterfaceStyleDark;
}
```



### Demo

详情见Demo：[QiDarkMode](https://github.com/QiShare/QiDarkMode)


### 参考学习网址

- https://developer.apple.com/documentation/xcode/supporting_dark_mode_in_your_interface?language=objc
- https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/iPhoneOSKeys.html#//apple_ref/doc/uid/TP40009252-SW44
- https://www.fivestars.blog/code/ios-dark-mode-how-to.html
- https://webkit.org/blog/8840/dark-mode-support-in-webkit/
