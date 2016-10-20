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
布局(src/main/res/layout/activity_main.xml)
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
字符串常量（src/main/res/values/strings.xml）
```xml
<!-- tabs -->
    <string name="simping">采样</string>
    <string name="train">训练</string>
    <string name="predict">预测</string>
    <string name="setting">设置</string>
```
样式（src/main/res/values/styles.xml）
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
选择器（{src/main/res/drawable/tab_samping_selector.xml,
src/main/res/drawable/tab_train_selector.xml,
src/main/res/drawable/tab_predict_selector.xml,
src/main/res/drawable/tab_setting_selector.xml,
src/main/res/drawable/tab_text_selector.xml}）
```xml
<?xml version="1.0" encoding="utf-8"?>
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">

    <item android:drawable="@drawable/tab_simping_press" android:state_checked="true" />
    <item android:drawable="@drawable/tab_simping_normal" />
</selector>

<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">

    <item android:drawable="@drawable/tab_train_press" android:state_checked="true" />
    <item android:drawable="@drawable/tab_train_normal" />
</selector>

<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">

    <item android:drawable="@drawable/tab_predict_press" android:state_checked="true" />
    <item android:drawable="@drawable/tab_predict_normal" />
</selector>

<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">

    <item android:drawable="@drawable/tab_setting_press" android:state_checked="true" />
    <item android:drawable="@drawable/tab_setting_normal" />
</selector>

<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">

    <item android:color="@color/tabTextChecked" android:state_checked="true" />
    <item android:color="@color/tabTextNormal" />
</selector>
```
tab背景使用shape完成（src/main/res/drawable/tab_bg.xml）
```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle">

    <solid android:color="@color/tabBg" />
    <stroke
        android:width="@dimen/stokeWidth"
        android:color="@color/tabBgStroke" />
</shape>
```
颜色（src/main/res/values/colors.xml）
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="colorPrimary">#3F51B5</color>
    <color name="colorPrimaryDark">#303F9F</color>
    <color name="colorAccent">#FF4081</color>

    <!-- Tab Bg Color -->
    <color name="tabBg">#f7f7f7</color>
    <color name="tabBgStroke">#eee</color>

    <!-- Tab Text Color -->
    <color name="tabTextNormal">#B5B5B5</color>
    <color name="tabTextChecked">#00FF00</color>
</resources>
```
###### Java代码编写
新建四个Fragment用来显示四个不同的页面
java代码（{src/main/java/smv/lovearthstudio/com/svmpro_v2/activity/main/MainActivity.java，
src/main/java/smv/lovearthstudio/com/svmpro_v2/fragment/SimpingFragment.java，
src/main/java/smv/lovearthstudio/com/svmpro_v2/fragment/TrainFragment.java，
src/main/java/smv/lovearthstudio/com/svmpro_v2/fragment/PredictFragment.java，
src/main/java/smv/lovearthstudio/com/svmpro_v2/fragment/SettingFragment.java}）
```java
package smv.lovearthstudio.com.svmpro_v2.activity.main;

import android.Manifest;
import android.content.DialogInterface;
import android.content.SharedPreferences;
import android.content.pm.PackageManager;
import android.os.Build;
import android.os.Bundle;
import android.support.v4.app.ActivityCompat;
import android.support.v4.content.ContextCompat;
import android.support.v7.app.AlertDialog;
import android.support.v7.app.AppCompatActivity;
import android.text.TextUtils;
import android.widget.RadioGroup;

import java.io.File;

import smv.lovearthstudio.com.svmpro_v2.R;
import smv.lovearthstudio.com.svmpro_v2.fragment.PredictFragment;
import smv.lovearthstudio.com.svmpro_v2.fragment.SettingFragment;
import smv.lovearthstudio.com.svmpro_v2.fragment.SimpingFragment;
import smv.lovearthstudio.com.svmpro_v2.fragment.TrainFragment;

import static smv.lovearthstudio.com.svmpro_v2.util.Util.FILE_SHAREDPERFERENCES;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.MODEL_FILE_DIR;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.PREDICT_FILE_DIR;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.RANGE_FILE_DIR;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.SCALE_FILE_DIR;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.TRAIN_FILE_DIR;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.selectFeatures;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.sensit;

/**
 * 整个程序的主界面逻辑
 */
public class MainActivity extends AppCompatActivity implements RadioGroup.OnCheckedChangeListener {

    private static final int MY_PERMISSIONS_REQUEST_READ_CONTACTS = 1;
    RadioGroup mBottomTabs;
    private SharedPreferences mSharedPreferences;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 检查权限
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            // Here, thisActivity is the current activity
            if (ContextCompat.checkSelfPermission(this,
                    Manifest.permission.WRITE_EXTERNAL_STORAGE)
                    != PackageManager.PERMISSION_GRANTED) {

                // Should we show an explanation?
                if (ActivityCompat.shouldShowRequestPermissionRationale(this,
                        Manifest.permission.WRITE_EXTERNAL_STORAGE)) {

                    // Show an expanation to the user *asynchronously* -- don't block
                    // this thread waiting for the user's response! After the user
                    // sees the explanation, try again to request the permission.

                } else {

                    // No explanation needed, we can request the permission.

                    ActivityCompat.requestPermissions(this,
                            new String[]{Manifest.permission.WRITE_EXTERNAL_STORAGE},
                            MY_PERMISSIONS_REQUEST_READ_CONTACTS);

                    // MY_PERMISSIONS_REQUEST_READ_CONTACTS is an
                    // app-defined int constant. The callback method gets the
                    // result of the request.
                }
            } else {
                init();
            }
        } else {
            init();
        }
    }

    @Override
    public void onRequestPermissionsResult(int requestCode,
                                           String permissions[], int[] grantResults) {
        switch (requestCode) {
            case MY_PERMISSIONS_REQUEST_READ_CONTACTS: {
                // If request is cancelled, the result arrays are empty.
                if (grantResults.length > 0
                        && grantResults[0] == PackageManager.PERMISSION_GRANTED) {

                    // permission was granted, yay! Do the
                    // contacts-related task you need to do.
                    init();

                } else {

                    // permission denied, boo! Disable the
                    // functionality that depends on this permission.
                    new AlertDialog.Builder(MainActivity.this).setTitle("提示!").setMessage("请赋予权限!").setPositiveButton("确定", new DialogInterface.OnClickListener() {
                        @Override
                        public void onClick(DialogInterface dialog, int which) {
                            ActivityCompat.requestPermissions(MainActivity.this,
                                    new String[]{Manifest.permission.WRITE_EXTERNAL_STORAGE},
                                    MY_PERMISSIONS_REQUEST_READ_CONTACTS);
                        }
                    }).show();
                }
                return;
            }

            // other 'case' lines to check for other
            // permissions this app might request
        }
    }

    /**
     * 初始化操作
     */
    private void init() {
        mBottomTabs = (RadioGroup) findViewById(R.id.bottom_tabs);
        mBottomTabs.setOnCheckedChangeListener(this);

        mBottomTabs.check(R.id.tab_samping);

        createDirs();

        initSensit();
    }

    /**
     * 初始化传感器采样频率
     */
    private void initSensit() {
        mSharedPreferences = getSharedPreferences(FILE_SHAREDPERFERENCES, MODE_PRIVATE);
        sensit = mSharedPreferences.getString("sensorhz", "32HZ");
        readSelectFeatures();
    }

    /**
     * 读取特征值
     */
    private void readSelectFeatures() {
        String featuresSelected = mSharedPreferences.getString("featuresSelected", "");
        if (TextUtils.isEmpty(featuresSelected)) {
            StringBuilder stringBuilder = new StringBuilder();
            for (int i = 0; i < 19; i++) {
                stringBuilder.append(i + ":true,");
            }
            featuresSelected = stringBuilder.substring(0, stringBuilder.lastIndexOf(","));
            mSharedPreferences.edit().putString("featuresSelected", featuresSelected).commit();
        }
        String[] split = featuresSelected.split(",");
        for (int i = 0; i < split.length; i++) {
            String[] feature = split[i].split(":");
            selectFeatures.put(Integer.parseInt(feature[0]), Boolean.parseBoolean(feature[1]));
        }
    }

    /**
     * 创建文件目录
     */
    private void createDirs() {
        File trainDir = new File(TRAIN_FILE_DIR);
        if (!trainDir.exists()) {
            trainDir.mkdirs();
        }
        File rangeDir = new File(RANGE_FILE_DIR);
        if (!rangeDir.exists()) {
            rangeDir.mkdirs();
        }
        File scaleDir = new File(SCALE_FILE_DIR);
        if (!scaleDir.exists()) {
            scaleDir.mkdirs();
        }
        File modelDir = new File(MODEL_FILE_DIR);
        if (!modelDir.exists()) {
            modelDir.mkdirs();
        }
        File predictDir = new File(PREDICT_FILE_DIR);
        if (!predictDir.exists()) {
            predictDir.mkdirs();
        }
    }

    /**
     * 当底部的tab选择改变后会调用此方法
     *
     * @param group
     * @param checkedId
     */
    public void onCheckedChanged(RadioGroup group, int checkedId) {
        switch (checkedId) {
            case R.id.tab_samping:  // tab_simping_normal
                setTitle(getString(R.string.simping));
                getSupportFragmentManager()
                        .beginTransaction()
                        .replace(R.id.fl_content, new SimpingFragment())
                        .commit();
                break;
            case R.id.tab_train:    // tab_train_normal
                setTitle(getString(R.string.train));
                getSupportFragmentManager()
                        .beginTransaction()
                        .replace(R.id.fl_content, new TrainFragment())
                        .commit();
                break;
            case R.id.tab_forecast:     // tab_predict_normal
                setTitle(getString(R.string.predict));
                getSupportFragmentManager()
                        .beginTransaction()
                        .replace(R.id.fl_content, new PredictFragment())
                        .commit();
                break;
            case R.id.tab_setting:      // tab_setting_normal
                setTitle(getString(R.string.setting));
                getSupportFragmentManager()
                        .beginTransaction()
                        .replace(R.id.fl_content, new SettingFragment())
                        .commit();
                break;
        }
    }
}
```
###### 至此主界面已经搭建完成happy一下！
