## 配置说明
本插件需要配置go-cqhttp以及pepperbot
即同时运行go-cqhttp以及pepperbot

## 配置go-cqhttp
1.访问[官方文档](https://docs.go-cqhttp.org/guide/quick_start.html)下载对应版本
2.命令行运行go-cqhttp可执行文件
3.选择1和4,即开启HTTP和反向ws
4.打开yml配置文件,HTTP端口默认5700不变,配置ws端口和pepperbot端口一致
5.修改yml文件
```bash
- ws-reverse:
    # 反向WS Universal 地址
    # 注意 设置了此项地址后下面两项将会被忽略
    universal: ws://127.0.0.1:14323/cqhttp/ws
```
6.运行

## 配置pepperbot
```py
#引入相关库
from pepperbot.main import *
from pepperbot.models.sender import Sender
```

## 代码编写
```py
# 注册群事件
@register(groupId=819441084)
class WhateverNameYouWant:
    
    async def group_message(self, bot: GroupCommonBot, chain: MessageChain, sender: Sender):
        # chain即为消息链，pure_text是消息中的纯文本，不包含表情、图片等
        if "撤回我" == chain.pure_text:
            await chain.withdraw() # 可以直接“撤回消息”，符合直觉

        if "踢出我" == chain.pure_text:
            await sender.kickout() # 可以直接踢出发言群员

        # 也可以对消息链进行in操作，相当于in chain.pure_text
        if "禁言我" in chain:
            await sender.ban(10) # 可以直接禁言发言群员

        if chain.regex("有人(在|吗|嘛|在吗).?"):
            # 发送一条群消息
            # 接受任意个参数，必须是合法的消息片段，比如Text，Face，Image
            await bot.group_msg( 
                Text("没人"),
                Face(150)
            )

#启动
if __name__ == "__main__":
    run(debug=True, port=14323)
```