# 设置页面实现

### 知识点

1. ListView多项选择，完成特征值得选择

### 运行效果图

![](https://github.com/BruceAnda/SVMPro_V2/blob/master/screenshot/chapter6/pic.png)

### 编码实现

###### 布局实现
布局（src/main/res/layout/fragment_setting.xml）
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context="smv.lovearthstudio.com.svmpro_v2.fragment.SettingFragment">

    <TextView
        android:id="@+id/tv_select_sensorhz"
        style="@style/TvSelectStyle"
        android:text="传感器采样频率:32HZ" />

    <View style="@style/Line" />

    <TextView
        android:id="@+id/tv_select_features"
        style="@style/TvSelectStyle"
        android:text="当前特征数:19" />

    <View style="@style/Line" />

</LinearLayout>
```

###### 逻辑代码实现
java代码（src/main/java/smv/lovearthstudio/com/svmpro_v2/fragment/SettingFragment.java，
src/main/java/smv/lovearthstudio/com/svmpro_v2/activity/other/setting/SensitActivity.java，
src/main/java/smv/lovearthstudio/com/svmpro_v2/activity/other/setting/FeaturesListActivity.java）
```java
package smv.lovearthstudio.com.svmpro_v2.fragment;


import android.content.Intent;
import android.content.SharedPreferences;
import android.os.Bundle;
import android.support.v4.app.Fragment;
import android.text.TextUtils;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.TextView;

import smv.lovearthstudio.com.svmpro_v2.R;
import smv.lovearthstudio.com.svmpro_v2.activity.other.setting.FeaturesListActivity;
import smv.lovearthstudio.com.svmpro_v2.activity.other.setting.SensitActivity;

import static android.content.Context.MODE_PRIVATE;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.CODE_REQUST_FEATURES_LIST;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.CODE_REQUST_SENSORHZ_LIST;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.CODE_RESULT_OK;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.FILE_SHAREDPERFERENCES;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.sensit;

/**
 * A simple {@link Fragment} subclass.
 */
public class SettingFragment extends Fragment implements View.OnClickListener {

    private TextView mTvSelectSensorHz, mTvSelectFeatures;
    private View view;
    private SharedPreferences mSharedPreferences;

    public SettingFragment() {
        // Required empty public constructor
    }


    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        view = inflater.inflate(R.layout.fragment_setting, container, false);
        init();
        return view;
    }

    private void init() {
        findView();
        setListener();
        initSharedPerferences();
        initData();
    }

    private void initData() {
        mTvSelectSensorHz.setText("传感器采样频率:" + mSharedPreferences.getString("sensorhz", "32HZ"));

    }

    int currentFeaturesNum;

    private void initSharedPerferences() {
        mSharedPreferences = getActivity().getSharedPreferences(FILE_SHAREDPERFERENCES, MODE_PRIVATE);
        String featuresSelected = mSharedPreferences.getString("featuresSelected", "");
        String[] split = featuresSelected.split(",");
        for (int i = 0; i < split.length; i++) {
            String[] strings = split[i].split(":");
            if (Boolean.parseBoolean(strings[1])) {
                currentFeaturesNum++;
            }
        }
        mTvSelectFeatures.setText("当前特征数:" + currentFeaturesNum);
    }

    private void setListener() {
        mTvSelectSensorHz.setOnClickListener(this);
        mTvSelectFeatures.setOnClickListener(this);
    }

    private void findView() {
        mTvSelectSensorHz = (TextView) view.findViewById(R.id.tv_select_sensorhz);
        mTvSelectFeatures = (TextView) view.findViewById(R.id.tv_select_features);
    }

    @Override
    public void onClick(View v) {
        switch (v.getId()) {
            case R.id.tv_select_sensorhz:
                startActivityForResult(new Intent(getActivity(), SensitActivity.class), CODE_REQUST_SENSORHZ_LIST);
                break;
            case R.id.tv_select_features:
                startActivityForResult(new Intent(getActivity(), FeaturesListActivity.class), CODE_REQUST_FEATURES_LIST);
                break;
        }
    }

    @Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (requestCode == CODE_REQUST_SENSORHZ_LIST && resultCode == CODE_RESULT_OK) {
            String sensorhz = data.getStringExtra("sensorhz");
            if (!TextUtils.isEmpty(sensorhz)) {
                mSharedPreferences.edit().putString("sensorhz", sensorhz).commit();
                mTvSelectSensorHz.setText("传感器采样频率:" + sensorhz);
                sensit = sensorhz;
            }
        }
        if (requestCode == CODE_REQUST_FEATURES_LIST && resultCode == CODE_RESULT_OK) {
            String featureNum = data.getStringExtra("featureNum");
            if (!TextUtils.isEmpty(featureNum)) {
                mTvSelectFeatures.setText("当前特征数:" + featureNum);
            }
        }
    }
}
```
```java
package smv.lovearthstudio.com.svmpro_v2.activity.other.setting;

import android.app.ListActivity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.ArrayAdapter;
import android.widget.ListView;

import smv.lovearthstudio.com.svmpro_v2.R;

import static smv.lovearthstudio.com.svmpro_v2.util.Util.CODE_RESULT_OK;

public class SensitActivity extends ListActivity {

    private String[] sersorHZ;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        sersorHZ = getResources().getStringArray(R.array.SensorHZ);
        setListAdapter(new ArrayAdapter<String>(this, android.R.layout.simple_list_item_1, sersorHZ));
    }

    @Override
    protected void onListItemClick(ListView l, View v, int position, long id) {
        Intent intent = new Intent();
        intent.putExtra("sensorhz", sersorHZ[position]);
        setResult(CODE_RESULT_OK, intent);
        finish();
    }
}
```
```java
package smv.lovearthstudio.com.svmpro_v2.activity.other.setting;

import android.app.Activity;
import android.content.Intent;
import android.content.SharedPreferences;
import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.AdapterView;
import android.widget.BaseAdapter;
import android.widget.Button;
import android.widget.CheckBox;
import android.widget.ListView;
import android.widget.TextView;

import smv.lovearthstudio.com.svmpro_v2.R;

import static smv.lovearthstudio.com.svmpro_v2.util.Util.CODE_RESULT_OK;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.FILE_SHAREDPERFERENCES;
import static smv.lovearthstudio.com.svmpro_v2.util.Util.selectFeatures;

public class FeaturesListActivity extends Activity implements View.OnClickListener, AdapterView.OnItemClickListener {

    private TextView mTvShowSelectNum;
    private Button mBtnSelectAll, mBtnCancelSelectAll, mBtnDeleteAll, mBtnFinish;
    private ListView mFreaturesList;
    String[] mFreatures;
    LayoutInflater inflater;
    private int currentCheckNum;
    private SharedPreferences mSharedPreferences;
    private String featuresSelected;
    private MyFeaturesAdapter adapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_features_list);
        mFreatures = getResources().getStringArray(R.array.Features);
        inflater = LayoutInflater.from(this);
        init();
    }

    private void init() {
        findView();
        initSharedPreferences();
        setListener();
        setData();
    }

    private void initSharedPreferences() {
        mSharedPreferences = getSharedPreferences(FILE_SHAREDPERFERENCES, MODE_PRIVATE);
        featuresSelected = mSharedPreferences.getString("featuresSelected", "");
        String[] split = featuresSelected.split(",");
        for (String s : split) {
            String[] feature = s.split(":");
            selectFeatures.put(Integer.parseInt(feature[0]), Boolean.parseBoolean(feature[1]));
        }
        for (int i = 0; i < selectFeatures.size(); i++) {
            if (selectFeatures.get(i)) {
                currentCheckNum++;
            }
        }
    }

    private void findView() {
        mTvShowSelectNum = (TextView) findViewById(R.id.tv_show_select_num);
        mBtnSelectAll = (Button) findViewById(R.id.btn_select_all);
        mBtnCancelSelectAll = (Button) findViewById(R.id.btn_cancel_select_all);
        mBtnDeleteAll = (Button) findViewById(R.id.btn_delete_select_all);
        mBtnFinish = (Button) findViewById(R.id.btn_finish);
        mFreaturesList = (ListView) findViewById(R.id.features_list);
    }

    private void setListener() {
        mBtnSelectAll.setOnClickListener(this);
        mBtnCancelSelectAll.setOnClickListener(this);
        mBtnDeleteAll.setOnClickListener(this);
        mBtnFinish.setOnClickListener(this);
        mFreaturesList.setOnItemClickListener(this);
    }

    private void setData() {
        mTvShowSelectNum.setText("已选中" + currentCheckNum + "项");
        adapter = new MyFeaturesAdapter();
        mFreaturesList.setAdapter(adapter);
    }

    @Override
    public void onClick(View v) {
        switch (v.getId()) {
            case R.id.btn_select_all:
                selectAll();
                break;
            case R.id.btn_cancel_select_all:
                cancelSelectAll();
                break;
            case R.id.btn_delete_select_all:
                deleteSelectAll();
                break;
            case R.id.btn_finish:
                back();
                break;
        }
    }

    private void selectAll() {
        for (int i = 0; i < 19; i++) {
            selectFeatures.put(i, true);
            dataChange();
            currentCheckNum = selectFeatures.size();
        }
    }

    private void dataChange() {
        mTvShowSelectNum.setText("已选中" + currentCheckNum + "项");
        adapter.notifyDataSetChanged();
    }

    private void cancelSelectAll() {
        for (int i = 0; i < 19; i++) {
            //mSelectFeatures.put(i, !mSelectFeatures.get(i));
            if (selectFeatures.get(i)) {
                currentCheckNum--;
            } else {
                currentCheckNum++;
            }
            selectFeatures.put(i, !selectFeatures.get(i));
            dataChange();
        }
    }

    private void deleteSelectAll() {
        for (int i = 0; i < 19; i++) {
            selectFeatures.put(i, false);
            currentCheckNum = 0;
            dataChange();
        }
    }

    private void back() {
        saveToSharedPreferences();
        Intent intent = new Intent();
        intent.putExtra("featureNum", String.valueOf(currentCheckNum));
        setResult(CODE_RESULT_OK, intent);
        finish();
    }

    private void saveToSharedPreferences() {
        StringBuffer stringBuffer = new StringBuffer();
        for (int i = 0; i < selectFeatures.size(); i++) {
            stringBuffer.append(i + ":" + selectFeatures.get(i) + ",");
        }
        featuresSelected = stringBuffer.substring(0, stringBuffer.lastIndexOf(","));
        mSharedPreferences.edit().putString("featuresSelected", featuresSelected).commit();
    }

    @Override
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        ViewHolder holder = (ViewHolder) view.getTag();
        holder.cbFeature.toggle();
        selectFeatures.put(position, holder.cbFeature.isChecked());
        if (holder.cbFeature.isChecked()) {
            currentCheckNum++;
        } else {
            currentCheckNum--;
        }
        mTvShowSelectNum.setText("已选中" + currentCheckNum + "项");
    }

    class MyFeaturesAdapter extends BaseAdapter {

        @Override
        public int getCount() {
            return mFreatures.length;
        }

        @Override
        public String getItem(int position) {
            return mFreatures[position];
        }

        @Override
        public long getItemId(int position) {
            return position;
        }

        @Override
        public View getView(int position, View convertView, ViewGroup parent) {
            ViewHolder viewHolder = null;
            if (convertView == null) {
                viewHolder = new ViewHolder();
                convertView = inflater.inflate(R.layout.features_list_item, null);
                viewHolder.tvFeature = (TextView) convertView.findViewById(R.id.tv_feature);
                viewHolder.cbFeature = (CheckBox) convertView.findViewById(R.id.cb_feature);
                convertView.setTag(viewHolder);
            } else {
                viewHolder = (ViewHolder) convertView.getTag();
            }
            viewHolder.tvFeature.setText(mFreatures[position]);
            viewHolder.cbFeature.setChecked(selectFeatures.get(position));
            return convertView;
        }

    }

    class ViewHolder {
        TextView tvFeature;
        CheckBox cbFeature;
    }
}
```
###### 至此设置界面完成！