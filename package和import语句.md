# package两种方法
如果将一个类打包，则使用该类时，必须使用该类的全名（例如：com.FantasyChris），Java编译器才会找到该类。

也可以使用import在文件的开头引入要使用的类；例如：

```java
import com.FantasyChris;
import java.util.*;//引入java.util包中所有的类
      ... ... ...
MyClass myClass = new MyClass();//可以直接使用类名
      ... ... ...

```

可以不需要用import语句直接使用java.lang包中的类。

# package&import 总结
## 如果想将一个类放入包中，在这个类源文件的第一句话写package。
## 必须保证该类的class文件位于正确的目录下。
该类的源码可能会产生影响，故删除或转移到另外的目录。
## 另外的类想访问的话：
写全名或者用具体类名及*引入，访问位于同一个包中的类不需要引入。
## class文件的最上层包的父目录必须位于classpath下。
## 执行一个类需要写全包名。


