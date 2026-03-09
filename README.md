# OpenClaw安装

### 安装步骤

1. 设置 Gateway 的运行模式为本地模式

    ```bash
    docker-compose run --rm openclaw-cli config set gateway.mode local
    ```

2. 设置 Control UI（网页管理界面）的允许访问来源白名单

    ```bash
    docker-compose run --rm openclaw-cli config set gateway.controlUi.allowedOrigins '["http://127.0.0.1:18789"]' --strict-json
    ```

3. 等待日志打印出 `listening on http://127.0.0.1:18791/` 后，访问 Web UI: `http://127.0.0.1:18789/#token=${OPENCLAW_GATEWAY_TOKEN}`

4. 列出所有已连接/已注册的设备。可以查看哪些设备正在请求接入 OpenClaw 网关

    ```bash
    docker-compose run --rm openclaw-cli devices list
    ```

5. 批准/授权设备接入。当有新设备连接到 OpenClaw 网关时，需要通过这个命令来审批允许该设备的访问

    ```bash
    docker-compose run --rm openclaw-cli devices approve
    ```

6. 刷新 Web 页面，就能看到正常运行了

7. 配置模型，将 `models.json` 中的内容复制到 `${OPENCLAW_CONFIG_DIR}/openclaw.json` 中的顶层中，按照自己的实际情况按需修改内容即可

8. 重启 Gateway

    ```bash
    docker-compose up -d --force-recreate openclaw-gateway
    ```

### 常用命令

1. 显示已配置的模型

    ```bash
    docker-compose run --rm openclaw-cli models list
    ```

2. 显示已解析的主要模型、回退、图像模型，以及已配置提供商的认证概述。它还显示认证存储中找到的配置文件的 OAuth 过期状态（默认在 24 小时内警告）

    ```bash
    docker-compose run --rm openclaw-cli models status
    ```

# OpenClaw渠道对接

### 安装飞书插件

1. 安装飞书插件

    ```bash
    docker-compose run --rm openclaw-cli plugins install /app/extensions/feishu
    ```

    如果提示如下错误

    ```
    [plugins] feishu failed to load from /app/extensions/feishu/index.ts: Error: Cannot find module '@larksuiteoapi/node-sdk'
    Require stack:
    - /app/extensions/feishu/src/client.ts
    ```

    则按下面步骤修复

    ```
    1. 修改 docker-compose.yaml 中 openclaw-gateway 和 openclaw-cli 两个服务的 environment 配置，新增一条 OPENCLAW_BUNDLED_PLUGINS_DIR: /home/node/.openclaw/empty-bundled。然后在宿主机的 openclaw 目录下创建该目录

    2. 把 ${OPENCLAW_CONFIG_DIR}/openclaw.json 里的 plugins.slots.memory 设为 "none"，如果没有该配置，请手动添加

    3. 重启 Gateway，并重新安装飞书插件
    ```

2. 重启 Gateway

    ```bash
    docker-compose up -d --force-recreate openclaw-gateway
    ```

### 设置飞书机器人

1. 添加飞书渠道，文档指引: https://docs.openclaw.ai/zh-CN/channels/feishu

    ```bash
    docker-compose run --rm openclaw-cli channels add
    ```

2. 完成后给机器人发送一个消息，机器人回复配对码。您需要批准此代码（可选项，根据步骤一中的选择而定）

    ```bash
    docker-compose run --rm openclaw-cli pairing approve feishu [配对码]
    ```

### 设置web搜索

1. 选择 brave，并输入 key

    ```bash
    docker-compose run --rm openclaw-cli configure --section web
    ```

2. 设置权限，允许指定的飞书群组使用网页搜索工具

    ```bash
    docker-compose run --rm openclaw-cli config set tools.alsoAllow '["group:web"]' --strict-json
    ```

3. 重启 Gateway

    ```bash
    docker-compose up -d --force-recreate openclaw-gateway
    ```
