一、技术栈
a)RN+Redux+TypeScript
二、项目功能
a)首屏拦截提示，确认即可使用该APP
b)首页记录跑步排名 & 健身运动 -> 进入开始运动-即可计时开始运动
c)首页用户登录 & 没有登录显示暂无登录 -> 单击即可进入登录页面，使用用户名称密码即可登录
d)发现： 即可发现附近运动团。可查看运动团信息，可以创建自己的运动团，可设定我列定的运动目标
e)消息：系统推送消息
f)动态：可查看全部动态，好友动态等， 可以发表动态，动态评论
g)我的：查看账号登录信息，用户注册，注销账号
三、依赖第三方库
a)安装第三方依赖，Ios项目进入 /ios 文件夹下 pod install 安装依赖链接
b)对于>=0.60.0的不需要做过多配置，只需要打开 Android Stuido build 以支持运行
c)Android 在使用部分第三方包时， 要在 android/app/src/main/AndroidManifest.xml文件配置， 比如：需要申请开启系统权限功能等。
d)Ios 部分需要支持原生功能的，比如获取权限，相机，系统通知，位置信息。需要额外去 ios/project_name(项目名)下: AppDelegate.m AppDelegate.h 和 Info.plist 去配置
四、android打包
a)使用keytool 生成打包签名，将生成好的 放在android/app 文件夹下面
b)keytool -genkeypair -v -storetype PKCS12 -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 1000
c)/android/gradle.properties, 添加配置项
d)去 android/app/build.gradle 添加签名配置
五、ios打包
a)无需要申请 ios开发者账号，使用Xcode配置打包
六、处理兼容
a)项目使用一倍UI设计稿开发，使用 px2dp 工具处理宽度高度兼容问题
b)项目采用styles 与页面内容分离的原则
c)数据与View分离设计原则
七、遇到问题采坑及解决（注意事项）
a)在打包时候注意本地android版本 java --version 和JDK 版本不相匹配的问题（这块是一个坑，坑了我花了半天时间）
b)使用第三方包注意包的更新版本与现在的RN版本，有时候会出现莫名奇妙的问题，不兼容，或者用于生产模式报错等情况
c)Ios 平台下兼容处理 ‘齐刘海’问题, 自从iphone X以上的机型使用了 ‘齐刘海’，即顶部多出了44pt高度的距离，这里可以使用官网自带的 ScrollView 组件自动适配ios平台
d)在处理android 平台常会用到 TextInput 输入框，无法显示输入值的问题， 这里可以单独给它设置 padding: 0，即可解决