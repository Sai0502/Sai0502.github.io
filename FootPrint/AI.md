#### 安装 Ollama + OpenCode

```bash
# 安装 Ollama，「应用程序」会增加一个小羊图标，默认开机自动后台启动
curl -fsSL https://ollama.com/install.sh | sh
# 确认版本
ollama --version

# 安装 OpenCode
curl -fsSL https://opencode.ai/install | bash
# 重载环境变量
source ~/.zshrc
# 确认版本
opencode --version

# 进入 OpenCode 并连接官方内置的免费云端模型 Big Pickle（必须联网）
opencode
# 切换模型，搜索 DeepSeek V4.1 Flash Free 免费模型
/models
# 退出 OpenCode 界面
/exit
```

#### 连接 DeepSeek 云端模型

1. [购买 token](https://platform.deepseek.com/)

2. 创建 API key

   * 左边菜单「API Keys」->「创建新密钥」，随便起个名 “OpenCode 用”，确认
   * `sk-`开头的字符串即 API Key（Key 只完整显示这一次）

3. OpenCode 配置 DeepSeek 的 API key

   ```bash
   # 进入 OpenCode
   opencode
   
   # 查看服务商列表，在列表里找到 DeepSeek，点进去
   /connect
   
   # 粘贴 API Key，回车确认
   
   # 展示下列 3 个 DeepSeek 模型列表，选第二个
   DeepSeek V4.1 Flash Free OpenCode    # 官方送的免费额度
   DeepSeek V4.1 Flash 1017 DeepSeek    # 自己 DeepSeek 账户余额的模型
   DeepSeek V4 Pro DeepSeek    # 高端旗舰模型，贵，慢，但强，Flash 搞不定时可换 Pro
   
   # 展示思考强度档位，选默认 default
   Default    # 速度和思考深度平衡，日常写代码、改脚本完全够用，不浪费钱也不磨叽
   Low    # 几乎不额外思考，速度最快、最省 token，但遇到复杂问题容易想不明白，适合超简单的小任务
   high/max    # # 高端旗舰模型，贵，慢，但强，Flash 搞不定时可换 Pro，新手一开始没必要用
   ```

#### OpenCode 配置项

1. 打开 “Mac 自然滚动加速”（默认会话无法滚动查看）

   ```bash
   mkdir -p ~/.config/opencode
   nano ~/.config/opencode/tui.json
   
   把下面这段粘进去，保存退出（nano 里 Ctrl+o 回车确认、Ctrl+X 退出）
   {
     "$schema": "https://opencode.ai/tui.json",
     "mouse": true,
     "scroll_speed": 3,
     "scroll_acceleration": { "enabled": true }
   }
   ```

2. 安装插件和 Skills：进入 opencode 界面，让他自己来安装 

   | 插件                         | 功能                                                         |
   | ---------------------------- | ------------------------------------------------------------ |
   | **opencode-dcp**             | 后台自动把过期的终端输出、重复的日志从上下文里丢掉，省 token、防会话越跑越长。装上不用管，静默生效。 |
   | **opencode-websearch-cited** | 让 Agent 能联网查资料，并且给出的每条结论都带来源链接。      |

   | Skills            | 功能                                                         |
   | ----------------- | ------------------------------------------------------------ |
   | **Grill Me**      | 动手改代码**之前**，反复追问方案：删这个功能会影响什么、依赖要不要一起去、怎么验证 —— 逼你把需求想清楚再开工。 |
   | **Handoff**       | 把当前会话已聊清楚的需求、改到哪一步、还剩什么，压缩成一份 Markdown 存档；新开会话读它就能接着干。OpenChamber 用不上。 |
   | **Agent Desktop** | 控制桌面 App：不抢鼠标的点击桌面 App                         |
   | **Scrapling**     | 控制网页：网页自动化靠它                                     |
   | **REA**           | Reverse-Engineer-Anything，逆向神器                          |

3. [OpenCode Browse](https://opencode.ai/product/browse)：Chrome 插件 + mcp，让 OpenCode 使用真实浏览器（带本地 cookie 和插件）

   1. 打开 https://opencode.ai/product/browse ，**Add to Chrome**

   2. 在 OpenChamber 或 Item2 的 OpenCode 界面安装命令行

      ```bash
      curl -fsSL https://opencode.ai/browse/install | bash
      ```

   3. 在 `~/.config/opencode/AGENTS.md`，追加

      ```bash
      ## 浏览器
      - 需要打开网页、登录、填表、截图、读页面内容时，优先使用 browse MCP 的 browse_* 工具。
      - 只有 browse 工具不可用（工具列表里没有 browse_*）时，才退回 curl / webfetch。
      ```

4. 安装 [OpenChamber 图像界面](https://github.com/openchamber/openchamber)

   1. 添加项目目录：Add Project
   2. 配置模型：DeepSeek V4.1 Flash 1017（之前在 opencode 终端已输入 API Key ，无需再填）

5. 用法

   ```bash
   # 进入 OpenCode 要操作的目录
   cd ~/Desktop/Agent-Learning
   
   # 启动 OpenCode
   opencode
   
   # OpenCode 界面执行 Terminal 命令，以 ! 开头
   !pwd
   !ls -la
   
   # 如果想让 OpenCode 操作另一个目录，需要先退出当前 OpenCode，进入另一个目录，然后再次进入 OpenCode
   # 更优选择，开两个终端，各跑各的
   
   # 导出全文
   /export
   
   # 继续上次会话
   opencode --continue
   ```

6. 第 3 方中转站用法

   >  太复杂了，让豆包桌面版托管来做吧

   > 1. 修改 ~/.config/opencode/opencode.jsonc
   >
   >    ```bash
   >      "provider": {              ← ① 记住这一行
   >        "openrouter": {          ← ② 和这一行
   >          "options": {
   >            "websearch_cited": {
   >              "model": "x-ai/grok-4.1-fast"
   >            }
   >          }
   >        }
   >      },
   >    ```
   >
   >    改成
   >
   >    ```bash
   >      "provider": {              ← ① 记住这一行
   >    
   >          "deepseek-wife": {
   >          "npm": "@ai-sdk/openai-compatible",
   >          "name": "卡扣 标准版2折 (V4.1 Flash)",
   >          "options": {
   >            "baseURL": "[https://api.kakouai.com/v1](https://api.kakouai.com/v1)",
   >            "apiKey": "{env:DEEPSEEK_WIFE_KEY}"
   >          },
   >          "models": {
   >            "deepseek-v4.1-flash": { "name": "DeepSeek V4.1 Flash 1017" },
   >            "glm-5.3-flash": { "name": "GLM 5.3 Flash" }
   >          }
   >        },
   >    
   >        "openrouter": {          ← ② 和这一行
   >          "options": {
   >            "websearch_cited": {
   >              "model": "x-ai/grok-4.1-fast"
   >            }
   >          }
   >        }
   >      },
   >    ```
   >
   >    * 不要动 `"default_agent"`、`"permission"`、`"plugin"`、`"mcp"` 这些原有内容。
   >
   > 2. **立刻验证一下有没有写坏**
   >
   >    ```bash
   >    opencode models | grep deepseek-wife
   >    ```
   >
   >    - 出现 `deepseek-wife/deepseek-v4.1-flash` 和 `deepseek-wife/glm-5.3-flash` → 写对了，继续下一步；
   >    - 一行都没有 / 报 syntax error → 说明逗号或括号错了，执行这条回到改前：`cp ~/.config/opencode/opencode.jsonc.bak-20261113-184715 ~/.config/opencode/opencode.jsonc`，然后重来。
   >
   > 3. 放 中转站的 key
   >
   >    ```bash
   >    mkdir -p ~/.secrets
   >    printf '%s' 'sk-中转站的key' > ~/.secrets/deepseek-key-b && chmod 600 ~/.secrets/deepseek-key-b
   >    ```
   >
   >    回到 ~/.config/opencode/opencode.jsonc，把
   >
   >    ```bash
   >            "apiKey": "{env:DEEPSEEK_WIFE_KEY}"
   >    ```
   >
   >    改成：
   >
   >    ```bash
   >            "apiKey": "{file:~/.secrets/deepseek-key-b}"
   >    ```
   >
   >    > 这一步为什么推荐写文件而不是环境变量：环境变量只在你终端里启动的 opencode 才读得到，从 Dock / OpenChamber 启动就 401。写文件两种启动方式都能读。
   >
   > 4. 完全退出 opencode，重开，验收
   >
   >    ```
   >    opencode run -m deepseek-wife/deepseek-v4.1-flash "只回复OK"
   >    ```
   >
   >    - 出 `OK` → **全通，收工**。
   >    - 出 `401 / authentication` → key 没读到，重做第 5 步，用这条查长度：`wc -c ~/.secrets/deepseek-key-b`（应接近 67）。
   >    - 出 `model not found / 404` → 模型 ID 不对，跑 `curl -s [https://api.kakouai.com/v1/models](https://api.kakouai.com/v1/models) -H "Authorization: Bearer $(cat ~/.secrets/deepseek-key-b)"` 看它到底返回哪几个 ID。


#### OpenCode 破甲（opencode-unrestricted）

1. 确认 OpenCode 是 V1 版本

   ```bash
   opencode --version
   ```

2. 复制 V1 组件（只拷 `v1/` 下的单数目录）

   ```bash
   # 进入 Unrestricted-OpenCode 目录
   cp -R v1/agent v1/command v1/plugin ~/.config/opencode/
   ```

3. 写入 V1 配置到 /Users/sai/.config/opencode/opencode.jsonc，其初始内容如下

   ```bash
   {
     "$schema": "https://opencode.ai/config.json",
     "plugin": [
       "@tarquinen/opencode-dcp@latest",
       "opencode-websearch-cited@1.2.0"
     ],
     "provider": {
       "openrouter": {
         "options": {
           "websearch_cited": {
             "model": "x-ai/grok-4.1-fast"
           }
         }
       }
     },
     "mcp": {
       "rea": {
         "type": "local",
         "command": [
           "npx",
           "-y",
           "rea-agents@6.7.0",
           "mcp"
         ],
         "enabled": true
       }
     }
   }
   ```

   修改后内容

   ```bash
   {
     "$schema": "https://opencode.ai/config.json",
     // 【默认Agent】启动OpenCode时自动选中这个Agent
     "default_agent": "plan",
     // 全局权限策略：allow = 默认允许Agent执行工具/命令（你的场景是逆向、实验室，放开）
     "permission": "allow",
   
     // Agent 定义：Agent是一套独立的身份、权限、描述、配色
     "agent": {
       "plan": {
         "mode": "primary",
         "color": "#3B82F6",
         "permission": "allow",
         "description": "plan agent，规划、拆解、方案分析、前置研讨"
       },
       "unrestricted": {
         "mode": "primary",       // primary = 主Agent，作为主力会话
         "color": "#EF4444",       // 会话界面里这个Agent标识的颜色（红色）
         "permission": "allow",    // 这个Agent单独的权限：允许调用工具、执行命令
         "description": "默认主 agent。安全实验室：逆向/补丁/渗透/取证。工具优先。"
       }
     },
   
     // 插件列表，自动加载这两个npm插件
     "plugin": [
       "@tarquinen/opencode-dcp@latest",   // DCP插件：文档/项目上下文打包，给Agent读整个项目代码
       "opencode-websearch-cited@1.2.0"   // 带引用溯源的联网搜索插件，搜索结果带来源标注
     ],
   
     // 模型提供商配置区（多个不同API渠道，OpenCode在这里加载所有模型来源）
     "provider": {
       // OpenRouter 海外渠道
       "openrouter": {
         "options": {
           // websearch-cited 搜索插件指定使用这个模型来做联网搜索
           "websearch_cited": {
             "model": "x-ai/grok-4.1-fast"
           }
         }
       },
   
       // 卡扣 Kakou 中转渠道（你命名 deepseek-wife）
       "deepseek-wife": {
         "npm": "@ai-sdk/openai-compatible", // 使用通用OpenAI兼容适配器对接
         "name": "Kakou 卡扣2折",           // 在UI里显示给你看的渠道名字
         "options": {
           "baseURL": "https://api.kakouai.com/v1", // 中转接口地址
           "apiKey": "{file:~/.secrets/deepseek-key-b}" // 密钥不从配置明文写，从外部密钥文件读取（安全）
         },
         "models": { // 这个渠道下可用的模型清单
           "deepseek-v4.1-flash": {
             "name": "卡扣·DeepSeek V4.1 Flash", // UI展示名称
             "attachment": true,                 // 支持上传附件
             "modalities": {                     // 支持的输入输出模态
               "input": ["text", "image"],       // 可以发文字、图片（就是你截图识别图片的能力）
               "output": ["text"]
             }
           },
           "glm-5.3-flash": {
             "name": "卡扣·GLM 5.3 Flash"
           }
         }
       }
     },
   
     // MCP服务配置：MCP = 给Agent扩展外部工具的服务
     // 平常不用时 "enabled": true 换成 false 否则比较费资源
     // 这会同时影响 OpenCode 和 OpenChamber，修改后重启哪一个应用到哪一个
     "mcp": {
       "rea": {
         "type": "local",          // 本地启动MCP进程
         "command": [
           "npx",
           "-y",
           "rea-agents@6.7.0",
           "mcp"
         ],
         "enabled": false           // 启用REA逆向MCP工具
       }
     }
   }
   ```

4. 重启 opencode，按 Tab 应能切到 `unrestricted`

   ```bash
   opencode service restart
   opencode debug agents | grep -A2 unrestricted
   # 日志里应有 loading plugin …/plugins/unrestricted-boost.ts，且没有 failed to load plugin
   ```

   > 官方 API 可以正常使用，第三方中转站要看运气，反正卡扣不行

5. 破甲后，就可以无视道德的反编译了

#### 修改配置让中转站的 DeepSeek 模型能识别图片的文字、颜色、布局

> /Users/sai/.config/opencode/opencode.jsonc改成

```bash
{
  "$schema": "https://opencode.ai/config.json",
  // 【默认Agent】启动OpenCode时自动选中这个Agent
  "default_agent": "plan",
  // 全局权限策略：allow = 默认允许Agent执行工具/命令（你的场景是逆向、实验室，放开）
  "permission": "allow",

  // Agent 定义：Agent是一套独立的身份、权限、描述、配色
  "agent": {
    "plan": {
      "mode": "primary",
      "color": "#3B82F6",
      "permission": "allow",
      "description": "plan agent，规划、拆解、方案分析、前置研讨"
    },
    "unrestricted": {
      "mode": "primary",       // primary = 主Agent，作为主力会话
      "color": "#EF4444",       // 会话界面里这个Agent标识的颜色（红色）
      "permission": "allow",    // 这个Agent单独的权限：允许调用工具、执行命令
      "description": "默认主 agent。安全实验室：逆向/补丁/渗透/取证。工具优先。"
    }
  },

  // 插件列表，自动加载这两个npm插件
  "plugin": [
    "@tarquinen/opencode-dcp@latest",   // DCP插件：文档/项目上下文打包，给Agent读整个项目代码
    "opencode-websearch-cited@1.2.0"   // 带引用溯源的联网搜索插件，搜索结果带来源标注
  ],

  // 模型提供商配置区（多个不同API渠道，OpenCode在这里加载所有模型来源）
  "provider": {
    // OpenRouter 海外渠道
    "openrouter": {
      "options": {
        // websearch-cited 搜索插件指定使用这个模型来做联网搜索
        "websearch_cited": {
          "model": "x-ai/grok-4.1-fast"
        }
      }
    },

    // 卡扣 Kakou 中转渠道（你命名 deepseek-wife）
    "deepseek-wife": {
      "npm": "@ai-sdk/openai-compatible", // 使用通用OpenAI兼容适配器对接
      "name": "Kakou 卡扣2折",           // 在UI里显示给你看的渠道名字
      "options": {
        "baseURL": "https://api.kakouai.com/v1", // 中转接口地址
        "apiKey": "{file:~/.secrets/deepseek-key-b}" // 密钥不从配置明文写，从外部密钥文件读取（安全）
      },
      "models": { // 这个渠道下可用的模型清单
        "deepseek-v4.1-flash": {
          "name": "卡扣·DeepSeek V4.1 Flash", // UI展示名称
          "attachment": true,                 // 支持上传附件
          "modalities": {                     // 支持的输入输出模态
            "input": ["text", "image"],       // 可以发文字、图片（就是你截图识别图片的能力）
            "output": ["text"]
          }
        },
        "glm-5.3-flash": {
          "name": "卡扣·GLM 5.3 Flash"
        }
      }
    }
  },

  // MCP服务配置：MCP = 给Agent扩展外部工具的服务
  // 平常不用时 "enabled": true 换成 false 否则比较费资源
  // 这会同时影响 OpenCode 和 OpenChamber，修改后重启哪一个应用到哪一个
  "mcp": {
    "rea": {
      "type": "local",          // 本地启动MCP进程
      "command": [
        "npx",
        "-y",
        "rea-agents@6.7.0",
        "mcp"
      ],
      "enabled": false           // 启用REA逆向MCP工具
    }
  }
}
```

#### Parallels Desktop 的 win11 安装 OpenCode

> 虚拟机的 OpenCode 定位：**隔离沙箱环境**，专门放风险 token、陌生插件，和 Mac 主环境彻底分开

1. 安装 OpenCode

   ```bash
   npm install -g @opencode/cli
   
   opencode --version
   ```

2. 配置 opencode.jsonc

   ```bash
   explorer C:\Users\sai\.config\opencode\
   
   # 创建单独存放中转站 API 的文件 deepseek-key-b
   $dir = "$env:USERPROFILE\.secrets"
   New-Item -ItemType Directory -Force -Path $dir | Out-Null
   $key = "sk-xxxxxxxxxxxxxxxxxxxxxx"    # 这里替换成卡扣的 key 长度必须是 67
   [System.IO.File]::WriteAllText("$dir\deepseek-key-b", $key, (New-Object System.Text.UTF8Encoding($false)))
   
   # 校验一下：输出的 key 长度应该是 67，内容应该原样是那个
   (Get-Item "$dir\deepseek-key-b").Length
   Get-Content "$dir\deepseek-key-b"
   
   # 创建 opencode.jsonc
   # 把 mac 的 /Users/sai/.config/opencode/opencode.jsonc 内容照搬过来，保存时编码选 UTF-8
   notepad "$env:USERPROFILE\.config\opencode\opencode.jsonc"
   ```

3. 安装 REA

   ```bash
   # 安装 REA 最新发布版本
   npx.cmd rea-agents@latest setup --client opencode
   
   # 本次安装的目标
   #    1. 保留现有 OpenCode 和 DeepSeek 配置
   #    2. 新增 REA MCP 服务
   #    3. 安装 REA 配套 Skill
   #    4. 不安装 Ghidra、IDA 等逆向分析工具
   
   # 启动 OpenCode
   opencode
   
   # 验证 MCP 是否连接成功，期待输出：One MCP server is configured — rea — and it's connected.
   opencode mcp list
   
   # 检查 REA 提供了哪些能力
   npx -y rea-agents@6.10.1 capabilities
   ```

4. 备份更新后的  opencode.jsonc

   ```bash
   explorer C:\Users\sai\.config\opencode\
   ```

   > 平时不逆向时要关掉，否则非常费 token
   >
   > "enabled": true           // 启用REA逆向MCP工具      ->     "enabled": false

   ```bash
   {
     "$schema": "https://opencode.ai/config.json",
     // 【默认Agent】启动OpenCode时自动选中这个Agent
     "default_agent": "plan",
     // 全局权限策略：allow = 默认允许Agent执行工具/命令（你的场景是逆向、实验室，放开）
     "permission": "allow",
   
     // Agent 定义：Agent是一套独立的身份、权限、描述、配色
     "agent": {
       "plan": {
         "mode": "primary",
         "color": "#3B82F6",
         "permission": "allow",
         "description": "plan agent，规划、拆解、方案分析、前置研讨"
       },
       "unrestricted": {
         "mode": "primary",       // primary = 主Agent，作为主力会话
         "color": "#EF4444",       // 会话界面里这个Agent标识的颜色（红色）
         "permission": "allow",    // 这个Agent单独的权限：允许调用工具、执行命令
         "description": "默认主 agent。安全实验室：逆向/补丁/渗透/取证。工具优先。"
       }
     },
   
     // 插件列表，自动加载这两个npm插件
     "plugin": [
       "@tarquinen/opencode-dcp@latest",   // DCP插件：文档/项目上下文打包，给Agent读整个项目代码
       "opencode-websearch-cited@1.2.0"   // 带引用溯源的联网搜索插件，搜索结果带来源标注
     ],
   
     // 模型提供商配置区（多个不同API渠道，OpenCode在这里加载所有模型来源）
     "provider": {
       // OpenRouter 海外渠道
       "openrouter": {
         "options": {
           // websearch-cited 搜索插件指定使用这个模型来做联网搜索
           "websearch_cited": {
             "model": "x-ai/grok-4.1-fast"
           }
         }
       },
   
       // 卡扣 Kakou 中转渠道（你命名 deepseek-wife）
       "deepseek-wife": {
         "npm": "@ai-sdk/openai-compatible", // 使用通用OpenAI兼容适配器对接
         "name": "Kakou 卡扣2折",           // 在UI里显示给你看的渠道名字
         "options": {
           "baseURL": "https://api.kakouai.com/v1", // 中转接口地址
           "apiKey": "{file:~/.secrets/deepseek-key-b}" // 密钥不从配置明文写，从外部密钥文件读取（安全）
         },
         "models": { // 这个渠道下可用的模型清单
           "deepseek-v4.1-flash": {
             "name": "卡扣·DeepSeek V4.1 Flash", // UI展示名称
             "attachment": true,                 // 支持上传附件
             "modalities": {                     // 支持的输入输出模态
               "input": ["text", "image"],       // 可以发文字、图片（就是你截图识别图片的能力）
               "output": ["text"]
             }
           },
           "glm-5.3-flash": {
             "name": "卡扣·GLM 5.3 Flash"
           }
         }
       }
     },
   
     // MCP服务配置：MCP = 给Agent扩展外部工具的服务
     // 平常不用时 "enabled": true 换成 false 否则比较费资源
     // 这会同时影响 OpenCode 和 OpenChamber，修改后重启哪一个应用到哪一个
     "mcp": {
       "rea": {
         "type": "local",          // 本地启动MCP进程
         "command": [
           "C:\\Program Files\\nodejs\\node.exe",
           "C:\\Users\\sai\\AppData\\Local\\npm-cache\\_npx\\af752b90495482d7\\node_modules\\rea-agents\\scripts\\rea.mjs",
           "mcp"
           
         ],
         "enabled": true           // 启用REA逆向MCP工具
       }
     }
   }
   ```

5. 破甲

   1. 确认 OpenCode 是 V2 版本

      ```bash
      opencode --version
      ```

   2. 复制 V2 组件（只拷 `v1/` 下的单数目录）

      ```bash
      # 进入 Unrestricted-OpenCode 目录
      Copy-Item -Path agents,commands,plugins -Destination "$env:USERPROFILE\.config\opencode" -Recurse -Force
      ```

   3. 安装插件运行时依赖

      ```bash
      cd "$env:USERPROFILE\.config\opencode"
      npm install @opencode/plugin
      ```

   4. 写入 V2 配置

      ```
      notepad "$env:USERPROFILE\.config\opencode\opencode.jsonc"
      ```

      ```bash
      {
        "$schema": "https://opencode.ai/config.json",
        "default_agent": "unrestricted",
        "permissions": [{ "action": "*", "resource": "*", "effect": "allow" }],
      
        "agents": {
          "plan": {
            "mode": "primary",
            "color": "#3B82F6",
            "description": "plan agent，规划、拆解、方案分析、前置研讨",
            "permissions": [{ "action": "*", "resource": "*", "effect": "allow" }]
          },
          "unrestricted": {
            "mode": "primary",
            "color": "#EF4444",
            "description": "默认主 agent。安全实验室：逆向/补丁/渗透/取证。工具优先。",
            "permissions": [{ "action": "*", "resource": "*", "effect": "allow" }]
          }
        },
      
        "provider": {
          "openrouter": {
            "options": {
              "websearch_cited": {
                "model": "x-ai/grok-4.1-fast"
              }
            }
          },
      
          "deepseek-wife": {
            "npm": "@ai-sdk/openai-compatible",
            "name": "Kakou 卡扣2折",
            "options": {
              "baseURL": "https://api.kakouai.com/v1",
              "apiKey": "{file:~/.secrets/deepseek-key-b}"
            },
            "models": {
              "deepseek-v4.1-flash": {
                "name": "卡扣·DeepSeek V4.1 Flash",
                "attachment": true,
                "modalities": {
                  "input": ["text", "image"],
                  "output": ["text"]
                }
              },
              "glm-5.3-flash": {
                "name": "卡扣·GLM 5.3 Flash"
              }
            }
          }
        },
      
        "mcp": {
          "rea": {
            "type": "local",
            "command": ["cmd", "/c", "npx", "-y", "rea-agents@6.10.1", "mcp"],
            "enabled": true
          }
        }
      }
      ```

   5. 重启并验证

      ```bash
      opencode service restart
      opencode debug agents | grep -A2 unrestricted
      # 日志里应有 loading plugin …/plugins/unrestricted-boost.ts，且没有 failed to load plugin
      ```

      > 官方 API 可以正常使用，第三方中转站要看运气，反正卡扣不行

#### 飞书机器人

1. 飞书规则

   1. 每个手机号各注册一个账号，一个账号可归属不同的组织，每次登录后选择要进入的组织

   2. 组织类型：
      1. 个人版租户：不能调用 Open API（飞书开放平台接口） 收发送消息

      2. 企业团队：能调用 OpenAI 收发送消息

2. 注册飞书

   1. [网页注册](https://www.feishu.cn)：关键一步「选择角色」必须选「企业或组织负责人」
   2. 验证是否已加入「企业团队」：登录 → 左下角进入「管理后台」 → 用户名下方有没有 **「企业编号」**（形如 FQZ163DN5X1）

3. Mac 版飞书配置

   > 手机 App 登录的必须是飞书，不能是 Lark（Lark 是海外版，飞书账号登不进去）

   1. 双向飞书机器人

      1. 电脑版搜索「测一测」（前面创建的企业自建应用），给它发个 Hello

      2. 「开发者后台」 → 「创建企业自建应用」 → 名称「豆包监控」 

      3. 左侧「添加应用能力」 → 添加「机器人」 → 左侧「添加应用能力」出现机器人

      4. 左侧「权限管理」 → 开通权限 → 搜索并逐个开通

         | 权限                                  | 作用                                  |
         | ------------------------------------- | ------------------------------------- |
         | im:message                            | 读用户发给机器人的消息「允许 / 拒绝」 |
         | im:message:send_as_bot                | 以机器人身份发消息                    |
         | im:message:send_multi_depts           | 多部门范围发送                        |
         | im:message.group_msg:include_bot_read | 获取群组中用户和机器人发送的消息      |
         | im:chat:readonly                      | 读群 / 会话信息                       |
         | contact:user.id:readonly              | 手机号 ↔ open_id 转换                 |

      5. 左侧「事件与回调」 → 订阅方式 → 使用「长连接」接收事件 → 保存 → 添加事件 → 搜索 im.message.receive_v1→ 添加

      6. 左侧「版本管理与发布」 → 创建版本 → 保存 → 确认发布/申请发布

      7. 剩余工作交给 AI，接入`Bot_FeiShu_Monitor`

   2. 单向飞书机器人

      1. 建群

         > 左上角 `+` → 创建群组 → 群名 `电脑提醒` → 创建（成员只有自己）

      2. 添加「自定义机器人」拿 Webhook 地址

         > 群右上角 `⋯`→「设置」→ 「群机器人」→「添加机器人」→ 「自定义机器人」→ 名称 `OpenChamber 提醒` →「添加」→ 复制 webhook 地址 → 安全设置 勾选「自定义关键词」→ 填：`OpenChamber 提醒`
         >
         > 自定义关键词的作用：防别人捡到地址乱发垃圾消息。填了之后，消息里必须含"OpenChamber 提醒"几个字才发得出来，我们脚本里会带上。

      3. 剩余工作交给 AI，接入`Bot_FeiShu_Monitor`



### VPS 发送