简单实用的页面状态统一管理 ，加载中、无网络、无数据、出错等状态的随意切换

## 使用方法

#### 1、包裹并替换内容元素
```java
//包裹并替换内容元素：这种方法不一定兼容各种场景，如果不行请用第二种方法
JLoadingView LoadingView = JLoadingView.wrap(this);

//第二种方法
<com.wujing.easyframe.widget.loadingview.JLoadingView 
    android:id="@+id/loading_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    这里包裹你的布局文件

</com.wujing.easyframe.widget.loadingview.JLoadingView>
```
#### 页面自定义

* 注意事项

1、 `在自定义无网络界面和加载失败界面时的<点击重试>按钮，可以不限控件类型，但是必须id引用<android:id="@id/jloading_retry">`

2、 `如果你没有设置指定的jloading_retry为id，那么系统默认为点击整个view为回调事件`

```
第一种方法：在Application中全局自定义：

JFrame.initJLoadingView()
      .setErrorViewResId("R.layout.xx")
      .setEmptyViewResId("R.layout.xx")
      .setLoadingViewResId("R.layout.xx")
      .setNoNetworkViewResId("R.layout.xx");

第二种方法：在布局文件中自定义：（全局就配置成style调用，局部就直接使用就行）

<com.wujing.easyframe.widget.loadingview.JLoadingView 
    android:id="@+id/jloading_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    app:emptyView="自定义空布局"
    app:errorView="自定义错误布局"
    app:loadingView="自定义加载布局"
    app:noNetworkView="自定义无网络布局">
```

#### 页面状态切换方法调用
```java
//显示空布局
jLoadingView.showEmpty();
//显示加载中布局
jLoadingView.showLoading();
//显示内容
jLoadingView.showContent();
//显示加载错误布局
jLoadingView.showError();
//显示无网络布局
jLoadingView.showNoNetwork();
//重新加载回调
jLoadingView.setOnRetryClickListener(new View.OnClickListener() {
   @Override
   public void onClick(View v) {
      JToast.success("重新加载");
      jLoadingView.showLoading();
      }
   });
```