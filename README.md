# 刷题网站

习思 / 毛概 两套离线刷题系统。

**在线地址：** <https://spikewx.github.io/Practice-Question-System-for-X-M-Thought-Course/>

**代码仓库：** <https://github.com/spikeWX/Practice-Question-System-for-X-M-Thought-Course>

## 目录

```
index.html              首页入口
习思刷题系统.html        879 题（习近平新时代中国特色社会主义思想概论）
毛概刷题系统.html        295 题（毛泽东思想和中国特色社会主义理论体系概论）
.nojekyll               关闭 GitHub Pages 的 Jekyll 处理
```
## 初始界面
<img width="949" height="603" alt="截屏 2026-12-14 at 22 16 22" src="https://github.com/user-attachments/assets/c892fd7f-5ac7-498d-b0e5-d7346a62ee94" />

## 习思
<img width="1426" height="1052" alt="截屏 2026-12-14 at 22 17 07" src="https://github.com/user-attachments/assets/b5f6e39e-d89d-4bf1-8d60-0268cd2c2547" />

## 毛概
<img width="1433" height="1057" alt="截屏 2026-12-14 at 22 17 32" src="https://github.com/user-attachments/assets/78dd8f99-6dae-4249-821c-2c35ab06286c" />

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
- 手机上也可以打开，用网址访问最方便。

