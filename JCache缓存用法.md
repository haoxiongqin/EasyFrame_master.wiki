
## 1、它可以缓存什么东西
普通的字符串、Bitmap、Drawable、Serializable的java对象、byte数据。

## 2、它在android中可以用在哪些场景？
* 1、替换SharePreference当做配置文件
* 2、可以缓存网络请求数据(缓存请求的网络内容[json]，设置一定时间后自动失效，重新请求新的数据，提高用户体验，减少服务器压力！)
* 3、你有过你想保存各种实体类，建议结合json字符串保存，效果更佳
* 4、缓存图片、实体类.....


## 3、如何使用 JCache？

```java
JCachemCache = JCache.get(this);

//添加数据,value可以为不同类型，自己举一反三
mCache.put("key", "value");
//如果超过你设定的时间后，去获取这个key，将返回null
mCache.put("key", "value", 10);//保存10秒
mCache.put("key", "value", ACache.TIME_DAY);//保存一天

//获取数据
String value = mCache.getAsString("key");
byte[] value = mCache.getAsBinary("key");
Object value = mCache.getAsObject("key");
Bitmap value = mCache.getAsBitmap("key");
Drawable value = mCache.getAsDrawable("key");

```
