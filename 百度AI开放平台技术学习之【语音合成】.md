### 1.成为开发者
###### 登录http://ai.baidu.com注册成为百度开发者

### 2.创建应用

### 3.获取密钥

### 4.启动开发


```
package com.ycj.ai.speech;

import com.baidu.aip.speech.AipSpeech;
import com.baidu.aip.speech.TtsResponse;
import com.baidu.aip.util.Util;
import org.json.JSONObject;

import java.io.IOException;

/**
 * @author changjin.yuan
 * @Date 2018/11/14 10:46
 */

public class Sample {


    //设置APPID/AK/SK
    public static final String APP_ID = "14797163";
    public static final String API_KEY = "n1PO2xfZMLetI8spnKa41G8E";
    public static final String SECRET_KEY = "iIj76NA7hkFGMPb1FaV3KMv3asj4S8FV";

    public static void main(String[] args) {
        // 初始化一个AipSpeech
        AipSpeech client = new AipSpeech(APP_ID, API_KEY, SECRET_KEY);

        // 可选：设置网络连接参数
        client.setConnectionTimeoutInMillis(2000);
        client.setSocketTimeoutInMillis(60000);

        // 可选：设置代理服务器地址, http和socket二选一，或者均不设置
        //client.setHttpProxy("proxy_host", proxy_port);
        //client.setSocketProxy("proxy_host", proxy_port);

        // 可选：设置log4j日志输出格式，若不设置，则使用默认配置
        // 也可以直接通过jvm启动参数设置此环境变量
        System.setProperty("aip.log4j.conf", "/log4j.properties");

        Sample sample = new Sample();

        // 调用语音识别
        //sample.asr(client);

        //  调用语音合成
        sample.synthesis(client);

    }

    /**
     * 语音识别
     * @param client
     */
    public void asr(AipSpeech client)
    {
        // 对本地语音文件进行识别
        String path = "C:\\data\\16k.wav";
        JSONObject asrRes = client.asr(path, "pcm", 16000, null);
        System.out.println(asrRes);

        // 对语音二进制数据进行识别
        //readFileByBytes仅为获取二进制数据示例
        byte[] data = new byte[0];
        try {
            data = Util.readFileByBytes(path);
        } catch (IOException e) {
            e.printStackTrace();
        }
        JSONObject asrRes2 = client.asr(data, "wav", 16000, null);
        System.out.println(asrRes2);

    }

    /**
     * 语音合成
     * @param client
     */
    public void synthesis(AipSpeech client)
    {
        TtsResponse res = client.synthesis(
                "中华人民共和国位于亚洲东部，太平洋西岸 ，是工人阶级领导的、以工农联盟为基础的人民民主专政的社会主义国家 "
                        + "。中华人民共和国陆地面积约960万平方公里，大陆海岸线1.8万多千米，岛屿岸线1.4万多千米，内海和边海的水域面积约470多万平方千米。海域分布有大小岛屿7600"
                        + "多个，其中台湾岛最大，面积35798平方千米。 陆地同14国接壤，与6国海上相邻",
                "zh", 1, null);

        //服务器返回的内容，合成成功时为null,失败时包含error_no等信息
        JSONObject result = res.getResult();

        //生成的音频数据
        byte[] data = res.getData();

        if (data != null) {
            try {
                Util.writeBytesToFileSystem(data, "output.mp3");
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }

}

```


### 5.查看结果
运行main方法，执行成功后，在当前项目下生成了ouput.mp3通过mp3播放软件可以听到合成的语音