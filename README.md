<img width="704" height="634" alt="PixPin_2026-03-17_10-59-05" src="https://github.com/user-attachments/assets/4a19d88a-8ed1-45be-ab04-fa292fdd76b6" />

# 基于 PyQt5 的批量图片转 GIF 工具：支持自定义顺序与间隔时间

在日常办公或自媒体创作中，我们经常需要将多张静态图片（如截屏、摄影作品或分步演示图）合成为一个 GIF 动态图。市面上虽然有很多在线工具，但往往存在隐私泄露风险、上传限制或强制水印。

今天，我们将使用 Python 的 **PyQt5** 和 **Pillow** 库，从零开发一个界面精美、功能强大的桌面端 GIF 生成工具。该工具支持**图片批量拖拽**、**自由调整播放顺序**以及**自定义帧间隔时间**。

---

## 核心功能亮点

1.  **高颜值界面**：采用现代简约设计，支持高 DPI 缩放，视觉体验更佳。
2.  **极简交互**：支持直接从资源管理器拖拽图片到窗口中。
3.  **顺序可控**：在列表中可以通过鼠标拖拽自由调整图片的先后顺序。
4.  **时间自定义**：精确设置每帧图片之间的间隔时间（毫秒级）。
5.  **自动适配**：自动将所有图片缩放至与第一张图片一致的尺寸，防止合成失败。
6.  **跨平台支持**：基于 Python 开发，Windows、macOS 和 Linux 均可运行。

---

## 准备工作

在开始之前，请确保你的电脑已安装 Python，并安装以下依赖库：

```bash
pip install PyQt5 Pillow
```

-   **PyQt5**：负责构建图形用户界面。
-   **Pillow (PIL)**：负责图片的读取、缩放和 GIF 合成。

---

## 代码实现解析

### 1. 现代化的界面设计 (QSS)

为了让工具看起来更专业，我们使用了 Qt Style Sheets (QSS) 进行深度美化：
- **圆角矩形**：按钮、输入框和列表项均采用圆角设计。
- **阴影效果**：为窗口主容器添加了柔和的阴影。
- **交互反馈**：悬停、选中状态下有明显的颜色变化。

```python
STYLE_SHEET = """
QMainWindow { background-color: #f5f6fa; }
QWidget#CentralWidget { background-color: #ffffff; border-radius: 10px; }
QPushButton#PrimaryBtn { background-color: #44bd32; color: white; border: none; font-weight: bold; }
...
"""
```

### 2. 实现支持拖拽的图片列表

为了提升用户体验，我们自定义了一个 `ImageListWidget` 类，继承自 `QListWidget`。通过重写 `dragEnterEvent` 和 `dropEvent`，实现了文件拖入功能。同时开启了 `InternalMove` 模式，让用户可以直接在列表内拖拽调整顺序。

```python
class ImageListWidget(QListWidget):
    def dropEvent(self, event):
        if event.mimeData().hasUrls():
            # 处理外部拖入的文件
            for url in event.mimeData().urls():
                file_path = url.toLocalFile()
                if file_path.lower().endswith(('.png', '.jpg', '.jpeg', '.bmp', '.webp')):
                    self.add_image_item(file_path)
        else:
            # 处理列表内部的顺序调整
            super().dropEvent(event)
```

### 3. GIF 合成的核心逻辑

利用 `Pillow` 的 `Image.save` 方法，我们可以轻松实现 GIF 的合成。关键参数包括 `save_all=True`（保存所有帧）、`append_images`（后续帧列表）和 `duration`（帧间隔时间）。

```python
def generate_gif(self):
    # ... 获取文件路径和列表顺序 ...
    frames = []
    for i in range(count):
        img = Image.open(file_path)
        # 统一尺寸（以第一张图为准）
        if not frames:
            base_size = img.size
        else:
            img = img.resize(base_size, Image.Resampling.LANCZOS)
        frames.append(img.convert('RGBA'))

    # 保存为 GIF
    frames[0].save(
        save_path,
        save_all=True,
        append_images=frames[1:],
        duration=self.spin_duration.value(),
        loop=0,
        disposal=2  # 清除背景，防止透明图层重叠
    )
```

---

## 如何使用

1.  **添加图片**：点击“添加图片”按钮选择文件，或直接从文件夹将多张图片拖入窗口列表。
2.  **调整顺序**：在列表中，长按某张图片并上下拖动，即可调整它在 GIF 中的出现顺序。
3.  **设置时间**：在底部的“间隔时间”框中输入毫秒数（例如 200ms 表示每秒播放 5 帧）。
4.  **生成导出**：点击绿色的“生成 GIF”按钮，选择保存位置，稍等片刻即可完成。

---

## 总结

这款工具不仅解决了图片转 GIF 的基础需求，更通过 PyQt5 强大的交互能力实现了“所见即所得”的排序功能。

**进阶思路**：
-   增加图片预览窗口。
-   支持设置 GIF 的循环次数。
-   添加图片的滤镜处理功能。

希望这个小工具能为你带来便利！如果有任何改进建议，欢迎交流。
