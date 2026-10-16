# 运行提示“Windows 已保护你的电脑”怎么办
通常出现这样的东西（图1），要想解决它，先点击“更多信息”，

<img width="655" height="602" alt="image" src="https://github.com/user-attachments/assets/6f9219bb-cd50-46fa-b029-968c04d5b91c" />

然后就会看到“仍要运行”啦，点击就好了

<img width="655" height="587" alt="image" src="https://github.com/user-attachments/assets/704e7dbc-9830-44e8-b042-6a69ce3e5357" />

## Smart Application Control（智能应用控制）阻止启动怎么办？
运行会出现这样的东西（图3）

<img width="657" height="319" alt="image" src="https://github.com/user-attachments/assets/6b140c73-2021-4156-a93e-33df122246ec" />

智能应用控制（SAC）可以按照以下操作关掉 SAC 来运行
步骤是：Windows 安全中心（图4） → 应用和浏览器控制（图5） → 智能应用控制设置（图6） → 关闭。

<img width="1271" height="994" alt="image" src="https://github.com/user-attachments/assets/121540b1-d475-4a8a-a0ec-18b2d7307d1a" />
<img width="1261" height="983" alt="image" src="https://github.com/user-attachments/assets/2ba56eeb-4043-43a1-80be-d9ab7a7a924d" />
<img width="1269" height="975" alt="image" src="https://github.com/user-attachments/assets/12185797-72ff-49e2-97d4-b4b18dd48822" />

但这里有一个需要谨慎提示的地方：关闭 SAC 之后，想再打开可能得重置或重装系统。虽然近期 Windows 更新放宽了限制、可以重新启用，但普通用户操作时可能还是会遇到不可逆的情况。
### 我在 [GitHub下载的便携版](https://github.com/HW-Community/Wpfhw/releases/) 为什么运行就黑屏/打不开？
GitHub Releases上的分为“便携版”和“常规版”的！便携版是没有.NET框架的，您需要去[微软官网下载.NET10 ](https://dotnet.microsoft.com/zh-cn/download/dotnet/thank-you/sdk-10.0.401-windows-x64-installer)并安装才能运行
而常规版就是带完整.NET框架的，有安装包（大约50MB）和完整单EXE（大约150MB）两种。不需要额外下载.NET运行时。


#### 赞助
软件制作不易，连软件签名都买不起，赞助一下不是坏事...
[传送门](https://afdian.com/a/hwcraft)