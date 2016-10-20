# 底部导航实现

### 知识点
1. LinearLayout的使用
2. RadioGroup的使用
3. RadioButton的使用
4. FrameLayout的使用
5. Fragment的使用

### 效果图

![截图](https://github.com/BruceAnda/SVMPro_V2/blob/master/screenshot/chapter2/pic.png)

### 实现过程
###### 主界面布局实现
布局
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context="smv.lovearthstudio.com.svmpro_v2.activity.main.MainActivity">

    <!-- 内容区域 -->
    <FrameLayout
        android:id="@+id/fl_content"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />

    <!-- 底部导航 -->
    <RadioGroup
        android:id="@+id/bottom_tabs"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="@drawable/tab_bg"
        android:orientation="horizontal">

        <RadioButton
            android:id="@+id/tab_samping"
            style="@style/TabBottomStyle"
            android:drawableTop="@drawable/tab_samping_selector"
            android:text="@string/simping" />

        <RadioButton
            android:id="@+id/tab_train"
            style="@style/TabBottomStyle"
            android:drawableTop="@drawable/tab_train_selector"
            android:text="@string/train" />

        <RadioButton
            android:id="@+id/tab_forecast"
            style="@style/TabBottomStyle"
            android:drawableTop="@drawable/tab_predict_selector"
            android:text="@string/forecast" />

        <RadioButton
            android:id="@+id/tab_setting"
            style="@style/TabBottomStyle"
            android:drawableTop="@drawable/tab_setting_selector"
            android:text="@string/setting" />
    </RadioGroup>
</LinearLayout>
```
字符串常量（src-->main-->res-->values-->string.xml）
```xml
<!-- tabs -->
    <string name="simping">采样</string>
    <string name="train">训练</string>
    <string name="predict">预测</string>
    <string name="setting">设置</string>
```
样式（src-->main-->res-->values-->style.xml）
```xml
 <!-- tab的样式 -->
    <style name="TabBottomStyle">
        <item name="android:layout_width">0dp</item>
        <item name="android:layout_height">wrap_content</item>
        <item name="android:layout_weight">1</item>
        <item name="android:button">@null</item>
        <item name="android:gravity">center</item>
        <item name="android:layout_gravity">center</item>
        <item name="android:padding">5dp</item>
        <item name="android:drawablePadding">5dp</item>
        <item name="android:textColor">@drawable/tab_text_selector</item>
    </style>

    <!-- 文本选择的样式 -->
    <style name="TvSelectStyle">
        <item name="android:layout_width">match_parent</item>
        <item name="android:layout_height">50dp</item>
        <item name="android:gravity">center_vertical</item>
        <item name="android:drawableRight">@mipmap/array</item>
        <item name="android:paddingLeft">10dp</item>
        <item name="android:paddingRight">10dp</item>
    </style>
```
选择器（{src-->main-->res-->drawable-->tab_samping_selector.xml,
src-->main-->res-->drawable-->tab_train_selector.xml,
src-->main-->res-->drawable-->tab_predict_selector.xml,
src-->main-->res-->drawable-->tab_setting_selector.xml,
src-->main-->res-->drawable-->tab_text_selector.xml}）
```xml

```
###### Java代码编写
