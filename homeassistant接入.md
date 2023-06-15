zMOPS支持接入home assistant(一下简称为ha).但以下内容并没有确认.

## zMOPS设置

zMOPS通过MQTT服务器接入ha.通过[MQTT配置](https://github.com/a2633063/zDC1/wiki/开始使用#MQTT配置)使zMOPS接入ha连接的MQTT服务器.即可



## home assistant配置

注意: 不建议为了此设备入坑hass,使用hass需要很多时间专门来学习相关内容.本人没有精力教授hass相关配置.仅提供配置文件.请自行学习相关配置方式

以下内容中,

`MACMAC`为设备的mac地址小写,如`123456789abc`

>  注意:如果接入多个zMOPS,请保证以下 `name`字段唯一性.(替换MACMAC已经实现此唯一性.若不做其他修改不用管此处)

20230615:更改了配置内容，设配ha 2022.12.0版本


```
mqtt:
  - name: 'zmops_MACMAC'
    unique_id: zmops_MACMAC
    state_topic: 'device/zmops/MACMAC/state'
    command_topic: 'device/zmops/MACMAC/set'
    payload_on: '{"mac":"MACMAC","on":1}'
    payload_off: '{"mac":"MACMAC","on":0}'
    value_template: '{{ value_json.on }}'
    state_on: '1'
    state_off: '0'
#    availability_topic: "device/zmops/MACMAC/availability"
#    payload_available: 1
#    payload_not_available: 0


homeassistant:
  customize:
    switch.zMOPS_MACMAC:
      friendly_name: zMOPS插座
```

