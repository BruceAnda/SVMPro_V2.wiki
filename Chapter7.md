# 扩展 给项目加上splash和登录注册（赠送内容）

### 知识点

1. Android 动画的使用
2. 在Android项目中使用别人写好的model

### 运行效果图

![](https://github.com/BruceAnda/SVMPro_V2/blob/master/screenshot/chapter7/pic.png)

### 编码实现

###### 布局实现
布局（src/main/res/layout/activity_splash.xml）
```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/fl_splash"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@mipmap/splash"
    tools:context="smv.lovearthstudio.com.svmpro_v2.activity.splash.SplashActivity">

</FrameLayout>
```

###### 逻辑代码实现
java代码（src/main/java/smv/lovearthstudio/com/svmpro_v2/activity/splash/SplashActivity.java）
```java
package smv.lovearthstudio.com.svmpro_v2.activity.splash;

import android.app.Activity;
import android.content.Intent;
import android.os.Bundle;
import android.view.WindowManager;
import android.view.animation.AlphaAnimation;
import android.view.animation.Animation;
import android.widget.FrameLayout;

import com.lovearthstudio.duasdk.Dua;
import com.lovearthstudio.duaui.DuaActivityLogin;

import org.greenrobot.eventbus.EventBus;
import org.greenrobot.eventbus.Subscribe;
import org.greenrobot.eventbus.ThreadMode;

import smv.lovearthstudio.com.svmpro_v2.R;
import smv.lovearthstudio.com.svmpro_v2.activity.main.MainActivity;

public class SplashActivity extends Activity {

    FrameLayout mFlSplash;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_splash);
        getWindow().setFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN, WindowManager.LayoutParams.FLAG_FULLSCREEN);
        EventBus.getDefault().register(this);
        setContentView(R.layout.activity_splash);

        init();
    }

    private void init() {
        findView();
        initAndPlayAnimator();
    }

    private void findView() {
        mFlSplash = (FrameLayout) findViewById(R.id.fl_splash);
    }

    /**
     * 初始化动画,并播放动画
     */
    private void initAndPlayAnimator() {
        AlphaAnimation alphaAnimation = new AlphaAnimation(0.0F, 1.0F);
        alphaAnimation.setDuration(2000);

        alphaAnimation.setAnimationListener(new Animation.AnimationListener() {
            @Override
            public void onAnimationStart(Animation animation) {

            }

            @Override
            public void onAnimationEnd(Animation animation) {
                /**
                 * 动画播放结束后处理逻辑
                 * 进入Guide或main
                 */
                // selectPager();
                enterMain();
            }

            @Override
            public void onAnimationRepeat(Animation animation) {

            }
        });
        mFlSplash.startAnimation(alphaAnimation);
    }

    private void selectPager() {
        Dua.DuaUser duaUser = Dua.getInstance().getCurrentDuaUser();
        if (duaUser.logon) {
            enterMain();
        } else {
            startActivityForResult(new Intent(this, DuaActivityLogin.class), 10086);
        }
        finish();
    }

    private void enterMain() {
        startActivity(new Intent(this, MainActivity.class));
        finish();
    }

    @Subscribe(threadMode = ThreadMode.MAIN)
    public void onMessageEvent(String operator) {
        if (operator.equals(DuaActivityLogin.LOGIN_SUCCESS)) {
            enterMain();
        }
    }
}
```
###### 至此splash界面完成！