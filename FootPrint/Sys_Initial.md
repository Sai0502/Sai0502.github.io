#### Sai_apps

**新机器/重装系统后，执行一次 `重装系统后运行一次.command`**

#### 常备软件

> * 文字处理：office、sublime、Typora、Easydict、Paste、PDF expert、XMind
> * 效率工具：Keyboard Maestro、snipaste、rename、PicGo、Easydict、flow、downie
> * 系统工具：App Cleaner、Mos、itsycal、Alfred 5、iTerm、WgetCloud、GitHub Desktop、Geph、istat menus、VS Code、The Unarchiver、

##### 触摸板

> 1. 禁用双指右边缘左滑调佣通知中心：触摸板-更多手势-通知中心（关闭）
> 2. 启用三指拖移：辅助功能 - 指针控制 - 触控板选项 - 拖移样式 - 三指拖移
> 3. 启用连接鼠标时禁用触摸板：辅助功能 - 指针控制 - 使用鼠标或无线触控板时忽略内置触控板

##### 顶部状态栏设置

> ![image-20261202171446151](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/20261202171446-image-20261202171446151.png)

##### 鼠标滚轮缩放

> 安住control，滚轮缩放
>
> ![image-20241111130129467](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20241111130129467.png)

##### 启动台图标数量7 x 11

> ```bash
> defaults write com.apple.dock springboard-rows -int 7;
> defaults write com.apple.dock springboard-columns -int 11;
> defaults write com.apple.dock ResetLaunchPad -bool true;
> killall Dock
> ```

##### Finder顶端显示完整路径

> ```bash
> defaults write com.apple.finder _FXShowPosixPathInTitle -bool YES
> ```

VPN开启后Chrome可翻墙，终端不行

> getcloud代理地址：http://127.0.0.1:8234
>
> ![image-20241107172851202](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20241107172851202.png)
>
> ![image-20241222080951372](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20241222080951372.png)
>
> 1. 测试IP：
>
>    `curl cip.cc`
>
> 2. 设临时代理，仅作用于当前终端
>
>    `export http_proxy=http://127.0.0.1:8234;export https_proxy=http://127.0.0.1:8234`
>
> 3. 最终解决方案
>
>    ```bash
>    # 创建 .zshrc 文件
>    echo >> ~/.zshrc
>                                                                                                                                                       
>    open ~/.zshrc
>                                                                                                                                                       
>    # 在文件最后添加下面两句
>    export http_proxy="http://127.0.0.1:8234" export https_proxy="http://127.0.0.1:8234"
>    ```

**禁止Chrome更新**

> 安装后别打开APP，立刻去'/Library/Application Support/Google/GoogleUpdater'，把GoogleUpdater文件夹删除，随意新建个文件改名为GoogleUpdater，挪到改目录，即可

##### 安装 brew

> 1. 安装
>
>    1. 境外源
>
>       ```bash
>       /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
>       ```
>
>       ![image-20261027181852042](/Users/sai/Library/Application Support/typora-user-images/image-20261027181852042.png)
>
>    2. 清华源：国内可能用境外源会超时
>
>       ```
>       /bin/bash -c "$(curl -fsSL https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/install.sh)"
>       ```
>
> 2. 添加到 PATH 环境变量，否则终端无法识别 brew 命令
>
>    ```bash
>    # 创建 .zprofile文件
>    echo >> ~/.zprofile
>    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
>    
>    # 立即重新加载并执行 ~/.zprofile 里的配置，使修改马上生效
>    source ~/.zprofile
>    
>    # 确认设置成功
>    which brew
>    ```
>
> 3. 禁止自动更新
>
>    ```bash
>    # 禁止在执行 brew install 安装 app 时自动 brew update
>    echo 'export HOMEBREW_NO_AUTO_UPDATE=1' >> ~/.zshrc
>    # 安装某个包时，如果它已经安装过但版本旧了，不要自动把它升级到最新版
>    echo 'export HOMEBREW_NO_INSTALL_UPGRADE=1' >> ~/.zshrc
>                                     
>    # 立即重新加载并执行 ~/.zshrc 里的配置，使修改马上生效
>    source ~/.zshrc
>    ```

##### 安装iterm2

> 1. 官网下载安装App
>
> 2. 制作 Finder 快捷启动
>
>    1. 打开 **「自动操作」(Automator)** → 新建 → 选 **「应用程序」**→ 搜索 **「运行 AppleScript」**
>
>       ```bash
>       on run
>       	set targetPath to missing value
>       	try
>       		tell application "Finder"
>       			set targetPath to POSIX path of (target of front window as alias)
>       		end tell
>       	end try
>       	if targetPath is missing value then
>       		set targetPath to POSIX path of (path to desktop)
>       	end if
>       	tell application "iTerm"
>       		activate
>       		set newWindow to (create window with default profile)
>       		tell current session of newWindow
>       			write text "cd " & quoted form of targetPath
>       		end tell
>       	end tell
>       end run
>       ```
>
>    2. 保存到「桌面」，名字「打开iTerm」，将之拖入「应用程序」目录
>
>    3. 在「应用程序」目录，**按住 ⌘ 把「打开iTerm」拖到 Finder 工具栏**
>
>    4. 替换图标：在「应用程序」目录，右键打开「iTerm」和「打开iTerm」的简介，点一下「iTerm」简介**左上角小图标**（选中后会有一圈蓝色高亮）→ 复制 → 去到「打开iTerm」简介**左上角小图标**→ 粘贴 → Finder 工具栏的图标会自动更新
>
>       ![image-20260808145239389](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202608081452518.png)
>
> 3. 关闭内置浏览器，随后重启 iTerm
>
>    ![image-20260809002133087](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202608090021182.png)
>
> 4. 设为默认：iTerm2 -> Make ITerm2 Default Term
>
>    ![](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/20220413110312.png)
>
> 5. 快捷键
>
>    1. 光标按照单词快速移动：iTerm2 -> Settings -> Keys -> Key Bindings
>
>       修改 ⌘← 和 ⌘→ 的映射，双击进入后，选择Action为 “Send Escape Sequence”，Esc+为 ⌘← 对应 b ， ⌘→ 对应 f
>
>       ![](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/20220412205506.png)
>
>    2. 按照单词快速删除（结合Keyboard Maestro）
>
>       * 修改 ⌘+Delete 的映射，⌘+Delete 代表 control + w
>
> 6. 安装Oh my zsh [参考](https://segmentfault.com/a/1190000041138667?utm_source=sf-similar-article)
>
>    ```bash
>    # 1. 设置 oh-my-zsh 从 Gitee 镜像安装
>    export REMOTE=https://gitee.com/imirror/ohmyzsh.git
>    
>    # 2. 用 curl 下载并执行安装脚本（替代 wget）
>    sh -c "$(curl -fsSL https://cdn.jsdelivr.net/gh/ohmyzsh/ohmyzsh/tools/install.sh)"
>    
>    # 3. 打开 .zshrc 手动编辑
>    open ~/.zshrc
>    
>    # 在.zshrc文件中搜索 source $ZSH/oh-my-zsh.sh，在本句之前加一句
>    ZSH_DISABLE_COMPFIX="true"
>    
>    # 禁用oh-my-zsh自动更新：找到 DISABLE_AUTO_UPDATE 一行，将行首的注释'#'去掉
>    DISABLE_AUTO_UPDATE="true"
>    
>    source ~/.zshrc
>    ```
>
> 7. 安装PowerFonts字体
>
>    ```bash
>    1. 下载：https://github.com/powerline/fonts
>    2. 解压
>    3. 进入文件夹：cd fonts-master
>    4. 安装：./install.sh
>    ```
>
> 8. 设置字体
>
>    * iTerm2 -> Settings -> Profiles -> Text，在Font区域选中Change Font，然后找到Meslo LG字体，有L、M、S可选
>
>    ![](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/20220413112345.png)
>
> 9. 配色方案
>
>    iTerm2 -> Settings -> Profiles -> Colors -> Color Presets
>
>    ![image-20241222090429902](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20241222090429902.png)
>
> 10. 设置主题
>
>     ```bash
>     open ~/.zshrc
>     # 搜索'ZSH_THEME'，修改为ZSH_THEME="agnoster"
>     source ~/.zshrc
>     ```
>
> 11. 设置语法高亮
>
>     ```bash
>     brew install zsh-syntax-highlighting
>     输出To activate the syntax highlighting, add the following at the end of your .zshrc:
>       source /usr/local/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
>     
>     open ~/.zshrc
>     
>     最后插入一行：source /usr/local/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
>     
>     source ~/.zshrc
>     ```
>
> 12. 自动提示与命令补全
>
>     ```bash
>     下载 https://github.com/zsh-users/zsh-autosuggestions，解压并改名为 zsh-autosuggestions
>     open ~/.oh-my-zsh/plugins
>     # 将 zsh-autosuggestions 拖入目录 ~/.oh-my-zsh/plugins
>     open ~/.zshrc
>     
>     搜索'plugins'，修改为 plugins=(zsh-autosuggestions)
>     source ~/.zshrc
>     ```
>
> 13. 隐藏名字和主机名
>
>     ```bash
>     open ~/.oh-my-zsh/themes
>                                                                                                     
>     打开agnoster.zsh-theme文件，找到prompt_context()函数，替换为
>     prompt_context() {
>       if [[ "$USERNAME" != "$DEFAULT_USER" || -n "$SSH_CLIENT" ]]; then
>         prompt_segment black default "Sai"
>       fi
>     }
>                                                                                                     
>     source ~/.oh-my-zsh/themes/agnoster.zsh-theme
>     ```
>

##### mpv

> ```bash
> brew install mpv --cask
> 
> # 打开 mpv 一次
> # 创建 input.conf 文件
> echo >> ~/.config/mpv/input.conf
> 
> # 打开 input.conf 文件
> open ~/.config/mpv/input.conf
> 
> # 复制到该文件
> # ----------------------------------------
> # 1. 键盘方向键（按键直觉：左退右进，上加下减）
> # ----------------------------------------
> LEFT seek -2 exact
> RIGHT seek 2 exact
> UP add volume 2
> DOWN add volume -2
> 
> # ----------------------------------------
> # 2. 触控板 / 鼠标手势（对齐 Mac 自然滚动）
> # ----------------------------------------
> # 双指左右滑动
> AXIS_LEFT seek 2 exact
> AXIS_RIGHT seek -2 exact
> 
> # 双指上下滑动调节音量（调换正负号以对齐自然滚动）
> WHEEL_UP add volume 2
> WHEEL_DOWN add volume -2
> 
> Ctrl + O 保存，Enter 键确认保存，Ctrl + X 退出 nano 编辑器
> 
> # 创建 mpv.conf 文件
> echo >> ~/.config/mpv/mpv.conf
> 
> # 打开 mpv.conf 文件
> open ~/.config/mpv/mpv.conf
> 
> # 播放当前文件时无限循环
> loop-file=inf
> ```
>
> * 缩放MPV：按住 control + 滚动面板/滚动鼠标滚轮
>
> * 设置mpv多开
>
>   1. 打开Script Editor
>
>      ```bash
>      on run
>          do shell script "open -n /Applications/mpv.app"
>          tell application "mpv" to activate
>      end run
>
>      on open theFiles
>          repeat with theFile in theFiles
>              -- 对路径进行适当的转义
>              set filePath to POSIX path of theFile
>              set escapedPath to quoted form of filePath
>              do shell script "open -na /Applications/mpv.app --args " & escapedPath
>          end repeat
>          tell application "mpv" to activate
>      end open
>
>      ```
>
>   2. 保存
>
>      1. 名称：mpv multiple
>      2. 文件格式：应用程序
>
>   3. 将 mpv multiple 拖入应用程序，修改视频文件的默认打开方式

##### yt-dlp

> **先安装FFmpeg、ffprobe**
>
> * [下载](https://evermeet.cx/ffmpeg/)：右侧版本 ffmpeg-8.1.2.7z - Download as ZIP，解压得到可执行文件 ffmpeg
>
>   ```bash
>   # 下面是在 base 环境里安装
>   sudo mkdir -p /usr/local/bin
>   sudo mv ~/Downloads/ffmpeg /usr/local/bin/
>   sudo chmod +x /usr/local/bin/ffmpeg
>   sudo xattr -dr com.apple.quarantine /usr/local/bin/ffmpeg
>   ffmpeg -version
>
>   # 下面是在 conda 的 py3.10 环境里安装
>   conda activate py3.10
>   conda install ffmpeg -c conda-forge
>   which ffmpeg
>   ```
>
> * [下载](https://evermeet.cx/ffmpeg/)：右侧版本 ffprobe-8.1.2.7z - Download as ZIP，解压得到可执行文件 ffprobe
>
>   ```bash
>   sudo mkdir -p /usr/local/bin
>   sudo mv ~/Downloads/ffprobe /usr/local/bin/
>   sudo chmod +x /usr/local/bin/ffprobe
>   sudo xattr -dr com.apple.quarantine /usr/local/bin/ffprobe
>   ffprobe -version
>   ```
>
> **再安装 yt-dlp**
>
> ```bash
> python3 -m pip install yt-dlp
> 
> # 把路径加到 PATH
> echo 'export PATH="$HOME/Library/Python/3.9/bin:$PATH"' >> ~/.zshrc
> source ~/.zshrc
> ```
>
> > 直接下载往往被限制分辨率，增加参数可模拟浏览器
>
> **用法**
>
> ```bash
> # 直接下载最高品质视频
> yt-dlp --cookies-from-browser chrome URL
> 
> # 查看有哪些字幕（有些字幕需要登录账号才能下载，因此最好用 cookies）
> yt-dlp --cookies-from-browser chrome --list-subs URL
>       Language Formats
>       danmaku  xml    # 弹幕
>       zh       srt    # 字幕
> 
> # 下载字幕
> yt-dlp --cookies-from-browser chrome --write-sub --sub-lang zh --sub-format srt URL
> 
> # 下载视频和所有字幕
> yt-dlp --cookies-from-browser chrome --write-sub --all-subs URL
> 
> # 下载指定ID的视频
> yt-dlp -f ID --cookies-from-browser chrome URL
> 
> # 下载列表
> yt-dlp --yes-playlist --cookies-from-browser chrome URL
> ```
>
> ![img](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202308271236418.png)
>
> ```bash
> # 查看视频所有类型
> yt-dlp -F --cookies-from-browser chrome URL
> 
> # 下载视频（不包含音频）
> yt-dlp -f 242 --cookies-from-browser chrome URL
> 
> # 下载音频（不包含视频）
> yt-dlp -f 230 --cookies-from-browser chrome URL
> 
> # 下载视频 + 音频
> yt-dlp -f 242+ 230 --cookies-from-browser chrome URL    # 默认mkv
> yt-dlp -f 230 --cookies-from-browser chrome --remux-video mp4 URL    # 转mp4
> ```

##### ffmpeg

> * 切割视频
>
>   ```bash
>   # 第1种方法：截取第6分钟15秒 - 第11分钟25秒之间的视频，共截取时长为5分10秒的片段
>   # 特点：切割精准，但可能采不到关键帧，开头出现黑屏
>   ffmpeg -i "input.mp4" -ss 00:06:15 -to 00:11:25 -c copy "output.mp4"
>   
>   # 第2种方法，切割第6分钟15秒 - 第11分钟25秒之间的视频，共截取时长为5分10秒的片段
>   # 特点：切割不够精准，但开头没有黑屏
>   ffmpeg -ss 00:06:15 -to 00:11:25 -accurate_seek -i "input.mp4" -codec copy -avoid_negative_ts 1 "output.mp4"
>   
>   # 第3种方法，从第6分钟15秒开始，共截取时长为2分25秒的片段
>   # 特点：没有黑屏
>   ffmpeg -ss 00:06:15 -i "input.mp4" -to 00:02:25 -vcodec copy -acodec copy -y "output.mp4"
>   ```
>
> * 合并视频
>
>   1. 创建一个文本文件`filelist.txt`
>
>      ```bash
>      file 'input1.mp4'
>      file 'input2.mp4'
>      file 'input3.mp4'
>      ```
>
>   2. 命令行
>
>      ```bash
>      ffmpeg -f concat -safe 0 -i filelist.txt -c copy output.mp4
>      ```
>
> * 视频转换格式
>
>   1. mp4 转视频 avi
>
>      ```bash
>      ffmpeg -i video.mp4 video.avi
>      
>      #如果想维持源视频文件的质量，使用 -qscale 0 参数
>      ffmpeg -i video.mp4 -qscale 0 video.avi
>      ```
>
>   2. mp4 转视频 mp3
>
>      ```bash
>      ffmpeg -i input.mp4 -vn output.mp3
>      ```
>
> * OBS录制的视频转一下，QuickTime 才能修剪
>
>   ```bash
>   ffmpeg -i "2026-08-02 15-41-16.mp4" -c copy -movflags +faststart "2026-08-02.mp4"
>   ```

##### 禁用istatmenus自动更新

> ```bash
> backup="$HOME/Desktop/iStat-All-Cache-Backup-$(date '+%Y%m%d-%H%M%S')"
> mkdir -p "$backup"
> 
> # 暂时停止菜单栏和后台助手，避免清理过程中自动重建缓存
> launchctl bootout "gui/$UID" \
> "$HOME/Library/LaunchAgents/com.bjango.istatmenus.status.plist" 2>/dev/null
> 
> launchctl bootout "gui/$UID" \
> "$HOME/Library/LaunchAgents/com.bjango.istatmenus.agent.plist" 2>/dev/null
> 
> # 结束设置程序、更新器及其网页子进程
> killall "iStat Menus" 2>/dev/null
> killall "iStat Menus Updater" 2>/dev/null
> pkill -f 'com\.bjango\.istatmenus\.updater|updates\.istatmenus\.app' 2>/dev/null
> 
> sleep 1
> 
> # 隔离主程序、菜单栏、后台代理和更新器的全部网络缓存
> for area in Caches WebKit HTTPStorages; do
>     for bundle in \
>         com.bjango.istatmenus \
>         com.bjango.istatmenus.status \
>         com.bjango.istatmenus.agent \
>         com.bjango.istatmenus.updater
>     do
>         source_path="$HOME/Library/$area/$bundle"
> 
>         if [[ -e "$source_path" ]]; then
>             mv "$source_path" "$backup/${area}-${bundle}"
>         fi
>     done
> done
> 
> # 重新加载后台助手和菜单栏
> launchctl bootstrap "gui/$UID" \
> "$HOME/Library/LaunchAgents/com.bjango.istatmenus.agent.plist"
> 
> launchctl bootstrap "gui/$UID" \
> "$HOME/Library/LaunchAgents/com.bjango.istatmenus.status.plist"
> 
> launchctl kickstart -k "gui/$UID/com.bjango.istatmenus.agent"
> launchctl kickstart -k "gui/$UID/com.bjango.istatmenus.status"
> 
> echo "全部iStat网络缓存已隔离到：$backup"
> ```

##### 安装Node

> * Surge Clash Verge 代理 VPN
>
>   ![image-20260802223540998](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202608022235080.png)
>
> * Clash Verge  代理 VPN
>
>   ![image-20261011113128906](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202610111131017.png)
>
> [Node官网](https://nodejs.org/en/download/current)
>
> ```bash
> # 使用代理下载并安装 nvm
> export https_proxy=http://127.0.0.1:8234 http_proxy=http://127.0.0.1:8234 all_proxy=socks5://127.0.0.1:8234 && curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.6/install.sh | bash
> 
> # 立即在当前终端启用 NVM
> \. "$HOME/.nvm/nvm.sh"
> 
> # 下载并安装 Node.js:
> nvm install 26
> 
> # 验证 Node.js 版本:
> node -v # Should print "v26.5.1".
> 
> # 验证 npm 版本:
> npm -v # Should print "11.17.0".
> ```

##### Itsycal安装后隐藏系统日期

> ```bash
> defaults write com.apple.menuextra.clock DateFormat -string "HH:mm"
> killall SystemUIServer
> killall ControlCenter
> ```

##### Alfred配置

> 1. 取消 Spotlight 聚焦 的快捷键，让给 Alfred
>
>    ![image-20260804125750030](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202608041257082.png)
>
> 2. Alfred 只搜索固定范围的目录
>
>    ![image-20260804130728428](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202608041307481.png)
>
> 3. Alfred 常用文件操作
>
>    ![](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/20220413143409.png)
>
>    * **Quick Search**：最常用，`Space + 关键字`快速启用打开文件，功能类似于使用 `Open + 关键字`
>
>    * **Inside Files**：最常用，`in + 关键字`查找包含查询字的文件
>
>      * 当连续的长关键词无法搜出来的时候，可以尝试在关键词之间加空格
>
>        ![image-20260804131712970](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202608041317038.png)

##### Typora + GitHub搭建图床

> 1. 创建 GitHub 图床
>
>    > 创建的token只展示一次，要好好保存
>
>    ![image-20241223100207621](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20241223100207621.png)
>
> 2. PicGo 做上传中转
>
>    > 1. PicGo 设置
>    >
>    >    * 设定仓库名的时候，是按照“账户名/仓库名”的格式填写
>    >
>    >      * 如 jiangsai0502/PicBedRepo
>    >
>    >    * 分支名统一填写“master”
>    >
>    >    * 将之前的Token黏贴在这里：`74d803fcee14a9c36a8f1f387e5085446c2489f1`
>    >
>    >    * 存储路径可以写成img/，这样会在repository下创建一个“img”文件夹
>    >
>    >    * 自定义域名的作用是，在上传图片后成功后，PicGo会将“自定义域名+上传的图片名”生成的访问链接，放到剪切板上https://raw.githubusercontent.com/账户名/仓库名/分支名，自定义域名需要按照这样去填写
>    >
>    >      * 如https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master
>    >
>    >    * PicGo报错
>    >
>    >      ![image-20241107173202457](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20241107173202457.png)
>    >
>    > 2. Typora 设置（Typora 的语言必须调成中文，上传服务才能看到PicGo.app）
>    >
>    >    ![image-20240504172744911](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202405041727992.png)
>
> 3. Typora 自己上传
>
>    > 1. 写配置文件
>    >
>    >    ```bash
>    >    mkdir -p ~/bin
>    >    cat > ~/.github-picbed.json <<'EOF'
>    >    {
>    >      "repo": "用户名/PicBedRepo",    # 固定的
>    >      "branch": "main",    # 固定的
>    >      "path": "img/",    # 固定的
>    >      "customUrl": "",    # 固定的
>    >      "token": "github_pat_在这里粘贴你的token"    # 每次生成只展示一次
>    >    }
>    >    EOF
>    >    chmod 600 ~/.github-picbed.json
>    >    ```
>    >
>    > 2. 安装上传脚本
>    >
>    >    ```bash
>    >    cat > ~/bin/github-picbed <<'SCRIPT'
>    >    #!/bin/bash
>    >    # github-picbed — upload local images to a GitHub repo and print their public URLs.
>    >    # Usage: github-picbed <image> [image ...]
>    >    # stdout: one URL per line (nothing else, so Typora can read it directly).
>    >    # stderr: diagnostics.
>    >    #
>    >    # Config: ~/.github-picbed.json
>    >    #   {"repo":"owner/name","branch":"master","path":"img/","customUrl":"","token":"ghp_..."}
>    >    
>    >    set -uo pipefail
>    >    
>    >    CONFIG="$HOME/.github-picbed.json"
>    >    [ -f "$CONFIG" ] || { echo "missing config: $CONFIG" >&2; exit 1; }
>    >    
>    >    field() { /usr/bin/python3 -c "import json,sys;print(json.load(open(sys.argv[1]))[sys.argv[2]])" "$CONFIG" "$1" 2>/dev/null; }
>    >    
>    >    REPO="$(field repo)"
>    >    BRANCH="$(field branch)"
>    >    DIR="$(field path)"
>    >    CUSTOM="$(field customUrl)"
>    >    TOKEN="$(field token)"
>    >    
>    >    [ -n "$REPO" ] && [ -n "$TOKEN" ] || { echo "config incomplete: repo/token required" >&2; exit 1; }
>    >    BRANCH="${BRANCH:-master}"
>    >    [ -n "$DIR" ] || DIR="img/"
>    >    case "$DIR" in */) ;; *) DIR="$DIR/" ;; esac
>    >    
>    >    urlencode() {
>    >      /usr/bin/python3 -c "import sys,urllib.parse;print(urllib.parse.quote(sys.argv[1]))" "$1"
>    >    }
>    >    
>    >    upload_one() {
>    >      local file="$1"
>    >      [ -f "$file" ] || { echo "not a file: $file" >&2; return 1; }
>    >    
>    >      local ext="${file##*.}"
>    >      local base
>    >      base="$(basename "$file")"
>    >      base="${base%.*}"
>    >      # Keep names readable (CJK included); only neutralise characters that break paths.
>    >      base="$(/usr/bin/python3 -c 'import re,sys
>    >    s=sys.argv[1].replace(" ","-")
>    >    s=re.sub(r"[\x00-\x1f/\\:]","-",s)
>    >    s=s.strip("-")
>    >    print(s)' "$base")"
>    >      # timestamp prefix keeps names unique without a conflict check
>    >      local name
>    >      name="$(date +%Y%m%d%H%M%S)-${base}.${ext}"
>    >      local remote="${DIR}${name}"
>    >    
>    >      local content
>    >      content="$(base64 -i "$file" | tr -d '\n')"
>    >    
>    >      local body
>    >      body="$(/usr/bin/python3 -c '
>    >    import json,sys
>    >    print(json.dumps({"message":"upload "+sys.argv[1],"branch":sys.argv[2],"content":sys.argv[3]}))
>    >    ' "$name" "$BRANCH" "$content")"
>    >    
>    >      local code
>    >      code="$(curl -sS -o /tmp/github-picbed.resp -w '%{http_code}' \
>    >        -X PUT "https://api.github.com/repos/${REPO}/contents/$(urlencode "$remote")" \
>    >        -H "Authorization: Bearer ${TOKEN}" \
>    >        -H "Accept: application/vnd.github+json" \
>    >        -H "X-GitHub-Api-Version: 2022-11-28" \
>    >        -H "Content-Type: application/json" \
>    >        -d "$body")"
>    >    
>    >      if [ "$code" != "201" ]; then
>    >        echo "upload failed ($code) for $file" >&2
>    >        head -c 400 /tmp/github-picbed.resp >&2; echo >&2
>    >        return 1
>    >      fi
>    >    
>    >      local url
>    >      if [ -n "$CUSTOM" ]; then
>    >        url="${CUSTOM%/}/$(urlencode "$remote")"
>    >      else
>    >        url="https://raw.githubusercontent.com/${REPO}/${BRANCH}/$(urlencode "$remote")"
>    >      fi
>    >      echo "$url"
>    >    }
>    >    
>    >    status=0
>    >    for f in "$@"; do
>    >      upload_one "$f" || status=1
>    >    done
>    >    exit $status
>    >    SCRIPT
>    >    
>    >    chmod +x ~/bin/github-picbed
>    >    ```
>    >
>    > 3. 先在命令行验一次（不要跳过）
>    >
>    >    ```bash
>    >    ~/bin/github-picbed ~/Desktop/test.png    # 随便找一张图 ~/Desktop/test.png
>    >    ```
>    >
>    >    预期：**只输出一行** `https://raw.githubusercontent.com/用户名/PicBedRepo/main/img/时间戳-test.png`
>    >
>    > 4. 配置 Typora
>    >
>    >    1. Typora → 偏好设置 → 图像
>    >    2. 插入图片时：选 **「上传图片」**（这是"粘贴即上传"的开关）
>    >    3. 上传服务设定：
>    >       1. 上传服务：自定义命令
>    >       2. 命令：填绝对路径`/Users/你的用户名/bin/github-picbed`
>    >    4. 点 「验证图片上传选项」，等几秒，出现 **「成功上传图片并获得新的 URL」** 并列出 `https://raw...` 即通过。
>    >    5. 关键一步：完全退出 Typora（`⌘Q`），再重新打开
>    >
>    >    ![image-20261109112421420](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/20261109112421-image-20261109112421420.png)
>
>    

1. Typora设置

   > 1. 展示设置：增加行宽
   >
   >    > ![](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202312161642913.png)
   >
   > 2. 打印设置
   >
   >    1. 页边距
   >
   >       > ![](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202310261112999.png)
   >
   >    2. [行距](https://www.twblogs.net/a/5db288f8bd9eee310d9fd66c/?lang=zh-cn)
   >
   >       > 1. 微调`body`中的`line-height`参数
   >       > 2. 关闭文件重新打开，修改即可生效
   >       >
   >       > ![](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202310261109296.png)

##### Mac Mouse Fix

>![image-20260724222539542](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202607242225621.png)
>
>1. 鼠标缩放图片：Option + 鼠标滚轮（若缩放过快，则在mos中将该app设为例外）
>2. 鼠标左右滚动图片：Shift + 鼠标滚轮

##### Longshot

> ![image-20260726183433793](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202607261834855.png)

##### sublime配置

> 1. 安装
>
>    > ⌘+⇧+P，输入install package，回车自动安装
>
>    > [无法加载 install package](https://www.tangxdou.com/2024/05/24/%E8%A7%A3%E5%86%B3%E6%96%B0%E7%89%88%E6%9C%ACMacOS%E4%B8%8BSublimeText4packagecontrol%E6%97%A0%E6%B3%95%E5%8A%A0%E8%BD%BD%E9%97%AE%E9%A2%98/)，因为新版本的 macos 不支持旧版package control 
>    >
>    > 1. [下载 beta 版本的 package control 插件](https://github.com/wbond/package_control/releases/download/4.0.0-beta8/Package.Control.sublime-package)，下载后将`Package.Control.sublime-package`改名为`Package Control.sublime-package`（去掉.加个空格）
>    > 2. Settings - Browser packages，找到同级目录Installed Packages，将`Package Control.sublime-package`拖入该目录
>    > 3. 重启 sublime
>
> 2. 解决乱码问题
>
>    > ⌘+⇧+P，输入install package，弹出框，输入ConvertToUTF8,回车自动安装
>
> 3. 中文汉化包
>
>    > ⌘+⇧+P，输入install package，弹出框，输入ChineseLocalizations，回车自动安装
>
> 4. Ayu主题
>
>    > ⌘+⇧+P，输入install package，弹出框，输入ayu，回车自动安装
>    >
>    > 选择主题：ayu: Activate theme，选择，回车

##### Karabiner

> 问题：连外接键盘时，键位不对应
>
> 1. 修改单个键位
>
>    > ![image-20240827025736308](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20240827025736308.png)
>    >
>    > 
>
> 2. 修改组合快捷键[参考](https://blog.csdn.net/qq_26012495/article/details/88539120)
>
> 3. 新建MyShortcut.json，放入`~/.config/karabiner/assets/complex_modifications`
>
>    > ```css
>    > {
>    > "title": "JiangSai",
>    > "rules": [
>    >  {
>    >    "description": "锁屏",
>    >    "manipulators": [
>    >      {
>    >        "type": "basic",
>    >        "from": {
>    >          "key_code": "l",
>    >          "modifiers": {
>    >            "mandatory": ["command"]
>    >          }
>    >        },
>    >        "to": [
>    >          {
>    >            "key_code": "q",
>    >            "modifiers": [
>    >              "command",
>    >              "control"
>    >              ]
>    >          }
>    >        ]
>    >      }
>    >    ]
>    >  },
>    >  {
>    >    "description": "录音-新建",
>    >    "manipulators": [
>    >      {
>    >        "type": "basic",
>    >        "from": {
>    >          "key_code": "1",
>    >          "modifiers": {
>    >            "mandatory": ["option"]
>    >          }
>    >        },
>    >        "to": [
>    >          {
>    >            "key_code": "r",
>    >            "modifiers": [
>    >              "shift",
>    >              "command"
>    >              ]
>    >          }
>    >        ]
>    >      }
>    >    ]
>    >  }
>    > ]
>    > }
>    > ```
>
> 4. preference - complex modification - add rule - 第一行Anki_cloze内的命令"Change command+option+shift+c key to command+3"点击"Enable"
>
> 5. grave_accent_and_tilde即键盘esc下方的`

##### [Fader 单独控制每个 App 的音量](https://github.com/pantafive/fader)

##### 罗技鼠标Logitech G HUB

> ![image-20260816112641694](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202608161128970.png)
>
> ![image-20260724232614638](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202607242326698.png)
>
> 1. 关闭板载内存
>
> 2. DPI：第1个启用：灵敏度 - 2400；剩余都关闭
>
> 3. 侧键快捷键
>    1. 分配 -宏 - 新建宏 - 不重复 - 立即开始 - 记录按键 - 停止录制
>       1. 全屏左滑宏：control ⌃ + ArrowLift ←
>
>       2. 全屏右滑宏：control ⌃ + ArrowRight →
>       3. 窗口管理 宏：control ⌃ + ArrowUp ↑
>
>    2. 将新建的「全屏左滑宏」拖到侧上键；将新建的「全屏右滑宏」拖到侧下键
>
> 4. 保存设置
>    1. 开启板载内存模式：「关闭」->「开启」
>
>    2. 保存到「桌面 默认」 - 等待保存完成
>
>    3. 关闭板载内存模式：「开启」->「关闭」
>
> 5. 开启板载内存
>

##### OBS

> [参考](https://www.bilibili.com/video/BV1PYASeLEb6)
>
> * 基础设置
>
>   ![image-20260804123309585](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202608041233687.png)
>
> * 去除环境音
>
>   ![image-20250315230635808](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20250315230635808.png)
>
> * 画质提升
>
>   ![image-20250319003024248](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20250319003024248.png)
>
> * 外接屏幕调整尺寸
>
>   ![image-20260706225358439](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20260706225358439.png)
>
> **OBS 录制 副屏 Atas + 主屏 下单界面**
>
> * 宽屏方案
>
>   ![image-20261010174625871](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202610101746989.png)
>
>   ![image-20261010175921964](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202610101759040.png)
>
> * 正常屏方案
>
>   ![Longshot 2026-10-10 20.32.04](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202610102033165.tiff)

##### PDF Expert 禁止更新

> PDF /Applications/PDF Expert.app/Contents/Info.plist
>
> ```
> <key>SUFeedURL</key>
> <string>https://downloads.pdfexpert.com/release/appcast.xml</string>
> ```
>
> > 删除`https://downloads.pdfexpert.com/release/appcast.xml`
>
> ```
> <key>SUEnableAutomaticChecks</key>
> <string>YES</string>
> ```
>
> > `YES`改成`NO`
>
> ```
> <key>SUScheduledCheckInterval</key>
> <string>86400</string>
> ```
>
> > `86400`改成`3153600000`（100年）

##### VPN自检流程 [教程](https://www.youtube.com/watch?v=_CMNgW3r_9g)

1. 获取当前vpn的IP

   ![image-20260404225014554](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20260404225014554.png)

2. 检测IP

   ![image-20260404225432899](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/image-20260404225432899.png)

##### Parallels

1. 设置项

   ![image-20260902174503285](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202609021745365.png)

##### 屏蔽更新

* 改 /etc/hosts

  ```bash
  # 在 nano 中修改，Control+O 保存、回车确认、Control+X 退出
  sudo nano /etc/hosts
  ```

  ```bash
  # 系统默认配置，请勿修改
  127.0.0.1	localhost
  255.255.255.255	broadcasthost
  ::1             localhost
  
  # 屏蔽 iStat Menus 更新提示
  127.0.0.1 updates.istatmenus.app
  ::1 updates.istatmenus.app
  
  # 屏蔽 Parallels Desktop 更新提示
  127.0.0.1 update.parallels.com
  127.0.0.1 download.parallels.com
  127.0.0.1 desktop.parallels.com
  127.0.0.1 static.parallels.com
  ::1 update.parallels.com
  ::1 download.parallels.com
  ::1 desktop.parallels.com
  ::1 static.parallels.com
  
  # 屏蔽 Sogou 更新提示
  0.0.0.0 macime.sogou.com
  0.0.0.0 get.sogou.com
  0.0.0.0 p3p.sogou.com
  0.0.0.0 ping.pinyin.sogou.com
  0.0.0.0 cdn2.ime.sogou.com
  
  # 屏蔽 JianYing 更新提示
  0.0.0.0 frontier100-normal.zijieapi.com
  0.0.0.0 lumi-effect.zijieapi.com
  0.0.0.0 feed-api.capcutapi.com
  0.0.0.0 feed-api.capcut.com
  
  # 屏蔽 macOS 更新提示
  127.0.0.1 gdmf.apple.com
  127.0.0.1 mesu.apple.com
  127.0.0.1 swscan.apple.com
  127.0.0.1 swdist.apple.com
  127.0.0.1 swcdn.apple.com
  127.0.0.1 swdownload.apple.com
  127.0.0.1 swquery.apple.com
  127.0.0.1 updates.cdn-apple.com
  127.0.0.1 updates-http.cdn-apple.com
  127.0.0.1 oscdn.apple.com
  127.0.0.1 appldnld.apple.com
  ::1 gdmf.apple.com
  ::1 mesu.apple.com
  ::1 swscan.apple.com
  ::1 swdist.apple.com
  ::1 swcdn.apple.com
  ::1 swdownload.apple.com
  ::1 swquery.apple.com
  ::1 updates.cdn-apple.com
  ::1 updates-http.cdn-apple.com
  ::1 oscdn.apple.com
  ::1 appldnld.apple.com
  ```

* 刷新 DNS 缓存

  ```bash
  sudo dscacheutil -flushcache
  sudo killall -HUP mDNSResponder
  ```
  
* 关掉自动检查

  ```bash
  P=/Library/Preferences/com.apple.SoftwareUpdate.plist
  sudo defaults write $P AutomaticCheckForUpdates -bool false
  sudo defaults write $P AutomaticDownload -bool false
  sudo defaults write $P AutomaticallyInstallMacOSUpdates -bool false
  sudo defaults write $P ConfigDataInstall -bool false
  sudo defaults write $P CriticalUpdateInstall -bool false
  sudo defaults delete $P RecommendedUpdates 2>/dev/null
  sudo killall softwareupdated; sudo killall cfprefsd
  # softwareupdated 会被 launchd 立刻重启，属正常，不用管
  ```

* 关掉通知代理

  ```bash
  launchctl disable gui/$(id -u)/com.apple.SoftwareUpdateNotificationManager
  
  # 验证，期望： "com.apple.SoftwareUpdateNotificationManager" => disabled
  launchctl print-disabled gui/$(id -u) | grep SoftwareUpdateNotificationManager
  
  # 回滚
  launchctl enable gui/$(id -u)/com.apple.SoftwareUpdateNotificationManager
  ```
  
  
  
* 系统设置手动确认

  * **通用 > 软件更新 > ⓘ** —— `自动更新`、`下载新更新`、`安装 macOS 更新`、`安装安全响应` 全部关闭
  
  * **通知 > 软件更新** —— 关闭通知（系统没列出来就跳过）
  
  * **通用 > 软件更新** 停在「无法检查更新」是**正常且预期**的，说明屏蔽生效
  
* 验证是否生效

  ```bash
  echo "1) 自动检查是否关闭（期望 0）"
  defaults read /Library/Preferences/com.apple.SoftwareUpdate AutomaticCheckForUpdates
  
  echo "2) 待装列表（期望 () 或 does not exist，两者都算对）"
  defaults read /Library/Preferences/com.apple.SoftwareUpdate RecommendedUpdates 2>&1
  
  echo "3) 通知代理是否禁用（期望 => disabled）"
  launchctl print-disabled gui/$(id -u) | grep SoftwareUpdateNotificationManager
  
  echo "4) 更新域名是否连不上（期望 000）"
  curl -m 5 -o /dev/null -s -w '%{http_code}\n' https://gdmf.apple.com/v2/pmv
  
  echo "5) 系统层检查（期望报「不能连接到软件更新服务器」）"
  softwareupdate --list
  
  echo "6) Xcode 未受影响（期望正常版本号）"
  xcodebuild -version
  
  # 不要用 pgrep 判断：代理禁用后旧进程仍在跑，重启前永远有输出。
  # 也不要用 LastSuccessfulDate 判断：扫描失败时它照样更新（今天 10:13 更新了，同时 LastResultCode = 100）。
  ```

##### iPhone 桌面展示多张照片

![image-20261101122628272](https://raw.githubusercontent.com/jiangsai0502/PicBedRepo/master/img/202611011226403.png)
