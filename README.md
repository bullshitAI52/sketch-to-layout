# sketch-to-layout（草图 → 布局图）

上传手绘草图，调用 AI 绘图服务生成户型布局图的 Web 工具（Flask 后端 + 网页前端），另附一份同名技能版。

## 主要功能

- 草图预处理：上传后自动转灰度、锐化、增强对比度，提高 AI 识别效果。
- AI 生成布局图：默认走 Replicate 的 ControlNet（canny 边缘）模型，也可在 `config.py` 切换到 Stability AI 或 OpenAI。
- 五种风格预设：现代简约、奢华住宅、办公空间、花园景观、工业风，生成时按风格套用提示词。
- 网页界面上传、生成与结果查看（模板在 `templates/index.html`），上传与生成结果分别存入 `uploads/`、`outputs/`。
- 技能版在 `sketch-to-layout/` 子目录（含 `SKILL.md` 与 `scripts/`、`styles/`），供技能化调用。

## 运行方式

```bash
pip install -r requirements.txt
# 先在 config.py 里填好所用服务商的 API Key
python app.py        # 默认 http://127.0.0.1:5050
```

也可以用仓库内的 `run.sh` 启动。

## 文件说明

`app.py` 为 Flask 主后端，`config.py` 为服务商、模型与生成参数配置，`templates/` 为网页模板，`sketch-to-layout/` 为技能版目录，`requirements.txt` 为 Python 依赖清单。
