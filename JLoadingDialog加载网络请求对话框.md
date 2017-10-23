## 使用方法
```java
//显示默认对话框（默认水平显示）
JLoadingDialog.with(this).show();
//取消显示的对话框（setCanceled(false)时必须手动调用）
JLoadingDialog.with(this).dismiss();
```
## 最全方法用法
```
 JLoadingDialog.with(this)
      .setCanceled(false) //设置手动不可取消
      .setOrientation(JLoadingDialog.HORIZONTAL) //设置显示方式（水平或者垂直）
      .setBackgroundColor(Color.parseColor("#aa000000"))//设置对话框背景
      .setMessageColor(Color.WHITE)//设置消息字体颜色
      .setMessage("我正在加载中...")//设置消息文本
      .show();//显示对话框
```
