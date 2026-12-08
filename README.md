# AIR Quiz 测试生成器

给 Codex 一个题材，生成可以答题、计分和看结果的中文测试。

## 下载

打开[最新版下载页](https://github.com/a63223370-ai/air-quiz/releases/latest)，在 Assets 下下载 ZIP，解压后使用。

- 想先玩：用浏览器打开「测试样例」里的动物性格测试。
- 想自己做：把 `air-quiz/SKILL.md` 交给 Codex，再告诉它想做的题材。
- 想长期用：把 `air-quiz` 文件夹放进项目的 `.agents/skills/`，用 `$air-quiz` 调用。

## 桌面交付和公开链接

测试做完并检查过后，AIR Quiz 默认在桌面交付 `index.html`。如果桌面已有其他网页的同名文件，新网页会放在桌面一个以测试命名的文件夹里。

想把测试发给别人时，可以让 Codex 用 Cloudflare Pages 直传 ZIP。技能包里有完整的发布步骤，包括登录交接、验证公开网址，以及如何给原项目发新版并沿用同一个链接。
