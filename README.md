# 機械手臂點動控制

ESP32 機械手臂點動控制（WiFi + MQTT，broker.emqx.io）。
MQTT 主題：`shutech/robotarm-jog/<DEVICE_ID>`；放開、斷網或切換 App 都會停止，MQTT 斷線時立即停止全部動作。

Wi-Fi 名稱與密碼已改為 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` 預留位置，燒錄前請自行填入。

