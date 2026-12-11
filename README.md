# 家教工作台手机版（GitHub Pages 版）

把本目录里的 **全部文件** 上传到 GitHub 仓库根目录（不要只建一个子文件夹再传）。

## 发布步骤（网页操作，最简单）

1. 打开 https://github.com/new
2. Repository name 填 `tutor-workbench`（或任意名字）
3. 选 **Public**，不要勾选 README / .gitignore / license
4. 创建后点 **uploading an existing file**
5. 把本目录里全部 6 个文件拖进去，Commit
   - 已移除旧的 `.nojekyll` 空文件：它是 0 字节，GitHub 网页上传会报 “Something went really wrong, and we can't process that file.”
   - 本站没有下划线开头的文件，不需要 `.nojekyll`，Pages 正常工作
6. 仓库页面 → Settings → Pages → Source 选 **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
   - Save
1-2 分钟后打开：`https://你的用户名.github.io/仓库名/`

## 手机安装

1. 手机 Chrome 打开上面的链接
2. 右上角 ⋮ → 安装应用 / 添加到主屏幕
3. 桌面出现“家教台”，点开就是全屏 App

## 数据说明

- 不联网、不上传题库，所有数据存在手机浏览器本地
- 换机或清缓存前：App 里「我的 → 备份出去」保存 JSON
- 恢复：我的 → 恢复备份

## 命令行方式（可选）

需要本机安装 GitHub CLI 并先 `gh auth login`：

```bash
cd 本目录
gh repo create tutor-workbench --public --source=. --remote=origin --push
```

然后同样去 Settings → Pages 打开。
