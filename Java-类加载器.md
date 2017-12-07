[深入理解Java类加载器(一)：Java类加载原理解析](http://blog.csdn.net/justloveyou_/article/details/72217806)

JVM预定义的三种类加载器，当JVM启动的时候，Java缺省开始使用如下三种类型的类加载器：

## 启动（Bootstrap）类加载器

　　启动（Bootstrap）类加载器：引导类加载器是用 本地代码实现的类加载器，它负责将 <JAVA_HOME>/lib下面的核心类库 或 -Xbootclasspath选项指定的jar包等 虚拟机识别的类库 加载到内存中。由于引导类加载器涉及到虚拟机本地实现细节，开发者无法直接获取到启动类加载器的引用，所以 不允许直接通过引用进行操作。

**一般而言，{JRE_HOME}/lib下存放着JVM正常工作所需要的系统类，如下表所示：**（可以查看JRE System Library中 <JAVA_HOME>/lib下的内容）

* rt.jar：运行环境包，rt即runtime，J2SE 的类定义都在这个包内

* charsets.jar：字符集支持包

* jce.jar：是一组包，它们提供用于加密、密钥生成和协商以及 Message Authentication Code（MAC）算法的框架和实现

* jsse.jar：安全套接字拓展包Java(TM) Secure Socket Extension

* classlist：该文件内表示是引导类加载器应该加载的类的清单

* net.properties：JVM 网络配置信息

## 扩展（Extension）类加载器

　　扩展（Extension）类加载器：扩展类加载器是由Sun的ExtClassLoader（sun.misc.Launcher$ExtClassLoader）实现的，它负责将 <JAVA_HOME >/lib/ext或者由系统变量-Djava.ext.dir指定位置中的类库 加载到内存中。开发者可以直接使用标准扩展类加载器。

## 系统（System）类加载器

　　系统（System）类加载器：系统类加载器是由 Sun 的 AppClassLoader（sun.misc.Launcher$AppClassLoader）实现的，它负责将 用户类路径(java -classpath或-Djava.class.path变量所指的目录，即当前类所在路径及其引用的第三方类库的路径，如第四节中的问题6所述)下的类库 加载到内存中。开发者可以直接使用系统类加载器。