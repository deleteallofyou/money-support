# money-support

这是给 `小容薪记 / Salary Log` 准备的静态支持网站目录，可以直接上传到新的公开 GitHub 仓库，再用 GitHub Pages 发布。

## 当前文件

- `index.html`：技术支持页面
- `privacy.html`：隐私政策模板页面

## 发布前先改这两处

1. 当前支持邮箱已设置为 `2241444074@qq.com`；如果以后更换邮箱，再同步修改 `index.html` 和 `privacy.html`。
2. 检查 `privacy.html` 里的隐私说明是否和你的应用真实行为一致，不一致就按实际情况改。

## 最简单发布方法

1. 在 GitHub 上新建一个 **公开仓库**，例如 `money-support`
2. 把这个文件夹里的文件上传到仓库根目录
3. 打开 GitHub 仓库的 `Settings`
4. 点击左侧 `Pages`
5. 在 `Build and deployment` 里选择：
   - `Source` = `Deploy from a branch`
   - `Branch` = `main`
   - `Folder` = `/ (root)`
6. 保存后等几十秒到几分钟
7. GitHub 会给你一个网址，例如：
   - `https://你的用户名.github.io/money-support/`

## 在苹果后台填哪里

发布成功后，把上面的 GitHub Pages 网址填到：

- `App Store Connect`
- `你的 App`
- `App Information` 或版本信息页面里的 `Support URL`

## 建议

- `Support URL` 建议填 `index.html` 对应的网址
- 如果后面苹果还要你提供隐私政策链接，可以填 `privacy.html` 对应的网址
