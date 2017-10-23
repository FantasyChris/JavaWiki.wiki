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