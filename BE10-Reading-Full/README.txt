BE10 Reading 四阶段考试网页（修订版）

本版本根据用户要求重做四种不同的考试模式，并加入可单独练习/整套连考功能。

一、四部分规则
- Stage 1：每题先显示题干与文章；60 秒后显示 A-D 选项；每题最多 2 分钟。8 题默认 16 分钟。
- Stage 2：先显示标题库和段落匹配任务；60 秒后显示文章 A-G；本部分 8 分钟。
- Stage 3：先显示信息陈述；60 秒后显示文章 A-G；本部分 11 分钟。
- Stage 4：题目、空缺与选项从开始时全部显示；本部分整体 14 分钟。
- 整套按 Stage 1→2→3→4 顺序进行，默认 49 分钟；首页也可分别启动任一 Stage。

二、题库来源
- 已内置用户上传的 Reading Test Skills Week 7 Stage 1 PDF 的 8 道题。导入文件名为该 PDF 原名（或文件内容大小与原件一致）时，会直接载入已校对题库，不依赖 PDF.js CDN。此 PDF 本身只有 Stage 1，不包含 Stage 2-4。
- 网页打开后会自动尝试加载原网页的 3 套完整真题；也可点击首页按钮手动重试。它会从 https://github.com/zxu637902-cmyk/be10-reading 的公开 index.html 读取原网页三套题库，若网络/CDN不可用可下载该网页的 index.html 再通过导入功能载入。
- 用户上传文件可导入可搜索 PDF、扫描版 PDF（浏览器 OCR）、DOCX、TXT、JSON；旧版 .doc 请先另存为 .docx。PDF/DOCX 解析库从 CDN 加载，需联网。
- PDF/DOCX 自动识别采用启发式规则；复杂表格、跨栏排版、扫描质量差的文件可能需要整理成 JSON 模板后导入。导入成功会显示识别到的 Stage 数量，不会虚构缺失题目。

三、运行
直接双击 index.html 可打开；推荐在项目目录运行：
  python3 -m http.server 8000
浏览器打开 http://localhost:8000

四、公开部署
将 index.html 上传到 GitHub 仓库根目录，Settings → Pages → Deploy from a branch → main → /(root)。
本项目是静态网页，无需服务器端数据库。上传文件在浏览器本地解析；个人答题数据留在当前浏览器。

五、限制
- 旧版 Word .doc 需要先转换成 .docx。
- 标准可搜索 PDF 直接提取文字；扫描 PDF 使用 Tesseract.js OCR，首次需要联网加载 OCR 语言模型。
- 只有题库中含正确答案/解析时才会自动评分。文件未提供的答案不做猜测。
- 不是 Schoolyear 正式考试软件或监考系统，也不连接学校的 Schoolyear 账号。
