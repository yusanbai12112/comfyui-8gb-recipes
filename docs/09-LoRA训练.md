# LoRA 训练完整流程

> 从"想训一个自己的画风"到"训出能用的文件"，全流程。
> 8 GB 本地能训，云端更快。

---

## 一、先搞清楚要训什么

LoRA 有四种用途，训练方法不同：

| 类型 | 训什么 | 素材量 | 难度 |
|---|---|---|---|
| **画风 LoRA** | 某种笔触/上色/质感 | 500-3000 张 | 中 |
| **角色 LoRA** | 某个具体角色 | 20-100 张 | 低 |
| **服装/道具** | 某套衣服或物件 | 30-100 张 | 低 |
| **概念 LoRA** | 某种姿势/构图/效果 | 50-200 张 | 中 |

**新手建议从角色 LoRA 开始** —— 素材少、效果好判断、不容易跑偏。

**画风 LoRA 最难**，需要大量高质量素材，而且容易学到噪声（比如把手学成画风特征）。

---

## 二、硬件和时间

### 本地训练（8 GB）

| 项目 | 数据 |
|---|---|
| 可训分辨率 | 384-512（再高会 OOM） |
| rank | 16-32 |
| 速度 | **1.6-2.0 秒/步** |
| 1000 步耗时 | 约 30 分钟 |
| 可训类型 | 角色 / 服装 / 小规模画风 |

**8 GB 能训，但分辨率受限**。384 训出来的 LoRA 在 1024 出图时效果会打折。

### 云端训练

| 显卡 | 显存 | 可训分辨率 | rank | 成本 |
|---|---|---|---|---|
| A10 | 24 GB | 1024 | 64 | 约 2-3 元/小时 |
| A100 | 40/80 GB | 1024+ | 128 | 约 8-15 元/小时 |
| RTX 4090 | 24 GB | 1024 | 64 | 约 2-4 元/小时 |

**训一个画风 LoRA（3000 步）在 A10 上约 50-80 分钟，成本 3-5 元。**

### 时间估算公式

```
总时间 ≈ 步数 × 每步秒数
每步秒数 ≈ 0.002 × 分辨率² × batch_size / 显存系数
```

粗略经验：
- 512 分辨率、batch 1、8 GB → 1.8 秒/步
- 1024 分辨率、batch 1、24 GB → 2.5 秒/步

---

## 三、素材采集

### 关键原则

**素材质量 > 素材数量**。

100 张高清、构图多样的图，好过 1000 张压缩过、构图雷同的图。

**采到的图分辨率要高**（1536×2048 这种），**这种尺寸才有足够的褶皱/蕾丝/纹样细节供模型学**。

### 去哪找

**可达的图站**（国内直连）：

| 站点 | 地址 | 特点 |
|---|---|---|
| **safebooru** | `safebooru.org` | 有 API，tag 体系完整 |
| **biligame 图鉴** | `biligame.com` | 游戏角色立绘，质量高 |
| **米哈游官网** | `ys.mihoyo.com` | 官方立绘 |
| **ModelScope** | `modelscope.cn` | 数据集 |
| **hf-mirror** | `hf-mirror.com` | HuggingFace 镜像 |

**需要处理的站点**：

| 站点 | 状态 |
|---|---|
| Civitai | 主域被阻断，见 [12-模型获取](12-模型获取.md) |
| pixiv | 不可达 |
| danbooru | 不可达 |
| yande.re / konachan / gelbooru | 不可达 |
| huggingface.co | 不可达（用 hf-mirror 替代） |

### safebooru API 用法

```
https://safebooru.org/index.php?page=dapi&s=post&q=index&tags=<标签>&limit=100&pid=<页码>
```

返回 XML，`<file_url>` 是图片地址。

**坑**：`scenery no_humans` 这类纯风景标签下，大量图的 `rating` 是 `q`（questionable）。如果只放行 `s`（safe），250 张会滤到只剩 1 张。

**正确做法**：
- 风景/室内类：放行 `s` 和 `q`
- 服饰类：放行 `q` 之后用 **NudeNet 实际扫画面**，命中裸露才删
- **以画面为准，不以站点评级为准**

### 素材整理的目录结构

```
dataset/
├── 01_style_name/
│   ├── img_001.png
│   ├── img_001.txt      ← 对应的 caption
│   ├── img_002.png
│   ├── img_002.txt
│   └── ...
```

**图片和 caption 同名同目录**，这是 kohya-ss 训练脚本的标准格式。

### 素材清洗

下完图先做这几件事：

1. **去重**（感知哈希，避免同一张图多个版本）
2. **去低质**（分辨率 < 1024 的删掉）
3. **去水印**（有 logo 的删掉）
4. **人工过一遍**（挑出构图雷同的，保留多样的）

---

## 四、打标（caption）

### 为什么这一步最关键

**这是最多人做错的一步。**

**错误做法**：所有图共用一个固定触发词（`--instance_prompt "mystyle"`）。

**后果**：模型只学到"整体画风"，学不到"这张图里有蕾丝、有窗帘、有颈饰"。

**正确做法**：**每张图独立 caption**。

这是"背景/服饰/饰品不精致"的正面解法。

### 工具：WD14 Tagger

**模型**：`SmilingWolf/wd-eva02-large-tagger-v3`

输出 Danbooru 风格的逗号分隔标签，10861 个标签，输入 448×448。

### ⚠️ 最大的坑：预处理必须 BGR

**这是会静默失败、不报错、不崩溃的坑。**

| 预处理 | 正确性 |
|---|---|
| **BGR / 255** | ✅ 正确（torch 版） |
| RGB / 255 | ❌ 只有 7/15 标签重合 |
| RGB 0-255 | ❌ 0/15 重合 |
| BGR 0-255 | ❌ 0/15 重合 |

**错误预处理的后果**：输出 `blue_skin`、`cyclops` 这类胡说标签，**而且不报错**。

**注意两个版本不能照搬**：
- onnx 版：正确输入是 **BGR 不缩放**
- torch 版：正确输入是 **BGR 除以 255**

### 速度对比

| 方式 | 速度 |
|---|---|
| onnxruntime CPU | 2.0-2.7 秒/张 |
| **torch GPU batch=16** | **0.15-0.19 秒/张**（快 14 倍） |

**5108 张图：CPU 要 3.8 小时，GPU 只要 12 分钟。**

### onnxruntime-gpu 的问题

onnxruntime-gpu 1.30 的 CUDA provider 在某些环境起不来，会**静默降级到 CPU**（不报错）。

**绕开方法**：用 `timm` + `safetensors` 直接跑 torch。

### 输出格式

Danbooru 风格，逗号分隔：

```
1girl, solo, long hair, silver hair, blue eyes, white dress, 
lace, frills, ribbon, window, curtains, indoor, soft lighting
```

**规则**：
- **触发词放最前面**
- 下划线转空格（`long_hair` → `long hair`）
- 括号转义（`\(` `\)`）
- **角色名默认丢弃**（`category==4` 的标签）—— 训画风时角色名是噪声

### 打完必须清有害标签

**实测清理了 2187 个文件 / 3783 个标签**：

| 标签 | 出现次数 | 为什么要清 |
|---|---|---|
| **`censored`** | 1030 | 教模型"该打码" |
| **`virtual youtuber`** | 760 | 训画风时是噪声 |
| **`mosaic censoring`** | 689 | 教模型"该打码" |
| **`blurry`** | 319 | **教模型"这种画风就该是糊的"** |
| **`pubic hair`** | 270 | 内容限制 |
| `female pubic hair` | 115 | 内容限制 |
| `sketch` | 107 | 除非就要草稿风 |
| `monochrome` | 87 | 除非就要单色 |

**`blurry` 这条最要命** —— 写进 caption 等于教模型"该糊"，正好对应"细节糊、手是糊的"的抱怨。

**注意**：**`uncensored` 是正向词，要保留**。

### 覆盖率检查

打完统计一下：

```
总图数       5108
已打标       5108  (100%)
服饰类命中   6723 次
饰品类命中   2789 次
背景类命中   2315 次
异常标签占比 0.032%
```

**服饰/饰品/背景类命中次数高**，说明 caption 学到了这些细节，不是只学了"1girl"。

---

## 五、训练参数

### 核心参数

| 参数 | 作用 | 8 GB 建议 | 24 GB 建议 |
|---|---|---|---|
| **分辨率** | 训练图尺寸 | 384-512 | 1024 |
| **rank (dim)** | LoRA 容量 | 16-32 | 32-64 |
| **alpha** | 通常是 rank 的一半 | rank/2 | rank/2 |
| **batch_size** | 每批图数 | 1 | 1-2 |
| **学习率** | 1e-4 起 | 1e-4 | 1e-4 |
| **总步数** | 见下 | 1000-2000 | 2000-4000 |
| **text_encoder_lr** | 文本编码器学习率 | 1e-5 | 1e-5 |

### 步数怎么定

**经验公式**：

```
总步数 ≈ 素材数 × 重复次数 × epoch
```

| 素材量 | 重复 | epoch | 总步数 |
|---|---|---|---|
| 30 张（角色） | 10 | 10 | 3000 |
| 100 张（服装） | 5 | 10 | 5000 |
| 500 张（画风） | 2 | 3 | 3000 |
| 3000 张（画风） | 1 | 2 | 6000 |

**判断训练够了没有**：每 500-1000 步导出一个 checkpoint，出图对比，选效果最好的那个，不是最后一个。

### 学习率

- **1e-4** 是标准值
- 训不动（loss 不降）→ 提到 2e-4
- 过拟合（出图千篇一律）→ 降到 5e-5

### loss 参考

正常曲线：

```
初始 0.28-0.35
100 步 0.15-0.20
500 步 0.08-0.12
1000 步 0.05-0.08
2000 步 0.03-0.05
```

**loss 不再下降就该停了**，继续训只会过拟合。

---

## 六、训练脚本

### kohya-ss/sd-scripts（最主流）

```bash
git clone https://github.com/kohya-ss/sd-scripts
cd sd-scripts
pip install -r requirements.txt
```

**SDXL LoRA 训练命令示例**：

```bash
accelerate launch --num_cpu_threads_per_process 8 sdxl_train_network.py \
  --pretrained_model_name_or_path="models/sdxl_base.safetensors" \
  --train_data_dir="dataset" \
  --output_dir="output" \
  --output_name="my_lora" \
  --resolution=1024 \
  --network_module=networks.lora \
  --network_dim=32 \
  --network_alpha=16 \
  --learning_rate=1e-4 \
  --text_encoder_lr=1e-5 \
  --train_batch_size=1 \
  --max_train_steps=3000 \
  --save_every_n_steps=500 \
  --mixed_precision=fp16 \
  --gradient_checkpointing \
  --caption_extension=".txt" \
  --shuffle_caption \
  --keep_tokens=1
```

**关键参数说明**：

| 参数 | 作用 |
|---|---|
| `--network_dim` | rank，容量大小 |
| `--network_alpha` | 通常设 rank 的一半 |
| `--shuffle_caption` | 打乱 caption 顺序，防止模型死记顺序 |
| `--keep_tokens=1` | 保留前 1 个 token 不动（就是触发词） |
| `--gradient_checkpointing` | 省显存，慢 20-30% |

### 8 GB 显存的额外参数

```bash
  --resolution=512 \
  --network_dim=16 \
  --train_batch_size=1 \
  --gradient_checkpointing \
  --xformers \
  --cache_latents \
  --cache_latents_to_disk \
  --lowram
```

如果还 OOM，加 `--optimizer_type=AdamW8bit`（8bit 优化器省一半优化器显存）。

### 云端训练封装

写一个 shell 脚本管理整个流程：

```bash
# cloud-train.sh
case "$1" in
  setup)     # 装环境
  prepare)   # 传数据、预处理
  train)     # 开始训练
  download)  # 拉回结果
  list)      # 看进度
esac
```

**好处**：云端实例是按小时计费的，脚本化能省掉大量手工操作时间。

---

## 七、训练完怎么验收

### ① 先看 loss 曲线

正常应该平滑下降，最后趋平。如果震荡剧烈，学习率太高。

### ② 出图对比

**同一组种子 + 同一组提示词**，分别挂和不挂 LoRA，对比：

```
种子 12345，832×1216，28 步，CFG 6.0，提示词完全相同
├── 不挂 LoRA  → A.png
└── 挂 my_lora@0.8 → B.png
```

**要看的**：
- 画风是否明显变化
- 有没有学到不该学的东西（比如多手、奇怪构图）
- 细节（发丝、蕾丝、眼睛层次）是否提升

### ③ 换权重扫一遍

```
@0.5  @0.6  @0.7  @0.8  @0.9  @1.0
```

找出**风格明显但不过曝**的那个权重。

### ④ 换角色测试

挂同一个 LoRA，换 3-5 个不同角色，看：
- 画风是否稳定
- 有没有把训练集里的角色特征带出来

**如果换角色后画风就崩了，说明训练集太单一，模型记住的是角色而不是画风。**

---

## 八、常见问题

### 出图完全没变化

- 触发词没写
- 权重太低（试 1.0）
- 架构不匹配（SDXL 的 LoRA 挂到 SD1.5 上）

### 出图千篇一律

- 过拟合：降步数、降学习率、加 `shuffle_caption`
- 素材太单一：加更多样的图

### 学到了一堆不该学的东西

**典型症状**：满图长手、背景出现奇怪的元素。

**原因**：训练集里有显著特征被当成画风学了。

**实例**：有个画风 LoRA 只挂 @0.25，**照样在背景蹦出好几只巨手**。原因是它在 `down/mid` 层（管全局构图），把手学成了画风特征。

**解决**：**从素材里剔除该类特征显著的图**，重新训。

### 细节还是糊

- caption 里有 `blurry`（**最可能**）
- 分辨率太低（384 训的 LoRA 在 1024 出图会打折）
- 素材本身就不清晰

### 手还是畸形

**LoRA 解决不了手的问题**。

决定手部质量的排序：
```
手占多少像素 > 局部重绘 > 底模能力 > 部位 LoRA > 提示词
```

832×1216 全身图里手只有 60×60 像素，这个信息量下挂多少 LoRA 都没用。**要靠局部精修放大到 1024**。

---

## 九、进阶：LoRA 层文件

**不用烘焙，按层拆开用。**

训练出的 LoRA 包含不同层的权重，不同层管不同的事：

| 层 | 管什么 | 键数 |
|---|---|---|
| `down_blocks` + `mid_block` | **全局构图、画风** | 544 |
| `up_blocks` | **局部细节、部位** | 576 |
| 全部 | 完整 | 1120 |

**拆层的好处**：可以**分别挂、分别调权重**，比烘焙合并灵活得多。

```
--lora "style@0.7;hand@0.85"
```

**注意**：运行时挂多个 LoRA 与烘焙合并**数学上等价**（都是线性相加）。不存在"烘焙会崩、运行时挂不会崩"。

**真正的问题是**：`up_blocks.0` 占了 up 键的 83%（480/576），**五个部位 LoRA 同时挂就是在这 480 个键上直接相加，必然互相污染**。

---

## 十、训练检查清单

```
准备阶段
□ 明确要训什么类型（画风/角色/服装/概念）
□ 素材 ≥ 最低量（角色 20 张 / 画风 500 张）
□ 素材分辨率 ≥ 1024
□ 去重、去低质、去水印

打标阶段
□ WD14 预处理确认是 BGR（torch 版要 /255）
□ 抽查 10 张，看标签是否合理
□ 清掉 blurry / censored / mosaic censoring / virtual youtuber
□ 保留 uncensored
□ 统计覆盖率（应该 100%）

训练阶段
□ 分辨率 / rank / 步数 按硬件选对
□ 每 500 步存 checkpoint
□ 盯 loss 曲线

验收阶段
□ 同种子对比挂/不挂
□ 扫权重 0.5-1.0
□ 换 3-5 个角色测稳定性
□ 检查有没有多手等异常
```

---

## 十一、参考

- [kohya-ss/sd-scripts](https://github.com/kohya-ss/sd-scripts) —— 训练脚本
- [SmilingWolf/wd-eva02-large-tagger-v3](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3) —— 打标模型
- [10-素材采集与打标](10-素材采集与打标.md) —— 详细采集方法
- [07-LoRA使用](07-LoRA使用.md) —— 训完怎么用
