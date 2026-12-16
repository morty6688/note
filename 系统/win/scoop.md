# Scoop

[返回优先事项](优先事项.md)

### 基本安装

#### 安装

在非管理员 Windows PowerShell 5.1 中运行（路径中的 v1.0 不代表实际版本）：

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
irm https://get.scoop.sh | iex
```

0. 如果首次安装需要代理，先启动本地代理，用下面的命令替代上面的 `irm` 安装命令：

   ```powershell
   Invoke-RestMethod https://get.scoop.sh -Proxy 'http://127.0.0.1:1130' -OutFile "$env:TEMP\scoop-install.ps1"
   & "$env:TEMP\scoop-install.ps1" -Proxy 'http://127.0.0.1:1130'
   ```

1. 安装后先配置代理，再安装 Git、添加 extras、安装 PowerShell 7 和 Terminal（不使用代理时跳过代理命令）：

   ```powershell
   scoop config proxy 127.0.0.1:1130
   scoop install git
   git config --global http.proxy 'socks5://127.0.0.1:1130'
   scoop bucket add extras
   scoop install pwsh windows-terminal
   ```

   - PowerShell 7 当前包名是 `pwsh`，不是 `powershell`。
   - [git配置与问题记录](../general%20tools/git/config&problem.md)，完成基本配置。
   - [win terminal配置](software/win_terminal.md)：备份原配置，安装、配置并验证 Scoop 版能正常启动后，再卸载商店版。
   - 取消 Scoop 代理：`scoop config rm proxy`；取消 Git 代理：`git config --global --unset http.proxy`。

2. 添加仓库

   ```
   scoop bucket add java
   scoop bucket add versions
   scoop bucket add nonportable
   scoop bucket add sysinternals
   scoop bucket add nirsoft-alternative https://github.com/ScoopInstaller/Nirsoft.git
   scoop update
   ```
   
3. 进阶配置

   - [git配置与问题记录](../general%20tools/git/config&problem.md)，完成进阶配置
   - PowerShell 7：更新自身时切换到 Windows PowerShell 5.1，执行 `scoop update pwsh`。同时记得设置两个powershell的别名，见[powershell](software/powershell.md)
   - 在vs code里select default profile：git bash

4. aria2

    ```
    scoop install aria2
    scoop config aria2-split 32
    scoop config aria2-max-connection-per-server 16
    scoop config aria2-min-split-size 1M
    ```

    - 有时候aria2会有问题：

      ```
      scoop config aria2-enabled false
      ```

#### 安装与下载失败

- 下载中断、缓存不完整或哈希校验失败时，清除对应包缓存后重试，不要跳过哈希校验：

  ```powershell
  scoop cache rm pwsh
  scoop install pwsh
  ```

- 仓库完整拉取过慢时可使用浅克隆。以下仅适用于 extras 首次添加失败、没有需要保留的本地修改的情况；自定义 Scoop 安装路径时需替换目录：

  ```powershell
  scoop bucket rm extras
  git clone --depth=1 https://github.com/ScoopInstaller/Extras "$env:USERPROFILE\scoop\buckets\extras"
  scoop bucket list
  ```

  确认仓库的 Manifests 数量正常再继续安装。

#### 其他用法

##### 更新

```
sl
# 列出全部可更新软件
ss
# 全部更新
sup -a

# 禁止某个软件更新
sho git
# 取消
suh git
```

##### 清除缓存（安装失败时清除残留）

```
s cache
s cache rm qbittorrent
s cache rm -a
```

##### 删除旧版本

```
scu -a
```

##### 软件信息

```
s info openjdk
```

### 开发工具安装

```
si openjdk25 maven gradle visualvm python312 poetry uv extras/anaconda3 go protobuf solidity rustup mitmproxy
```

#### 编程相关scoop软件

```
si ripgrep make pandoc latex switchhosts telnet innounp orange dbeaver
```

- 其他可选：tabby，filezilla

#### 具体语言配置

##### java

- 历史遗留oracle-jdk1.8：https://github.com/frekele/oracle-java/releases/tag/8u202-b08

- [idea](https://www.jetbrains.com/idea/download/)（vibe coding大环境下，用处已经很有限了，可能就跑一下http文件和启动项目这种地方还有点用）

  - 常见问题：

    - winnat问题，重启网络（使用管理员模式）：

      ```
      net stop winnat
      net start winnat
      ```

      - IDEA有时会卡在开始界面无法启动，查idea.log发现是`java.net.BindException: *Address already in use*: *bind*`，这说明IDEA启动需要的端口被占用，使用该命令重启

      - 有时idea启动应用说端口被占用，但是使用`netstat -ano|findstr 8080 `结果为空，可能是端口处于tcp排除范围，使用`netsh interface ipv4 show excludedportrange protocol=tcp`可以看到排除范围，这时也可以用上述命令重启

      - 改变某个文件夹的分隔符：*File* → *File Properties*→ *Line Separators*，重新格式化也可以在右键菜单里找到

    - 有时打开idea发现没有显示root目录：*File* → *Project Structure* → *Modules*, clicked on + and then *Import Module*, found root folder, selected it and it worked；**或者删除.idea然后重新右键菜单打开当前项目，不要从idea的最近项目里打开**

    - 有时启动项目报一个奇怪的错类似`input length = 1`，需要修改file encoding项为utf-8，这个选项每次启动新项目都会重置，很奇葩

    - terminal修改path：`C:\Users\morty\scoop\apps\git\current\bin\bash.exe`，设置选中时复制

    - 其他设置可以直接同步

- maven换源（~/.m2）：

  - 阿里云仓库：[链接](https://maven.aliyun.com/)
  - 配置文件：[settings.xml](software/resources/settings.xml)

- gradle代理（放到gradle user home/.gradle）：[gradle.properties](software/resources/gradle.properties)

- （可选）visualvm启动：

  ```
  visualvm --jdkhome "C:\Users\morty\scoop\apps\ojdkbuild8\current"
  ```

  然后安装插件

##### python

- python312是兼容性比较好的一个版本

- [换阿里源](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/)

  ```
  python -m pip install -i https://mirrors.aliyun.com/pypi/simple/ --upgrade pip
  ```

  ```
  pip config set global.index-url https://mirrors.aliyun.com/pypi/simple/
  ```

  - 查看

    ```
    pip config get global.index-url
    ```

    ```
    pip config list
    ```

  - **有一个bug还未修复，会导致pip upgrade失败**：详见[link](https://github.com/ScoopInstaller/Main/issues/5090)

    - 解决办法是先随便安装一个包，然后再升级，比如：

      ```
      python -m pip install requests
      ```

- uv

  - 一个更先进的包/环境管理工具，可以替代venv等

  - 使用也比较简单

    ```
    uv init example
    cd example
    uv add ruff
    uv run ruff check
    ```

    - 使用`uv pip install`时需要先运行`uv venv`，但是不建议这么搞

  - 锁定和同步环境

    ```
    uv lock
    ```

    ```
    uv sync
    ```

  - 安装**torch**需要修改toml文件，然后运行`uv sync`

    ```
    # 依赖里添加这三个
    dependencies = ["torch>=2.11.0", "torchvision>=0.26.0", "torchaudio>=2.11.0"]
    
    [[tool.uv.index]]
    name = "pytorch-cu130"
    url = "https://download.pytorch.org/whl/cu130"
    explicit = true
    
    [tool.uv.sources]
    torch = { index = "pytorch-cu130" }
    torchvision = { index = "pytorch-cu130" }
    torchaudio = { index = "pytorch-cu130" }
    ```

- venv

  - 直接使用ai助手或者ide来创建环境

  - 先创建项目目录，然后运行如下命令，之后在ide里选择环境：

    ```
    python -m venv .venv
    ```

- poetry

- anaconda3：

  ```
  conda init
  ```
  
  - alias
  
    ```
    # anaconda alias
    alias c='conda'
    alias ci='conda install'
    alias cu='conda update'
    alias cr='conda remove'
    alias cl='conda list'
    alias ca='conda activate'
    alias cda='conda deactivate'
    alias cc='conda create -n'
    alias crn='conda remove --all -n'
    alias cel='conda env list'
    
    # pip
    alias pi='pip install'
    alias pl='pip list'
    ```
  
    - `cc myenv python=3.12`，命令末尾指定环境
  
  - 设置默认不开启base环境：
  
    ```
    conda config --set auto_activate false
    ```
  
  - 其他：
  
    - 列出环境
  
      ```
      conda env list(cel)
      ```
  
    - channel
  
      ```
      conda install -c conda-forge ta-lib
      ```
  
    - ~~can't find conda.exe: find conda.sh in global win files and refer to [this](https://stackoverflow.com/questions/75639901/why-did-activating-the-conda-environment-fail)~~
  
    - （直接用powershell）~~在.zshrc中添加下列语句，来解决zsh+bash无法激活环境的问题（参考[讨论](https://github.com/conda/conda/issues/9922)）~~：
  
      ```
      # anaconda3
      # >>> conda initialize >>>
      # !! Contents within this block are managed by 'conda init' !!
      eval "$('/c/Users/lijian/scoop/apps/anaconda3/current/App/Scripts/conda.exe' 'shell.zsh' 'hook' | sed -e 's/"$CONDA_EXE" $_CE_M $_CE_CONDA "$@"/"$CONDA_EXE" $_CE_M $_CE_CONDA "$@" | tr -d \x27\\r\x27/g')"
      # <<< conda initialize <<<
      
      export PYTHONIOENCODING=UTF-8
      ```
  
- （可选）一些常用可部署仓库：

  - [MinerU](https://github.com/opendatalab/MinerU/blob/master/README_zh-CN.md)，用于将pdf转换为markdown

    - 创建好环境好执行：

      ```
      pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu130
      ```
    
      ```
      uv pip install "mineru[core]"
      ```

    - 模型文件下载：
    
      ```
      mineru-models-download --model_type all
      ```

    - 使用时要断开代理：
    
      ```
      export MINERU_MODEL_SOURCE=modelscope
      
      mineru -p islp.pdf -o . -s 0 -e 27 --source local
      ```
    
      - 也可以先断开代理启动命令，等跑起来之后再打开代理
    
    - web-ui（也要断开代理，服务起来之后就可以打开代理了）：
    
      ```
      mineru-gradio --server-port 8080
      ```

- （可选）cuDNN（不一定要装，一般用不到这么底层的东西。更多的是用在虚拟环境中，可以添加下面的bucket，方便查看cudnn版本）

  ```
  s bucket add cudnn-versions https://github.com/shmishtopher/cudnn-versions
  si cuDNNv8.6.0-CUDAv11.8-windows
  # 如果安装不成功，将cuDNN压缩包中的bin、include、lib目录下的文件解压到cuda文件夹下的对应目录
  # 然后执行下面命令删掉压缩包
  sui cuDNNv8.6.0-CUDAv11.8-windows
  ```

##### js/ts

- **用 winget 安装 nvm，再用 nvm 管理 Node.js 版本**

  nvm 不再通过 Scoop 安装。使用 [NVM for Windows 官方安装渠道](https://docs.nvm-windows.com/install/installers/)，Community 版保留默认安装目录 `%LOCALAPPDATA%\Author Software\nvm`。

  ```powershell
  winget install --id AuthorSoftware.NVMWindows --exact --source winget
  ```

  安装后重新打开终端，再安装并启用 Node.js：

  ```
  nvm install lts
  nvm use lts
  ```

  若从 Scoop 版迁移，先记录 `nvm list`、`nvm config list` 和全局包，并备份 Node 版本目录；执行 `scoop uninstall nvm` 时不要加 `--purge`。安装新版 nvm 后检查原有版本是否被识别，必要时用 `nvm config set root="原版本目录的父目录"` 指向保留的数据，再用 `nvm use <版本号>`、`node -v`、`npm -v` 和 `npm list -g --depth=0` 验证。原版本可用就保留；不可用则用新版 nvm 卸载并重装对应版本，再恢复需要的全局包。

- 然后安装包管理工具（yarn，pnpm，bun）（优先用pnpm，切换node版本后将这些都重装一遍）

  - 查看npm全局包

    ```
    npm list -g
    ```

  - npm代理

    ```
    npm config set proxy http://127.0.0.1:1130
    npm config set https-proxy http://127.0.0.1:1130
    ```

    - 取消代理

      ```
      npm config rm proxy
      npm config rm https-proxy
      ```

  - ~~镜像~~

    ```
    npm config set registry https://registry.npmmirror.com
    ```

  - pnpm

    ```
    npm install -g pnpm
    ```

    - 代理

      ```
      pnpm config set proxy http://127.0.0.1:1130
      pnpm config set https-proxy http://127.0.0.1:1130
      ```

      - 取消代理

        ```
        pnpm config delete proxy
        pnpm config delete https-proxy
        ```

    - 缓存清除（适用于下载不完整的时候，比如electron postinstall失败）

      ```
      pnpm store prune
      ```

  - yarn

    ```
    npm install -g yarn
    ```

    - 代理

      ```
      yarn config set proxy http://127.0.0.1:1130
      yarn config set https-proxy http://127.0.0.1:1130
      ```

      - 取消代理

        ```
        yarn config delete proxy
        yarn config delete https-proxy
        ```

  - bun

    ```
    npm install -g bun
    ```

    - 升级

      ```
      bun upgrade
      ```

- 项目工具：

  - nestjs

    ```
    npm i -g @nestjs/cli
    ```

  - electron（记得改mirror，win上build要提权）

    ```
    pnpm create @quick-start/electron
    ```

  - vue

    ```
    pnpm create vue@latest
    ```

    - 项目具体配置：

      ```
      pna vite-plugin-vue-devtools unplugin-vue-setup-extend-plus unplugin-auto-import vite-plugin-compression vite-plugin-svg-icons @vitejs/plugin-vue-jsx vite-plugin-compression2 @eslint/eslintrc
      ```

      - `unplugin-auto-import`：

        - js环境：`vite.config.js`中添加以下代码

          ```js
          AutoImport({
            imports: ['vue'],
            dts: false,
            eslintrc: {
              enabled: true,
            },
          }),
          ```

          `eslint.config.js/mjs`中添加以下代码，以禁用 ESLint对auto import的error of no-undef

          ```js
          import { FlatCompat } from '@eslint/eslintrc'
          
          const compat = new FlatCompat()
          
          export default [
            // existing contents
            ...compat.extends('./.eslintrc-auto-import.json')
          ]
          ```

        - ts环境：修改`vite.config.ts`中`dts`为`true`或者`'src/auto-imports.d.ts'`，会自动生成类型文件；`eslint.config.js/mjs`中同样添加上面代码；同时在`tsconfig.app.json`的`include`项中添加配置：`"*.d.ts"`

- 问题：

  - idea控制台有时会输出乱码，在package.json中添加`chcp 65001 &&` 切换

###### vibe coding

这些 CLI 统一通过 npm 安装，放在 JS/TS 环境配置下管理；切换 Node 版本后需在新版本中重新安装。

- Codex CLI（cli工具用来加入别的模型）

  ```
  npm install -g @openai/codex
  ```

- OpenCode

  ```
  npm install -g opencode-ai
  ```

- MiMo CLI

  ```
  npm install -g @mimo-ai/cli
  ```

安装后执行 `nvm reshim` 刷新入口，再用 `codex --version`、`opencode --version` 和 `mimo --version` 检查。登录和模型配置按各工具提示完成。

##### go

- 代理（换源）：

  ```
  go env -w GOPROXY=https://goproxy.cn,direct
  ```

  - 查看代理

    ```
    go env | grep GOPROXY
    ```

  - 取消代理

    ```
    go env -w GOPROXY=direct
    ```

- 安装protobuf的go生成工具，以及其他等等

  ```
  go install github.com/golang/protobuf/protoc-gen-go@latest
  go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
  ```

- 安装[bloomrpc](https://github.com/bloomrpc/bloomrpc)。也可以直接使用ide自带的http client

- （可选）历史版本：

  ```
  si go@1.20
  ```

- （兼容）win上兼容syscall，最好不要用这些信号量

  在types_windows.go里添加如下内容

  ```
  /* compatible with windows */
  	SIGUSR1 = Signal(16)
  	SIGUSR2 = Signal(17)
  	SIGTSTP = Signal(18)
  ```

##### Android

- 安装[Android Studio](https://developer.android.com/studio?hl=zh-cn)，然后下载sdk，配好环境变量，[路径](C:\Users\morty\AppData\Local\Android\Sdk\platform-tools)

- adb调试，用usb连接手机，打开开发者模式和usb调试

  - 常用命令：

    - 查看设备

      ```
      adb devices
      ```

    - 冻结应用与解冻

      ```
      adb shell pm disable-user 应用包名
      ```

      ```
      adb shell pm enable 应用包名
      ```

    - 软卸载与软重装系统应用（有的系统应用无法冻结，可以软卸载。但是有的app依赖documentsui，卸载了又打不开，蛋疼）

      ```
      adb shell pm uninstall --user 0 com.google.android.documentsui
      ```

      ```
      adb shell pm install-existing --user 0 com.google.android.documentsui
      ```

##### Visual Studio

- [安装链接](https://visualstudio.microsoft.com/zh-hans/)：不用vs有时也需要安装`使用C++的桌面开发`

#####  php（可选）

- 安装：

  ```
  si php composer php-xdebug
  ```

  ```
  composer config -g -- disable-tls true
  ```

- openssl：

  - 首先下载证书并放到相应位置：

    - 查看证书位置：

      ```
      php -r "print_r(openssl_get_cert_locations());"
      ```

    - 下载文件：http://curl.haxx.se/ca/cacert.pem

    - 修改php.ini：

      ```
      extension=php_openssl.dll
      openssl.cafile=C:\Program Files\Common Files\SSL\cacert.pem
      ```

- xdebug（修改php.ini，我真是服了，什么古代语言，debugger还需要自己设置）：

  ```
  implicit_flush = On
  
  [XDebug]
  ; Only Zend OR (!) XDebug
  zend_extension_ts="C:\Users\morty\scoop\apps\php-xdebug\current\php_xdebug.dll"
  xdebug.remote_enable=true
  xdebug.remote_host=localhost
  xdebug.remote_port=10000
  xdebug.remote_handler=dbgp
  ```

#### docker环境

- 安装[docker-desktop](https://www.docker.com/products/docker-desktop/)
  - 装之前**先装wsl**；装好后把网络模式改为mirrored，记得保存
  
    ```
    wsl --install
    ```
  - （可选）数据库及中间件配置见[docker_env_win](../general%20tools/docker_desktop/docker_env_win.md)

#### 注意事项

- 可以用类似`scoop reset openjdk`来切换像java一样的开发工具版本

### 问题

#### Git相关

- error: Your local changes to the following files would be overwritten by merge:

  - 解决办法

    ```
    s bucket rm main
    s bucket add main
    sup
    ```



