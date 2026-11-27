# 厚书翻页片头模板

用途：钩子结束后，先播放“今晚，翻开这一页”，再由一本打开的厚书连续翻过六本同类书的真实封面，最后停在本集书封。

## 固定资源

- 六本候选书封：`media/covers/`，来源与书目信息见 `cover-sources.json`。
- 翻页音效：`assets/sfx/paper-page-turn.wav`；每次翻页动作起始帧各叠加一次，建议音量为正文配音下的低存在感层。
- 视觉与节奏：遵守项目根目录 `DESIGN.md`。

## 每集仅替换三项

1. 目标书封：保存为 `episodes/<书名>/images/book-cover.jpg`。
2. 目标书名与作者：替换模板中的 `{{TARGET_TITLE}}` 和 `{{TARGET_AUTHOR}}`。
3. 同类候选书：需要更换时，同时更新 `cover-sources.json` 和 `media/covers/`。

没有 `book-cover.jpg` 时，制作流程必须停下要求补充真实封面，不能再用氛围图代替书封。
