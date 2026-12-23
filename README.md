# c990china

文档 / 工具控。喜欢把重复劳动自动化，顺手给开源项目提 PR。

## 我维护的项目 · Projects

- **[omni-md-toolkit](https://github.com/c990china/omni-md-toolkit)** — 任意文档一键转成干净、可审阅的 Markdown（Word / PPT / PDF / Kindle 电子书…）。`pip install omni-md-toolkit` · [PyPI](https://pypi.org/project/omni-md-toolkit/)
- **[srt-cn-translate](https://github.com/c990china/srt-cn-translate)** — 外文字幕翻译流水线：纯中文＋中英双语两份成品，时间轴 100% 保持。`pip install srt-cn-translate` · [PyPI](https://pypi.org/project/srt-cn-translate/)
- **[pdf-bilingual-layout](https://github.com/c990china/pdf-bilingual-layout)** — 双语 PDF 排版：原文在左、中文译文逐块对齐在右
- **[rime-wubi-multimode](https://github.com/c990china/rime-wubi-multimode)** — Rime 小狼毫 · 极点五笔86：z 引导拼音 + 反引号引导英文
- **[reader3-ai-assistant](https://github.com/c990china/reader3-ai-assistant)** — 智能电子书阅读器，集成 AI 助手
- **[md-to-word-single-file](https://github.com/c990china/md-to-word-single-file)** — Markdown 转 Word 单文件工具

## 开源贡献 · Open-source contributions

### 已合并 PR · Merged pull requests（共 8 个）

> 其中向他人仓库合并 5 个，自己维护的仓库合并 3 个。

- **[PDFCraftTool/pdfcraft](https://github.com/PDFCraftTool/pdfcraft)**：PR [#399](https://github.com/PDFCraftTool/pdfcraft/pull/399) — `fix(editor): scan every page when stepping through Find results`；PR [#400](https://github.com/PDFCraftTool/pdfcraft/pull/400) — `fix(studio): make the active document tab visible at a glance`；PR [#401](https://github.com/PDFCraftTool/pdfcraft/pull/401) — `feat(page-dimensions): add centimeters display unit`。
- **[fatihuzuntas/rattle-anything](https://github.com/fatihuzuntas/rattle-anything)**：PR [#35](https://github.com/fatihuzuntas/rattle-anything/pull/35) — Cap boundary tuples at half of `--cases` so `--seed` matters。
- **[symfony-swoole/swoole-bundle](https://github.com/symfony-swoole/swoole-bundle)**：PR [#506](https://github.com/symfony-swoole/swoole-bundle/pull/506) — `fix(docker): interpolate ${SWOOLE} in the cli target's cache refs`。
- **[c990china/omni-md-toolkit](https://github.com/c990china/omni-md-toolkit)**（自有仓库）：PR [#1](https://github.com/c990china/omni-md-toolkit/pull/1) — 打包为 PyPI 包 omni-md-toolkit（v1.4.0）+ 42 个测试 + CI + 贡献模板。
- **[c990china/srt-cn-translate](https://github.com/c990china/srt-cn-translate)**（自有仓库）：PR [#1](https://github.com/c990china/srt-cn-translate/pull/1) — 打包为 PyPI 包 srt-cn-translate（v1.1.0）+ 三处修复 + 测试/CI/贡献模板。
- **[c990china/reader3-ai-assistant](https://github.com/c990china/reader3-ai-assistant)**（自有仓库）：PR [#1](https://github.com/c990china/reader3-ai-assistant/pull/1) — Reader3 AI Assistant 代码审查报告。

### 其他贡献记录

- **[caveman](https://github.com/JuliusBrussee/caveman)**（作者 [@JuliusBrussee](https://github.com/JuliusBrussee)）：PR [#699](https://github.com/JuliusBrussee/caveman/pull/699)（未合并）— 让 `evals/llm_run.py` 具备容错能力：单次 `claude -p` 调用失败时保留已完成结果、写出 `results.partial.json`，而不再丢弃整轮评测运行。该修复被 **3.2.0** 版本采纳并署名为 **co-author**（合并于 PR [#1199](https://github.com/JuliusBrussee/caveman/pull/1199)）。
- **[xsime](https://github.com/scholay-xsime/xsime)**（原名 rimes，作者 [@scholay](https://github.com/scholay)）：Issue [#83](https://github.com/scholay-xsime/xsime/issues/83) — 报告 Windows 下 `state.json` 丢失后卸载崩溃（TSF 注册残留）的高优先级 bug，并附实体机复现与修复补丁（PR [#84](https://github.com/scholay-xsime/xsime/pull/84)，未合并）。维护者在 #84 中致谢；修复由官方 PR [#88](https://github.com/scholay-xsime/xsime/pull/88) 接续实现，随 **Windows 1.1.1** 发布。

### 提交 / 反馈记录 · Submitted & reported (未合入)

> 下列两条指向的 `babygoton/WorkDaddy` 仓库现已不可公开访问，链接可能失效。

- **WorkDaddy**：PR [#387](https://github.com/babygoton/WorkDaddy/pull/387) — POSIX 守护进程锁身份校验，修复 PID 复用导致的启动死循环。**已关闭、未合并**（上游已在后续版本自行修复）。
- **WorkDaddy**：Issue [#388](https://github.com/babygoton/WorkDaddy/issues/388) — 反馈面板点升级后安装程序卡在中间无法继续。**已关闭**（维护者称已在最新版本处理）。
