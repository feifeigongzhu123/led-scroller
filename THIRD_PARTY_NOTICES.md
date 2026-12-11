# 第三方内容与许可说明

本项目运行时加载以下第三方库或使用公共测试服务。它们不适用项目的“全部权利保留”声明。

## mqtt.js

- 来源：<https://github.com/mqttjs/MQTT.js>
- 用途：浏览器端 MQTT over WebSocket 传输
- 许可：MIT
- 分发方式：不随仓库打包，运行时从 CDN 加载

## qrcode / qrcodejs

- 来源：<https://github.com/soldair/node-qrcode>、<https://github.com/davidshimjs/qrcodejs>
- 用途：生成加入房间的二维码
- 许可：MIT
- 分发方式：不随仓库打包，运行时从 CDN 加载

## CDN

- jsDelivr、unpkg、BootCDN、cdnjs
- 用途：加载上述库
- 各 CDN 的可用性与条款由其运营方决定

## 公共 MQTT 代理

- EMQX 公共代理（`broker-cn.emqx.io` / `broker.emqx.io`）
- HiveMQ 公共代理（`broker.hivemq.com`）
- Eclipse Mosquitto 测试代理（`test.mosquitto.org`）
- 用途：手机之间的消息中转
- 这些是公开的测试服务，不保证可用性、延迟或消息留存；请勿传输敏感信息
- 使用前请自行确认各服务条款；正式活动建议自建或使用付费代理

## 系统字体

- 页面使用各手机的系统字体渲染，不随项目分发任何字体文件

## 其他

- 本项目与上述库、代理、CDN 的提供方无隶属或官方授权关系。
- 若你是权利人并认为本项目使用方式不当，请通过仓库 Issue 联系作者处理。
