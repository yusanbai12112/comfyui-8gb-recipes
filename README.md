# 8 GB 显存跑 AI 绘图 · 完整手册

> 从装环境到训 LoRA，14 篇文档，全部基于 **RTX 5060 Laptop 8 GB** 实测。
> 不讲"买个 24G 卡就行"，只讲这 8 GB 怎么用满。

[![GPU](https://img.shields.io/badge/GPU-8GB-3DDC97)]()
[![ComfyUI](https://img.shields.io/badge/ComfyUI-0.3.x-3DDC97)]()
[![Docs](https://img.shields.io/badge/文档-14%20篇-3DDC97)]()
[![Presets](https://img.shields.io/badge/预设-88%20个-3DDC97)]()
[![License](https://img.shields.io/badge/License-MIT-3DDC97)]()

---

## 为什么有这个项目

网上关于本地 AI 绘图的资料分两类：

1. **"买张 24G 卡"** —— 对 8 GB 用户没有帮助
2. **"用云端"** —— 那就不是本地了

而 8 GB 卡上真正的经验是这些：

- 哪个分辨率会突然开始换页（不是线性的）
- 同一模型 nvfp4 和 Q6_K 差别在哪
- 为什么第一张图 400 秒、第二张 80 秒
- 为什么杀掉进程显存还是占着
- 哪些 LoRA 看起来能用其实架构不匹配
- 训 LoRA 时 caption 里写了 `blurry` 会怎样

**这些没人系统写过。这个项目把它们记下来。**

---

## 从零开始

**第一次接触？直接看 [00-从零开始](docs/00-从零开始.md)**，里面有完整的 10 步流程。

### 全部文档

| # | 文档 | 讲什么 |
|---|---|---|
| 00 | [从零开始](docs/00-从零开始.md) | **入口**，10 步流程 + 三条核心认知 |
| 01 | [环境与显存](docs/01-环境与显存.md) | 装什么、模型放哪、量化怎么选、启动参数 |
| 02 | [基础概念](docs/02-基础概念.md) | CLIP/UNet/VAE/LoRA/采样器 都是什么 |
| 03 | [第一次出图](docs/03-第一次出图.md) | 手把手出第一张，8 个步骤 |
| 04 | [提示词写法](docs/04-提示词写法.md) | 九块分块法、两种流派、负面分层 |
| 05 | [尺寸与耗时](docs/05-尺寸与耗时.md) | **110 个预设的实测耗时**，换页临界点 |
| 06 | [三阶段流水线](docs/06-三阶段流水线.md) | 定形 → 照着画 → 逐部位精修 |
| 07 | [LoRA使用](docs/07-LoRA使用.md) | 挂载、权重、冲突、层文件 |
| 08 | [后期处理](docs/08-后期处理.md) | 超分 + 分块重绘 |
| 09 | [LoRA训练](docs/09-LoRA训练.md) | **完整训练流程**，从参数到验收 |
| 10 | [素材采集与打标](docs/10-素材采集与打标.md) | 去哪找图、WD14 打标、有害标签清理 |
| 11 | [踩坑记录](docs/11-踩坑记录.md) | **17 个真实踩过的坑**，含排查过程 |
| 12 | [模型获取](docs/12-模型获取.md) | Civitai 三域名、LiblibAI、国内访问 |
| 13 | [风格分类](docs/13-风格分类.md) | 9 大类风格的调法差异 |
| 14 | [底模详解](docs/14-底模详解.md) | **10 个底模各自的参数/提示词/坑/配法** |

**共 130 KB / 4800+ 行。**

---

## 三条最重要的结论

### ① 1.0 百万像素是舒适区

```
832×1216   →  WAI-Illustrious 40 秒
1536×2304  →  掉到 100 秒以上（换页）
```

临界点在 **2.0 百万像素**左右。超过不报错，但速度断崖。

### ② 耗时由底模决定，不是步数

```
Krea2 Turbo       8 步  →  90 秒
WAI-Illustrious  30 步  →  40 秒
```

**换底模比调步数影响大得多。**

### ③ 手清不清楚，主要看它占多少像素

```
手占多少像素 > 局部重绘 > 底模能力 > 部位 LoRA > 提示词术语
```

832×1216 全身图里手只有 60×60 像素，这个信息量下挂多少 LoRA 都没用。

**解法**：精修时裁出来放大到 1024，像素多 300 倍。

---

## 快速开始

```bash
# ① 装 ComfyUI（Python 3.10-3.12，50 系卡要 cu128）
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
python -m venv venv && venv\Scripts\activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements.txt

# ② 装核心插件
#    ComfyUI-Manager / ComfyUI-GGUF / ComfyUI-Impact-Pack

# ③ 下模型
#    checkpoints/ 放完整模型
#    diffusion_models/ 放单独 UNet
#    loras/ 放 LoRA

# ④ 启动
python main.py
# 显存不够加 --lowvram
# 批量出图会崩加 --cache-none
```

**第一个预测试**：

```
底模  Illustrious 系（waiNSFWIllustrious_v14 等）
尺寸  832×1216
步数  28
CFG   6.0
采样  euler_ancestral / normal
```

应该 **40 秒左右**出图。慢很多就看 [11-踩坑记录](docs/11-踩坑记录.md)。

---

## 数据

| 文件 | 内容 |
|---|---|
| `presets/sfw-presets.json` | **88 个预设**，模型 + LoRA + 参数 + 结构化提示词 + 实测耗时 |
| `presets/loras-reference.json` | **368 个 LoRA 清单**，按 22 类分组，含文件名和架构 |
| `samples/` | 14 张参考图 |

### 预设字段

```json
{
  "id": "k2cg_digital",
  "name": "Digital CG · K2-CG（Krea2）",
  "cat": "画风·厚涂",
  "model": "krea2_turbo_nvfp4.safetensors",
  "lora": "K2-CG.safetensors@1.0",
  "w": 832, "h": 1216,
  "steps": 8, "cfg": 1.0, "seed": 880011,
  "prompt": "【① 角色主体 · 换角色时重写这一段】...",
  "trigger": "无（用长句描述）",
  "promptRule": "无触发词，用英文长句描述：角色设定 → 配饰 → 质感 → 服装 → 光影...",
  "negative": "【第 1 层 · 基础质量】worst quality, low quality, blurry",
  "secs": 90
}
```

**最值得看的是 `promptRule`** —— 它解释了"为什么这么写"，比 prompt 本身有用。

---

## 硬件参考

本项目的所有数据来自：

```
CPU   AMD Ryzen 9 8940HX  16 核 32 线程
内存  32 GB
显卡  NVIDIA RTX 5060 Laptop GPU  8 GB（8151 MiB）
驱动  610.47
系统  Windows 11
```

**换成别的 8 GB 卡**（3060 Ti、4060、A2000 等），趋势一致但绝对数字会变。

---

## 目录结构

```
comfyui-8gb-recipes/
├── README.md
├── docs/
│   ├── 00-从零开始.md
│   ├── 01-环境与显存.md
│   ├── 02-基础概念.md
│   ├── 03-第一次出图.md
│   ├── 04-提示词写法.md
│   ├── 05-尺寸与耗时.md
│   ├── 06-三阶段流水线.md
│   ├── 07-LoRA使用.md
│   ├── 08-后期处理.md
│   ├── 09-LoRA训练.md
│   ├── 10-素材采集与打标.md
│   ├── 11-踩坑记录.md
│   ├── 12-模型获取.md
│   ├── 13-风格分类.md
│   └── 14-底模详解.md
├── presets/
│   ├── sfw-presets.json
│   └── loras-reference.json
├── samples/
└── LICENSE
```

---

## 18+ 附属仓库

成人向配方单独放在 [comfyui-8gb-recipes-nsfw](https://github.com/yusanbai12112/comfyui-8gb-recipes-nsfw)，22 个预设（不含猎奇类）。

本仓库只含 SFW 内容（88 个预设）。

---

## 关于不含的内容

本项目**不含**：

- 模型权重文件（版权和体积原因）
- 任何具体的下载服务配置
- 完整的 Web 界面

**只提供参数、方法、踩坑记录。**

---

## 相关项目

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) —— 主程序
- [kohya-ss/sd-scripts](https://github.com/kohya-ss/sd-scripts) —— LoRA 训练
- [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) —— GGUF 量化加载
- [ComfyUI-Impact-Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) —— 分块放大、Detailer
- [wd-eva02-large-tagger-v3](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3) —— 打标模型
- [ComfyUI-EreNodes](https://github.com/Erehr/ComfyUI-EreNodes) —— 提示词管理

---

## 免责声明

本项目仅记录**技术参数和实测数据**，供学习参考。

- 不含任何模型权重
- 不含任何下载工具
- 使用者的出图内容需自行遵守当地法律法规和目标平台的服务条款

---

## License

[MIT](LICENSE)
