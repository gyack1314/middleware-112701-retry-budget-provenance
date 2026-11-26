# 多跳 RPC 的重试归责与备用流量保护

op 是逻辑操作，attempt 是物理请求。target 的 service 为预算归属，family 表示共享退避约束的实际资源。同一 service 的预算按预先声明的窗口计算。 每次实际额外尝试消耗 1 点。同一窗口中每个逻辑操作被采用的首轮成功可回补 1 点，最多回到该窗初始 credits。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **pool**　service/start/end/credits，limit 是每个 op 可用的额外实际次数。
- **target**　endpoint/service/family，compatible 为可承接的操作类型。
- **request**　op/class（read 或 effect）、action、deadline。
- **send**　op/attempt/endpoint/hop；retry_of 指原尝试。
- **result**　attempt/outcome，含 ok、retryable、no_effect 或 unknown，until 表示退避直到何时，dedupe 可附共享承诺。
- **tick**　推进秒点。
- **inspect**　查看 op 或 service。
- **restart**　重试协调器重启。

## 示例

- nested-retry-and-alias-backoff.jsonl
- unknown-effect-and-credit-proof.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
