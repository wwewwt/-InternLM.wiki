
这部分的操作就很几行命令，感叹LMDeploy封装的很好,只需要两步：

离线转换需要在启动服务之前，将模型转为 lmdeploy TurboMind 的格式
```
lmdeploy convert internlm2-chat-1_8b  /root/share/temp/model_repos/internlm2-chat-1_8b/
```

TurboMind 推理
```
lmdeploy chat
lmdeploy server api_server
lmdeploy serve api_client
lmdeploy serve gradio
```

作业效果：
![image](https://github.com/wwewwt/-InternLM/assets/3361335/59e28dfc-8467-45b5-8424-ca885d85965e)
