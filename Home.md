# 基于UIAutomator2的Android设备自动化测试环境搭建

###### #----！安装各种环境前请先确保连接到外网 ----！#

## 依赖项

- Python 3.6+ (社区反馈3.8.0不支持, 但是3.8.2支持）
- Android版本 4.4+
- Git Bash (在Windows环境下提供各种环境变量支持和模拟控制台)

## 切换pip源

由于UIAutomator2及其各种依赖库都是基于Python开发的，所以我们需要用pip这个Python自带的安装包管理工具。

安装Python时一般默认的库源都是国外的，所以我们需要切换pip的库源地址。这里推荐一款工具 pqi

```
pip install pqi   #  通过pip安装pqi工具

pqi ls            #  列出支持的国内镜像源列表

pqi use aliyun	  #  选择使用阿里云的镜像源
或者
pqi use tuna      #  选择使用清华的镜像源
```

配置好库源之后就可以利用pip随意安装各种软件和依赖的库了。

## 安装UIAutomator2



```
# 由于UIAutomator2仍在不断开发更新，所以建议安装开发版本
pip install --pre -U uiautomator2

# 或者可以直接从github拉下来安装
git clone https://github.com/openatx/uiautomator2
pip install -e uiautomator2
```

### 	测试是否安装成功

​	

```
$ uiautomator2 --help

```

​		如果可以看到打印出的说明信息即说明安装成功

## 编辑工具

### 这里推荐两款编辑工具协助我们定位UI元素，解析控件操作	

### **1.Weditor** 

因为uiautomator是独占资源，所以当atx运行的时候uiautomatorviewer是不能用的，为了减少atx频繁的启停，该团队开发了基于浏览器技术的weditor UI查看器。https://github.com/openatx/weditor

安装方法(目前最新的稳定版为 0.1.0)

```
pip install -U weditor
```

安装好之后，就可以在Shell运行`weditor --help` 确认是否安装成功了

Windows系统可以使用命令在桌面创建一个快捷方式 `weditor --shortcut`

命令行直接输入 `weditor` 会自动打开浏览器，输入设备的ip或者序列号，点击Connect即可

<img src="C:\Users\CNCHWEI2\AppData\Roaming\Typora\typora-user-images\image-20200925154758408.png" alt="image-20200925154758408" style="zoom: 67%;" />

### **2.AppetizerIO** 

[AppetizerIO](https://www.appetizer.io/) 提供了对uiautomator2的深度集成，可以图形化管理ATX设备，还有所见即所得脚本编辑器

- 到网站下载直接打开，首次使用需要注册账号
- `设备管理` 界面里可以检查设备是否正常init，起停atx-agent，抓取atx-agent.log文件
- `测试脚本`调出脚本助手，实时界面同步，点击界面直接插入各种代码，同时支持uiautomator和Appium
- **[视频教程 请戳这里](https://github.com/openatx/uiautomator2/wiki/Appetizer所见即所得u2脚本编辑器)** [其他文档在此](http://doc.appetizer.io/)

注意：

注册时如果提示 " FAILED SIGN UP " 可能是Username重名了，请更改一下Username 重新尝试。

<img src="C:\Users\CNCHWEI2\AppData\Roaming\Typora\typora-user-images\image-20200925155449724.png" alt="image-20200925155449724" style="zoom:67%;" />

首次登录后会要求提供adb工具的目录位置

<img src="C:\Users\CNCHWEI2\AppData\Roaming\Typora\typora-user-images\image-20200925155741937.png" alt="image-20200925155741937" style="zoom:67%;" />

请提供自己电脑上存放adb的目录即可

<img src="C:\Users\CNCHWEI2\AppData\Roaming\Typora\typora-user-images\image-20200925155856475.png" alt="image-20200925155856475" style="zoom:67%;" />

接下来进入到设置界面

<img src="C:\Users\CNCHWEI2\AppData\Roaming\Typora\typora-user-images\image-20200925160016999.png" alt="image-20200925160016999" style="zoom:67%;" />

由于UIAutomator2的工作原理是基于ATX-agent引擎来驱动设备执行操作的，所以需要在这里下载好这些依赖的库

<img src="C:\Users\CNCHWEI2\AppData\Roaming\Typora\typora-user-images\image-20200925160250403.png" alt="image-20200925160250403" style="zoom:67%;" />

点击 not selected 后弹出工具库版本列表，这里会提示推荐一个稳定的版本（最新版的不一定稳定），下载好之后选择启用后点确定即可

<img src="C:\Users\CNCHWEI2\AppData\Roaming\Typora\typora-user-images\image-20200925160457090.png" alt="image-20200925160457090" style="zoom:67%;" />

## 如何编辑测试脚本和测试用例

