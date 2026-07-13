文档主标题（H1）

副标题或摘要：简短说明文档用途。


1. 图片示例

示例图片 - 相对路径

示例图片带标题


2. 表格示例


2.1 基本表格（左对齐/右对齐/居中）graph LR
2.2 带表头与多行示例
3. 图表占位（如果你用图片方式插入图表）

建议把图表导出为 PNG/SVG，然后用上面的图片方法插入：销售图表示例

4. 可选：Mermaid（若 MarkText 启用 Mermaid 支持）
  A[开始] --> B{条件}
  B -->|是| C[处理1]
  B -->|否| D[处理2]
  C --> E[结束]
  D --> E
  如果 MarkText 未启用 Mermaid，以上会显示为代码块；若启用则直接渲染。


5. 备注与使用提示

• 把图片放到 ./images/ 下或在 MarkText 中直接拖拽/粘贴，编辑器会帮你保存并插入相对路径引用。

• 需要更复杂的排版（合并单元格等）时，可在外部制作后以图片形式插入。

• 编辑后在右侧/下方预览窗口查看最终渲染效果。

简短操作提示（网页方式，适合新手）

• 在你的仓库页面点击 “Add file” → “Create new file”。

• 在文件名输入框填入：docs/demo.md（这会在仓库中创建 docs 文件夹和 demo.md）。

• 把上面内容全部粘贴到编辑区。

• 在页面底部写 Commit message（例如：Add docs/demo.md — demo Markdown template），选择 “Commit directly to the main branch”，然后点击 “Commit new file”。
