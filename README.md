# 12周，从小白到AI产品经理：视频号静态分镜

这是杜盘盘 2026 年 6 月转型声明文章的一个公开交付：把文章改编成适合视频号发布的静态分镜视频素材。

项目采用几何线条简笔画风格，不依赖文生视频模型。每张图固定角色体系，只通过姿势、站位、道具和画面顺序推进叙事。

## 在线展示

发布到 GitHub Pages 后，打开仓库首页即可查看：

- 9:16 竖屏分镜播放器
- 9 张完整分镜图
- 每张图对应旁白
- 角色动作说明
- 字幕和剪辑表下载

## 内容结构

| 文件 | 用途 |
|---|---|
| `index.html` | GitHub Pages 展示首页 |
| `assets/frames/frame_01.png` - `frame_09.png` | 正片竖屏分镜图 |
| `assets/preview/cover.png` | 视频封面图 |
| `assets/preview/contact_sheet.png` | 9 张图总览 |
| `assets/preview/preview_36s.gif` | 36 秒预览 GIF |
| `storyboard.md` | 完整分镜脚本 |
| `voiceover_subtitles.srt` | 视频字幕文件 |
| `edit_decision_list.csv` | 剪映导入/剪辑表 |
| `manifest.json` | 分镜元数据 |

## 视频号剪辑建议

1. 按 `frame_01.png` 到 `frame_09.png` 的顺序导入剪映。
2. 每张图停留 4 秒，总长 36 秒。
3. 导入 `voiceover_subtitles.srt`，或按 `storyboard.md` 录制旁白。
4. 转场保持轻：无转场、淡入淡出或轻微推近即可。
5. 音乐只做低存在感铺底，不要盖住旁白。

## GitHub Pages 发布方式

1. 在 GitHub 新建一个仓库，例如 `dupanpan-ai-product-storyboard`。
2. 上传本目录下的所有文件。
3. 进入仓库 `Settings` -> `Pages`。
4. Source 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/root`。
6. 保存后等待部署完成。

## 角色体系

- 学习者/创作者：红色笔记本和 π 标记，代表杜盘盘从高数内容转向 AI 产品公开学习。
- 业务人：蓝色文件夹/业务身份，代表非技术业务问题和真实场景。
- AI 产品经理：绿色平板/流程图，代表需求拆解、方案设计和任务化。
- Agent：方形头、紫色天线，代表 AI 执行系统。

## 版权说明

文字、角色设定和分镜素材为杜盘盘公开学习项目交付物。未另行声明前，请勿直接商用或去除署名后转载。
