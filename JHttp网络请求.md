
## 1、如何初始化 JHttp 引擎？
自定义引擎案例含文件上传下载：
[AsyncHttpEngine](https://github.com/haoxiongqin/EasyFrame_master/blob/master/app/src/main/java/com/wujing/easyframe/http/AsyncHttpEngine.java)
[OkHttpEngine](https://github.com/haoxiongqin/EasyFrame_master/blob/master/app/src/main/java/com/wujing/easyframe/http/OkHttpEngine.java)
[VolleyEngine](https://github.com/haoxiongqin/EasyFrame_master/blob/master/app/src/main/java/com/wujing/easyframe/http/VolleyEngine.java)
[XutilsEngine](https://github.com/haoxiongqin/EasyFrame_master/blob/master/app/src/main/java/com/wujing/easyframe/http/XutilsEngine.java)
```java
public class App extends JApplication {
    @Override
    public void onCreate() {
        super.onCreate();
        /**
             初始化网络请求的引擎,在这里可以一行代码切换，避免更换网络框架麻烦的问题
             提供三种常见框架的简单案例：（你也可以按照例子自己实现）
             AsyncHttpEngine、OkHttpEngine、VolleyEngine、XutilsEngine
         */
        JFrame.initJHttp(new AsyncHttpEngine());
    }
}
```
## 2、调用网络请求
```
/**
 * 调用 网络请求 get方法
 * @param url 请求url
 * @param params 参数，没有可以传一个空集合 or null
 * @param HttpCallBack<T> 回调接口，T 为你想返回的类型（String or entity）
 *         传入String 返回类型就是String
 *         传入你的实体类，就会自动解析为你的实体类（这个代码需要在Http引擎中实现）
 */
 JHttp.obtain().get(url, params , new HttpCallBack<String>() {
            @Override
            public void onSuccess(String result) {   
            }

            @Override
            public void onFailed(String error) {  
            }
        });
```
## 3、自定义Http引擎
```
//实现IHttpEngine 后，你可以在里面尽情发挥，亦可以参照上面初始化时提供的几种例子进行实现
public class CustomHttpEngine implements IHttpEngine {
    @Override
    public void get(String url, Map<String, Object> params, HttpCallBack callBack) {
        //在这里调用第三方库的get请求方法，同时亦可以进行返回结果解析，完全独立出来，不用担心以前的耦合问题了
    }
    @Override
    public void otherGet(String url, Map<String, Object> params, HttpCallBack callBack) {
        //提供你们想要的其他get请求方法
    }
    @Override
    public void post(String url, Map<String, Object> params, HttpCallBack callBack) {
       //在这里调用第三方库的get请求方法，同时亦可以进行返回结果解析，完全独立出来，不用担心以前的耦合问题了
    }
    @Override
    public void otherPost(String url, Map<String, Object> params, HttpCallBack callBack) {
        //提供你们想要的其他post请求方法
    }
}
```
## 4、公用方法
```
 //获取类型,我们在进行json解析时，并不知道是什么类型，那么通过这个方法获取吧！
 Class<?> cls= XHttp.analysisClassInfo(callBack);
```