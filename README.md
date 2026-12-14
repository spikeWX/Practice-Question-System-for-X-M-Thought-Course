# 刷题网站

习思 / 毛概 两套离线刷题系统的静态站点，纯前端，无后端、无数据库。

**在线地址：** <https://spikewx.github.io/Practice-Question-System-for-X-M-Thought-Course/>

**代码仓库：** <https://github.com/spikeWX/Practice-Question-System-for-X-M-Thought-Course>

## 目录

```
index.html              首页入口
习思刷题系统.html        879 题（习近平新时代中国特色社会主义思想概论）
毛概刷题系统.html        295 题（毛泽东思想和中国特色社会主义理论体系概论）
.nojekyll               关闭 GitHub Pages 的 Jekyll 处理
```

## 本地打开

双击 `index.html` 即可，也可以在浏览器里选择“打开文件”。不需要联网。

## 更新题库

重新生成 HTML 后，用新文件覆盖同名文件，然后：

```bash
git add .
git commit -m "更新题库"
git push
```

GitHub Pages 会在一两分钟内自动更新。

## 说明

- 完全静态：题库、解析、样式、脚本全部内嵌在各自的 HTML 里。
- 学习进度保存在访问者自己浏览器的 LocalStorage 中，按设备各存各的，不会同步。
- 清理浏览器数据会丢失进度；应用内有“导出学习进度 / 导入进度”可用于备份。
- 个别浏览器限制 `file://` 页面的本地存储；托管到 https 或使用 Chrome / Edge 更稳妥。
- 手机上打开本地 HTML 较麻烦，用网址访问最方便。

## 自己重新部署（GitHub Pages）

1. 在 GitHub 新建一个 **public** 仓库。
2. 把本目录的全部文件上传到仓库根目录。
3. 打开仓库的 **Settings → Pages**。
4. **Source** 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，点 **Save**。
5. 等一两分钟，访问：

   ```
   https://<你的用户名>.github.io/<仓库名>/
   ```

如果以后想用自己的域名，在 Pages 设置里填 Custom domain 即可。
