# git commit缩写
- re: 重构（refactor），即在不影响代码内部行为、功能下的代码修改。
- fix: 修复（fix），即修改用户或构建脚本的bug。
- feat: 特性（feature），即为用户或构建脚本添加新功能。
- 除了这些缩写，还有一些其他常用的类型，例如：
- docs: 文档（documentation），即修改文档。
- style: 样式（style），即格式化、缺少分号等不影响代码运行的修改。
- test: 测试（test），即添加或修改测试用例。
- chore: 杂务（chore），即更新构建任务或依赖项等不影响代码运行的修改。
- perf: 性能（performance），即提高代码性能的修改。
- ci: 持续集成（continuous integration），即修改持续集成相关的文件。
# 把另一个分支的文件拷贝到当前分支？
```shell
git checkout feature/A # 切换到目标分支
git checkout feature/B -- utils.js # 复制文件
```
ref:[Git Checkout——如何从另一个分支获取文件](https://www.freecodecamp.org/chinese/news/git-checkout-file-from-another-branch/)
# cherry-pick

# 一台主机上设置多个ssh密钥
- 分别生成两个ssh密钥
- 如下所示，在~/.ssh/config里配置两个host（顺便配置代理）
```bash
Host github.com-A
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519
    ProxyCommand nc -x 192.168.1.98:7897 %h %p
    ConnectTimeout 10
    ServerAliveInterval 60
    ServerAliveCountMax 3

Host github.com-B
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519_B
    ProxyCommand nc -x 192.168.1.98:7897 %h %p
    ConnectTimeout 10
    ServerAliveInterval 60
    ServerAliveCountMax 3

```
- 对于A用户拥有的仓库，设置远程仓库时：
```bash
git remote set-url origin git@github.com-A:User-A/package-name.git
```
- 设置别的用户的仓库的方法也别无二致。
