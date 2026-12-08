# user_predict — 用户预测插件

用户输入行为学习与预测插件。通过记录用户的词语搭配习惯，在输入时自动提供预测候选词。

**原始项目：[rime-wanxiang-lua](https://github.com/amzxyz/rime-wanxiang/blob/wanxiang/lua/wanxiang/user_predict.lua)**

## 功能

- **学习**: 自动记录用户上屏的词语顺序（S-Gram / 2-Gram / 1-Gram / P-Gram）
- **预测**: 基于历史数据，提供下一步可能输入的候选词
- **衰减**: 时间衰减算法，越久远的数据权重越低
- **回滚**: BackSpace 撤销最近一次学习写入
- **清理**: 自动清理过期数据（1/2-Gram 90天，P-Gram 30天）
- **导入**: `/sgin` 从 `user_predict/sgram_file`（默认 `predict_sgram.txt`）导入 S-Gram 数据（用户目录优先，共享目录回退）
- **ABA 防折返**: 防止"你好"→"你好"的无效自循环
- **语境隔离**: 语气符号后跟句尾助词时断句 + 超时自动重置记忆链
- **标点不打断**: 输入标点符号（,，。！？等）不会中断预测链

## 构建

```sh
cd librime
make        # Release 构建
make debug  # Debug 构建（含 stderr 日志）
```

产物: `build/lib/rime-plugins/librime-user-predict.so`

## 安装

```sh
# 系统安装
sudo cmake --install build --prefix /usr

# 或手动复制
sudo cp build/lib/rime-plugins/librime-user-predict.so /usr/lib/rime-plugins/
```

## 配置

### 引擎组件

```yaml
engine:
  processors:
    - user_predict_processor        # 必须
  translators:
    - user_predict_translator       # post 模式需要
  filters:
    - user_predict_filter           # reorder 模式需要
```

### 开关

```yaml
switches:
  - name: prediction
    reset: 1                       # 1 = 默认开启
    states: ["预测关", "预测开"]
```

### 配置项

| 键 | 类型 | 默认值 | 说明 |
|----|------|--------|------|
| `predict_style` | string | `"reorder"` | 预测模式：`reorder` / `post` / `all` / `off` |
| `max_candidates` | int | `5` | 预测候选最大数量 |
| `max_predictions` | int | `3` | 连续预测链最大长度 |
| `expiry_days` | int | `90` | 数据保留天数 |
| `decay_rate` | double | `0.85` | 时间衰减系数（越小衰减越快） |
| `context_timeout` | int | `30000` | 语境超时（毫秒） |
| `max_memory_branches` | int | `15` | 每次查询最大分支数 |
| `db_name` | string | `"user_predict"` | 数据库名（自动补 `.userdb`） |
| `sgram_file` | string | `"predict_sgram.txt"` | `/sgin` 导入的 S-Gram 文件名或路径 |
| `use_space_to_commit` | bool | `true` | 是否允许空格键上屏预测候选（仅 post/all 模式） |

### 预测模式

**reorder**（PC 推荐）— 调频现有候选：

```yaml
engine:
  processors:
    - user_predict_processor
  filters:
    - user_predict_filter

user_predict:
  predict_style: "reorder"
```

**post** — 标准预测：

```yaml
engine:
  processors:
    - user_predict_processor
  translators:
    - user_predict_translator

user_predict:
  predict_style: "post"
```

**all** — 混合模式，同时启用 post 预测与 reorder 调频：

```yaml
engine:
  processors:
    - user_predict_processor
  translators:
    - user_predict_translator
  filters:
    - user_predict_filter

user_predict:
  predict_style: "all"
```

> 效果：上屏"你好"后显示"世界"等预测候选（post），用户继续输入"世界"的拼音时，"世界"会被自动提权到候选列表首位（reorder）。

### 管理命令

| 输入 | 功能 |
|------|------|
| `/sgin` | 导入 S-Gram 数据 |

`/sgin` 按 `user_predict/sgram_file`（默认 `predict_sgram.txt`）按以下顺序查找：

1. `user_data_dir`（用户数据目录）
2. `shared_data_dir`（共享数据目录）

若配置为绝对路径则直接使用该路径；两个位置都找不到文件时静默返回，无任何提示。

文件格式：每行以 `S|` 开头，后跟以空格分隔的词语序列；`#` 开头的注释行会被忽略，相邻两词作为一条 S-Gram 写入数据库。

```
S|如果灯下总有人等待 那扇窗被风吹开
S|我尝不出回忆浓淡 任凭思绪在车窗上浮现
```
