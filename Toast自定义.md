
## 使用方法
```java

JToast.error("错误的提示语！");
           
JToast.success("成功的提示语！");

JToast.warning("警告的提示语！");

JToast.info("信息提示的提示语！");

JToast.normal("默认的提示语！");
//自定义默认状态的图标
JToast.normal("success！！", JOutMethodUtils.getDrawable(R.mipmap.currerror));
//自定义吐司的图标、颜色、显示时间           
JToast.custom("自定义！！！",R.mipmap.error2, Color.RED,Color.WHITE, Toast.LENGTH_SHORT);
              
```