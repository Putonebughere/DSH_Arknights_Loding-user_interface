# 安装 / 发布操作指南

## 一、另一台电脑的 DSH 安装

本包是标准 DSH bundle：`package.json` 的 `dsh.bundle.patch` 指向 `cordis.patch.yml`，
里面已经声明好「挂载 dsh-PRTS + 让出品牌槽位」。**不需要手工改 profile 配置。**

### 方式 A：命令行（推荐）

```bash
dsh plugin --profile desktop add github:<你的用户名>/dsh-PRTS
```

装完完全退出 DSH（托盘也退出）再启动即可。

### 方式 B：DSH 界面

「插件」→「添加插件」，填本仓库地址（或已解压的本地目录），装完重启。

### 方式 C：手动复制（离线 / 不想动 pnpm）

把 `lib/`、`package.json` 复制到：

```
C:\Users\<用户名>\.dsh\profiles\desktop\node_modules\dsh-PRTS\
```

然后在 `C:\Users\<用户名>\.dsh\profiles\desktop\cordis.patch.yml` 末尾追加：

```yaml
- insert:
    - id: dsh-PRTS
      name: dsh-PRTS
```

### ⚠️ 与 dsh-startup-screen 互斥

两者用同一套路由（`/dsh-startup/*`）、同一个首页挂载点（`#dsh-startup-root`）、
同一份配置文件（`~/.dsh/dsh-startup.json`），**不能同时启用**。
如果目标 profile 已经装了 `dsh-startup-screen`，先关掉它：

```yaml
- id: dsh-startup-screen
  disabled: true
```

（用方式 A/B 安装时，把上一行加到 profile 的 `cordis.patch.yml` 也可以；
插件本体的 bundle patch 不能替用户禁用别的插件，所以这一步只能由用户决定。）

### 首次交互

浏览器/Electron 的自动播放策略要求至少一次用户交互，BGM 才会出声：
点一次「重新唤醒01矩阵」即可。之后主界面 BGM 会记住音量。

`lib/assets/` 必须完整（BGM、视频、贴图缺一不可），否则自动降级为静音/直接放行。

---

## 二、本机安装（Windows）

### 1. 备份

```
C:\Users\<用户名>\.dsh\profiles\desktop\cordis.patch.yml
C:\Users\<用户名>\.dsh\dsh-startup.json        # 如果存在
C:\Users\<用户名>\.dsh\profiles\desktop\node_modules\dsh-PRTS\   # 如果存在
```

### 2. 复制文件

把本目录的 `lib\`、`package.json` 复制到
`C:\Users\<用户名>\.dsh\profiles\desktop\node_modules\dsh-PRTS\`，覆盖同名文件。

> 不要用包内的 `cordis.patch.yml` 覆盖 profile 的那份 —— profile 的那份是你自己的
> 配置层（主题、模型 provider 等），包内这份只是 bundle 挂载声明。

### 3. 检查启用状态

`C:\Users\<用户名>\.dsh\profiles\desktop\cordis.patch.yml` 里应有
`id: dsh-PRTS` 的 insert 行，且 `dsh-startup-screen` 处于 `disabled: true`。

### 4. 重启

完全退出 DSH（托盘也退出），再启动 `DeepSeek Harness.exe`。

---

## 三、发布到 GitHub

### 1. 初始化仓库

```bash
git init
git add .
git commit -m "dsh-PRTS v1.15.0"
git branch -M main
git remote add origin https://github.com/<你的用户名>/dsh-PRTS.git
git push -u origin main
```

### 2. 不要用 Git LFS

仓库总共约 44 MB，单文件最大 `main-bgm.mp3` 26.7 MB，低于 GitHub 100 MB 单文件上限，
**直接进普通 Git 即可**。刻意不用 LFS：走 `dsh plugin add github:...` 的用户如果本机
没装 git-lfs，clone 下来的是 LFS 指针文件，BGM 和视频会变哑/黑屏，排查成本很高。

`.gitattributes` 已改为 `* text=auto`，不要再手动 `git lfs track`。

### 3. 发版

```bash
git tag v1.15.0 && git push origin v1.15.0
```

GitHub Release 里附一个源码 zip 即可；素材已在仓库里，**不需要另外打包**。

---

## 四、常见问题

### 启动后 BGM 不响

- 先点一次「重新唤醒01矩阵」，满足自动播放策略
- 检查 `lib/assets/wakeup-bgm.mp3` / `main-bgm.mp3` 是否存在
- 看 DevTools Console 是否有 404

### 主界面 BGM 在唤醒界面就响

- 确认 `splash.js` 的 `finish()` 会派发 `prts-startup-finished`
- 确认 `client.js` 监听该事件，而不是依赖 `afterSplash` 的 20 秒兜底

### 音量不记忆

- 音量保存在 `localStorage` 的 `prts-main-bgm-volume`
- 清过站点数据会回到默认 0.35

### 启动失败 / 白屏

- 完全退出 DSH 后删除 `node_modules\dsh-PRTS`，重启即回到官方界面
- 首屏黑屏超过 9 秒会自动放行（Host 兜底），不会永久锁死

### 装完看不到启动界面

- 检查 `cordis.patch.yml` 里是否真有 `id: dsh-PRTS`（这一段是手写的，不是自动生成的）
- 检查 `dsh-startup-screen` 是否还开着（两者互斥）
- 看 Host 日志有没有 `[dsh-PRTS]` 的 warn：桌面端若走 `file://` + IPC 下发前端，
  Host 半侧会跳过路由，改由 `client.js` 自举

### 和上游 dsh-startup-screen 的配置文件混了

两者共用 `~\.dsh\dsh-startup.json`。切回 `dsh-startup-screen` 时删掉这个文件即可回到它自己的默认值。

---

## 五、回滚

```bash
dsh plugin --profile desktop remove dsh-PRTS
```

手动安装的按第一节倒着做：

1. 删除 `C:\Users\<用户名>\.dsh\profiles\desktop\node_modules\dsh-PRTS\`
2. 从 `cordis.patch.yml` 里删掉 `id: dsh-PRTS` 那条 insert
3. 如果装之前没有 `C:\Users\<用户名>\.dsh\dsh-startup.json`，删掉它
4. 完全退出 DSH 再启动
