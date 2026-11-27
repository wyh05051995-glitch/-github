# 两台电脑同步说明

本项目的 GitHub 仓库应保存：模板、脚本、设计规范、选书资料，以及每集的文案、图片和已确认的旁白。

不会上传：`tmp/`、`renders/`、每集 `renders/`、本机的 `tools/`、工作流缓存和密钥。这些内容可以在另一台电脑重新生成，避免仓库过大。

## 首次上传（当前电脑）

1. 在 GitHub 创建一个 **Private repository**，不要勾选 README、`.gitignore` 或 License。
2. 在本项目根目录运行：

```powershell
git add .
git status
git commit -m "feat: add Night Voyage Books video template"
git branch -M main
git remote add origin https://github.com/你的GitHub用户名/仓库名.git
git push -u origin main
```

3. GitHub 要求登录时，用浏览器授权或 Personal Access Token；不要把 Token 发进聊天。

## 第二台电脑

```powershell
git clone https://github.com/你的GitHub用户名/仓库名.git
cd 仓库名
node scripts/init.mjs
```

然后在 Codex 选择这个项目文件夹。若缺少 Node、FFmpeg 或渲染依赖，按 `init.mjs` 的提示安装即可。

## 日常同步

改完后：

```powershell
git add .
git commit -m "chore: sync video project"
git push
```

另一台电脑开始工作前：

```powershell
git pull
```
