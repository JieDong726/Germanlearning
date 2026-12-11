# learner/inbox/ — 待合并的错题（Muse → Claude）

`learner/errors.csv` 只由 Claude 写。Muse（或学习者）发现的新错误先放到这里，Claude 每天早上合并进 errors.csv，然后删掉已合并的文件。

文件名：`YYYY-MM-DD-muse.md`（同一天多次就加 `-2`、`-3`）。格式固定如下（Muse 不能写 GitHub 时，学习者把同样的块粘贴给 Claude）：

```
## Muse 错题块 2026-12-12
### 错误
- tag: modalverb-wir | wrong: Wir kann morgen kommen. | right: Wir können morgen kommen. | note: 口语，第二次
- tag: new:Perfekt sein/haben | wrong: Ich habe gefahren. | right: Ich bin gefahren. | note: 移动动词用 sein
### 发音
- wort: Bürste | wie: Ü 圆唇 | note: 读成了 Burste
### 新词 / 表达
- kriegen | 得到（口语）| Das kriegen wir hin.
### 复习结果
- da-wort-vor-dass: ok
- nebensatz-verbende: fail
### 学习者的理解
- da-wort-vor-dass: 我现在先想动词带哪个介词，再决定 darauf
```

规则：
- `tag` 用 `learner/tags.json` 里已有的标签；没有合适的就写 `new:简短描述`，Claude 合并时会建新标签并挂到语法树节点上。
- 只记**真的错了**的句子，每条要有正确版本。
- 复习结果只写 `ok` 或 `fail`。
