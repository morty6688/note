## Termux

在手机上使用终端、管理 Git 仓库。下面的命令默认在 Termux 里执行。

### 初始化

首次打开 Termux，等基础环境安装完成后，更新软件包并安装常用工具。

```bash
pkg update && pkg upgrade
pkg install git openssh zsh nano
```

需要读写手机里的文档时，运行下面的命令，按提示授予存储权限。只使用 Termux 自己的主目录可以跳过这一步。

```bash
termux-setup-storage
```

也可以用数据线连接电脑，开启 USB 调试并授权后，让电脑上的 Codex 通过 ADB 检查设备连接、传输配置文件或辅助操作界面。普通 `adb shell` 和 Termux 的用户、主目录不同，安装软件包和修改个人配置仍要在 Termux 里执行。

### Git

#### 基础配置

把下面的名字和邮箱换成自己的 Git 提交信息。

```bash
git config --global user.name "你的名字"
git config --global user.email "your_email@example.com"
```

#### 项目目录

开发项目和脚本放在 Termux 主目录下。Android 共享存储对符号链接和执行权限有限制，部分仓库在里面可能无法正常检出或构建。

```bash
mkdir -p ~/project
cd ~/project
```

Markdown 笔记等需要用其他 App 打开的文件，可以放在文件管理器的 `Documents/project` 下。授予存储权限后，先确认能访问共享存储，再创建目录。

```bash
cd ~/storage/shared/Documents && mkdir -p project && cd project
```

#### 代理

如果 FlClash 已经接管 Termux 的流量，且可以正常访问 GitHub，就跳过这一步。

需要手动指定代理时，先确认手机上的 SOCKS 或混合端口。这里用 `1130`，由代理解析域名。Git 的 `http.proxy` 同时适用于 HTTP 和 HTTPS，不影响 SSH。

```bash
git config --global http.proxy socks5h://127.0.0.1:1130
```

不再需要时，取消全局代理。第二行清理旧笔记里多写的 `https.proxy`，没有配置过可以跳过。

```bash
git config --global --unset-all http.proxy
git config --global --unset-all https.proxy
```

#### SSH

先检查是否已有默认的 Ed25519 密钥。已有密钥就复用，避免覆盖私钥。

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
if [ ! -e ~/.ssh/id_ed25519 ] && [ ! -e ~/.ssh/id_ed25519.pub ]; then
    ssh-keygen -t ed25519 -C "$(git config --global user.email)"
fi
```

生成时按回车使用默认路径。如果只有私钥，可用 `ssh-keygen -y -f ~/.ssh/id_ed25519 > ~/.ssh/id_ed25519.pub` 恢复公钥。如果只有公钥，需要找回对应私钥或另建一对密钥。

```bash
cat ~/.ssh/id_ed25519.pub
```

复制完整的公钥，添加到 [GitHub SSH keys](https://github.com/settings/keys)，再测试连接。首次连接时先核对 [GitHub 主机密钥指纹](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)。

```bash
ssh -T git@github.com
```

看到 `Hi 用户名! You've successfully authenticated` 就说明认证成功，可以用 SSH 地址克隆仓库。

如果默认的 22 端口连接超时，可以先测试 443 端口。是否需要换端口取决于网络连通性，和是否开启 TUN 没有必然关系。

```bash
ssh -T -p 443 git@ssh.github.com
```

如果 443 端口可用，用 `nano ~/.ssh/config` 添加下面的配置。已有 `Host github.com` 时直接修改原来的段落，放在通用的 `Host *` 之前。

```sshconfig
Host github.com
    HostName ssh.github.com
    Port 443
    User git
```

保存后设置权限，再用原地址测试。

```bash
chmod 600 ~/.ssh/config
ssh -T git@github.com
```

### Zsh

#### 设置默认终端

初始化时已经安装了 Zsh。运行下面的命令，把默认 Shell 改为 Zsh。

```bash
chsh -s zsh
```

#### Powerlevel10k

首次安装时下载主题，已有主题目录可以跳过。

```bash
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
```

#### 自定义配置

用 `nano ~/.zshrc` 编辑配置。已有的设置直接修改，避免重复加载主题。用 `Ctrl+O` 保存，回车确认，再用 `Ctrl+X` 退出。

```zsh
source ~/powerlevel10k/powerlevel10k.zsh-theme

# Git 别名
alias g='git'
alias gc='git clone'
alias gin='git init'
alias ga='git add'
alias gp='git pull'
alias gu='git push'
alias gs='git status'
alias gr='git rebase'
alias gm='git merge'
alias gcm='git commit'

# 多个终端共享历史记录
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=1000
setopt SHARE_HISTORY

alias ls='ls --color=auto'
alias nz='nano ~/.zshrc'

# 从主目录启动时进入项目目录
if [[ $PWD == "$HOME" && -d ~/project ]]; then
    cd ~/project
fi
```

如果主要用来编辑笔记，可以把上面两处 `~/project` 都换成 `~/storage/shared/Documents/project`。

启动 Zsh，按提示完成主题配置。

```bash
exec zsh
```

如果没有自动弹出配置向导，或者想重新配置，在 Zsh 里运行 `p10k configure`。

#### 常见问题

如果 Powerlevel10k 提示 gitstatus 初始化失败，用 `nano ~/.p10k.zsh` 在文件末尾添加下面一行，然后运行 `exec zsh` 重启 Shell。

```zsh
typeset -g POWERLEVEL9K_DISABLE_GITSTATUS=true
```
