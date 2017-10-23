## 功能：
* 支持显示行号
* 支持显示Log所在函数名称
* 支持无Tag快捷打印
* 支持JSON字符串解析打印
* 支持XML字符串解析打印
* 支持List集合解析打印
* 支持Map集合解析打印
* 支持无限长字符串打印，无Logcat4000字符限制
* 支持设置全局Tag
* 支持设置是否显示线程信息
* 支持设置显示日志

## 使用步骤
1.在Application中初始化JLog
```java
JFrame.initJLog();
```
2.你如果还要设置参数可以
```java
JFrame.initJLog()//初始化JLog
      .setTag("Test")//设置全局tag
      .setShowThreadInfo(false)//是否开启线程信息显示，默认true
      .setDebug(false);//是否显示日志，默认true，发布时最好关闭
```
3.JLog具体功能使用
```java
JLog.v("jlog用法展示");
JLog.v("tag","jlog用法展示");
JLog.d("");
JLog.e("");
JLog.i("");
JLog.w("");
JLog.wtf("");
JLog.list(list集合);
JLog.map(map集合);
JLog.json(json字符串);
JLog.xml(xml字符串);
JLog.getFormatLog();//获取格式化后的完整打印信息
```
