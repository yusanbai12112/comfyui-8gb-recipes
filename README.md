# 8 GB 显存跑 AI 绘图 · 实战手册

> 一份完全基于 **RTX 5060 Laptop 8 GB** 实测数据的本地出图指南。
> 不讲"买个 24G 卡就行"，只讲这 8 GB 怎么用满。

[![Android](https://img.shields.io/badge/GPU-8GB-3DDC97)]()
[![ComfyUI](https://img.shields.io/badge/ComfyUI-0.3.x-3DDC97)]()
[![Presets](https://img.shields.io/badge/预设-88%20个-3DDC97)]()
[![License](https://img.shields.io/badge/License-MIT-3DDC97)]()

---

## 为什么有这个项目

网上关于本地 AI 绘图的资料分两类：

1. **"买张 24G 卡"** —— 对 8 GB 用户没有帮助
2. **"用云端"** —— 那就不是本地了

而 8 GB 卡上真正的经验是这些：

- 哪个分辨率会突然开始换页（不是线性的）
- 同一个模型 nvfp4 和 Q6_K 差别在哪
- 为什么第一张图 400 秒、第二张 80 秒
- 为什么杀掉进程显存还是占着
- 哪些 LoRA 看起来能用其实架构不匹配

**这些没人系统写过。这个项目把它们记下来。**

---

## 内容

### 文档

| 文档 | 讲什么 |
|---|---|
| [01-环境与显存](docs/01-环境与显存.md) | ComfyUI 安装、模型目录、量化选择、启动参数 |
| [02-尺寸与耗时](docs/02-尺寸与耗时.md) | **110 个预设的实测耗时**，换页临界点在哪 |
| [03-提示词结构](docs/03-提示词结构.md) | 九块分块法、两种流派、负面分层 |
| [04-踩坑记录](docs/04-踩坑记录.md) | **17 个真实踩过的坑**，含排查过程 |
| [05-模型获取指南](docs/05-模型获取指南.md) | Civitai 三个域名、LiblibAI、国内访问思路 |
| [06-风格分类与共性](docs/06-风格分类与共性.md) | 9 大类风格的调法差异 |

### 数据

| 文件 | 内容 |
|---|---|
| `presets/sfw-presets.json` | **88 个预设**，模型 + LoRA + 参数 + 结构化提示词 + 实测耗时 |
| `presets/loras-reference.json` | **368 个 LoRA 清单**，按 22 类分组，含文件名和架构 |
| `samples/` | 部分预设的实际出图（14 张） |

---

## 三条最重要的结论

### ① 1.0 百万像素是舒适区

```
832×1216  →  WAI-Illustrious 40 秒
1536×2304 →  掉到 100 秒以上（换页）
```

临界点在 **2.0 百万像素**左右。超过不报错，但速度断崖。

### ② 耗时主要由底模决定，不是步数

```
Krea2 Turbo       8 步  →  90 秒
WAI-Illustrious  30 步  →  40 秒
```

**换底模比调步数影响大得多。**

### ③ 后处理才是最耗时的

```
纯出图         40-90 秒
分块放大 2x    3-5 分钟
身份编辑       10 分钟+
指令编辑       24 分钟（实测 1433 秒）
```

---

## 快速开始

```bash
# ① 装 ComfyUI（需要 Python 3.10-3.12，50 系卡要 cu128）
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
python -m venv venv && venv\Scripts\activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements.txt

# ② 装核心插件
#    ComfyUI-Manager / ComfyUI-GGUF / ComfyUI-Impact-Pack

# ③ 下模型（详见 docs/05-模型获取指南.md）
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
底模  waiNSFWIllustrious_v14（或任意 Illustrious 系）
尺寸  832×1216
步数  28
CFG   6.0
采样  euler_ancestral / normal
```

应该 **40 秒左右**出图。如果慢很多，看 [04-踩坑记录](docs/04-踩坑记录.md)。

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
│   ├── 01-环境与显存.md
│   ├── 02-尺寸与耗时.md
│   ├── 03-提示词结构.md
│   ├── 04-踩坑记录.md
│   ├── 05-模型获取指南.md
│   └── 06-风格分类与共性.md
├── presets/
│   ├── sfw-presets.json        88 个预设
│   └── loras-reference.json    368 个 LoRA 清单
├── samples/                    参考图
└── LICENSE
```

---

## 预设的字段说明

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

## 关于不含的内容

本项目**不含**：

- 模型权重文件（版权和体积原因）
- 任何下载服务或网络配置
- 完整的 Web 界面

**只提供参数、方法、踩坑记录。**

---

## 相关项目

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) —— 主程序
- [ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) —— GGUF 量化加载
- [ComfyUI-Impact-Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) —— 分块放大
- [ComfyUI-EreNodes](https://github.com/Erehr/ComfyUI-EreNodes) —— 提示词管理节点
- [comfyui-styles_csv_loader_zh](https://github.com/assemly/comfyui-styles_csv_loader_zh) —— 中文风格加载

---

## 免责声明

本项目仅记录**技术参数和实测数据**，供学习参考。

- 不含任何模型权重
- 不含任何下载工具或加速服务
- 使用者的出图内容需自行遵守当地法律法规和目标平台的服务条款

---

## License

[MIT](LICENSE)
