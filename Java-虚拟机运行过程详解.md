[classload之java程序入口sun.misc.Launcher源码分析](http://blog.csdn.net/chaofanwei2/article/details/51335278)

sun.misc.Launcher类使用了一种类似单例模式的方法，即既提供了单例模式的接口getLauncher()又把构造函数设成了public的。但是在ClassLoader中是通过单件模式取得的Launcher 实例的，所以我们写的每个类加载器得到的AppClassloader都是同一个AppClassloader类实例。

`sun.misc.Launcher l = sun.misc.Launcher.getLauncher();`

这样的话得到一个结论，就是所有通过正常双亲委派模式的类加载器加载的classpath下的和ext下的所有类在方法区都是同一个类，堆中的Class实例也是同一个。

