# EasyFrame — 快速集成开发框架

## 使用步骤 

#### Step 1.依赖JFrame
Gradle 
```groovy
dependencies{
    compile 'com.wujing.jframe:jframe:+'
}
```
或者引用本地lib
```groovy
compile project(':jframe')
```
#### Step 2.初始化JFrame
* 方法一： 让自己的Application继承JApplication
 
在AndroidManifest.xml中声明自定义的Application

```java
public class App extends JApplication {
    @Override
    public void onCreate() {
        super.onCreate();
        
    }
}
```
* 方法二： 如果你不继承JApplication则在你的Application里初始化

```java
JFrame.init(this);
```

#### Step 3.UI继承

#### JActivity
项目的Activity可直接继承JActivity,子类Activity必须实现这三个方法：
```java
 //返回布局文件id
 int getLayoutId();
 //初始化数据
 void initData();
 //初始化布局文件
 void initView();
```

#### JFragment
项目的Fragment可直接继承JFragment，子类Fragment必须实现这三个方法：
```java
 //返回布局文件id
 int getLayoutId();
 //初始化数据
 void initData();
 //初始化布局文件
 void initView();
```
