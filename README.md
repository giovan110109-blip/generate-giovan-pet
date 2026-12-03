<p align="center"><a href="https://www.giovan.cn"><img src="brand.png" width="220" alt="醒酒器"></a></p>

# 醒酒器桌宠 · 角色生成 Skill

用参考照片、角色设定或透明素材，为 **醒酒器桌宠** 制作可导入的角色包。这是可交给 Codex 使用的 Skill，不是桌宠安装包，也不适用于 ChatGPT Work Pets 或 GLB 模型。

**[下载角色生成 Skill（ZIP）](https://github.com/giovan110109-blip/generate-giovan-pet/raw/refs/heads/main/generate-giovan-pet.zip)**

## 能做什么

- 对齐内置「婧婧」的 18 个动作：待机、左右跑、挥手、跳跃、思考、张望、打字、吃饭、收工、喝水、拉伸、看远处、想念、比心、抱抱、欢呼和害羞。
- 将透明 PNG 帧整理成 192 × 208 的无损静态 WebP 图集及 `pet.json`，检查帧数、顺序、节奏、透明边缘和文件大小。
- 输出角色子文件夹、ZIP，以及带醒酒器署名的离线动效预览。图像生成依赖可用的图像工具；打包脚本本身不会从一张照片自动画出所有动作。

## 怎么用

1. 下载并解压，得到含 `SKILL.md` 的 `generate-giovan-pet` 文件夹。
2. 将整个文件夹放进 Codex 能读取的技能目录，例如项目内的 `.agents/skills/`；也可以把解压后的文件夹路径交给 Codex 读取。
3. 附上有权使用的参考图，例如：

   > 用 $generate-giovan-pet，根据这张图做一只叫「小橘」的桌宠。做齐 18 个动作，保留透明底，给我可导入的角色文件夹和动效预览。

4. 打开 `动作预览.html` 检查后，到「角色选择 → 导入并公开」，选择含 `pet.json` 的**角色子文件夹**，不要选 Skill 文件夹、ZIP 或 HTML。导入后所有桌宠用户都可查看和下载，请只公开你有权分享的素材。

## 手动打包

已有透明素材帧时，在解压后的 Skill 文件夹里运行（Python 3.10+、支持 WebP 的 Pillow）：

```bash
python3 -m pip install -r scripts/requirements.txt
python3 scripts/pet_pack.py pack ./frames ./output --id little-orange --name 小橘
python3 scripts/pet_pack.py verify ./output/little-orange
```

动作与格式规范在压缩包内的 `references/pet-format.md`，精确帧序与时长在 `references/motions.json`，技能入口在 `SKILL.md`。

**醒酒器 · [www.giovan.cn](https://www.giovan.cn)**  
署名只在说明和预览里，不写入角色图集。
