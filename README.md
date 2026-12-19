# c990china

文档 / 工具控。喜欢把重复劳动自动化，顺手给开源项目提 PR。

## 开源贡献 · Open-source contributions

- **[caveman](https://github.com/JuliusBrussee/caveman)**（作者 [@JuliusBrussee](https://github.com/JuliusBrussee)）：PR [#699](https://github.com/JuliusBrussee/caveman/pull/699)（未合并）— 让 `evals/llm_run.py` 具备容错能力：单次 `claude -p` 调用失败时保留已完成结果、写出 `results.partial.json`，而不再丢弃整轮评测运行。该修复被 **3.2.0** 版本采纳并署名为 **co-author**（合并于 PR [#1199](https://github.com/JuliusBrussee/caveman/pull/1199)）。
- **[xsime](https://github.com/scholay-xsime/xsime)**（原名 rimes，作者 [@scholay](https://github.com/scholay)）：Issue [#83](https://github.com/scholay-xsime/xsime/issues/83) — 报告 Windows 下 `state.json` 丢失后卸载崩溃（TSF 注册残留）的高优先级 bug，并附实体机复现与修复补丁（PR [#84](https://github.com/scholay-xsime/xsime/pull/84)，未合并）。维护者在 #84 中致谢；修复由官方 PR [#88](https://github.com/scholay-xsime/xsime/pull/88) 接续实现，随 **Windows 1.1.1** 发布。

## 提交 / 反馈记录 · Submitted & reported (未合入)

> 下列两条指向的 `babygoton/WorkDaddy` 仓库现已不可公开访问，链接可能失效。

- **WorkDaddy**：PR [#387](https://github.com/babygoton/WorkDaddy/pull/387) — POSIX 守护进程锁身份校验，修复 PID 复用导致的启动死循环。**已关闭、未合并**（上游已在后续版本自行修复）。
- **WorkDaddy**：Issue [#388](https://github.com/babygoton/WorkDaddy/issues/388) — 反馈面板点升级后安装程序卡在中间无法继续。**已关闭**（维护者称已在最新版本处理）。
