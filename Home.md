
# 使用

- `Minecraft` 端使用 [`鹊桥`](https://github.com/17TheWord/QueQiao) 模组/插件

- 参考 [`main.go`](https://github.com/17TheWord/zerobot-plugin-mcqq/blob/main/main.go)
    ```go
    func main() {
        mcqq.PluginConfig = mcqq.Config{
            Host: "127.0.0.1",
            Port: 8085,
            ForwardUrlList: []mcqq.ForwardServer{   // 正向 WS，留空请填写 []mcqq.ForwardServer{}
                {
                    ServerName: "Server",
                    Url:        "ws://127.0.0.1:8080",
                },
            },
            AccessToken:     "",
            CommandPriority: 1,
            ServerMap: map[string]mcqq.Server{
                "Server": {
                    GroupList: []mcqq.Group{
                        {
                            BotId:   0,
                            GroupId: 0,
                        },
                    },
                    RconCmd: false,
                    RconMsg: false,
                },
            },
        }
        zero.RunAndBlock(&zero.Config{
            NickName:      []string{"bot"},
            CommandPrefix: "/",
            SuperUsers:    []int64{0},
            Driver: []zero.Driver{
                // 正向 WS
                driver.NewWebSocketClient("ws://127.0.0.1:6700", ""),
                // 反向 WS
                driver.NewWebSocketServer(16, "ws://127.0.0.1:8081", ""),
            },
        }, nil)
    }
    ```
