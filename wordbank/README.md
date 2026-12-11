# Wordbank — 生词库

Claude（做视频用）请读这个文件：
`wordbank/vocabulary.csv`

格式：CSV，UTF-8，首行是表头。
列：word（德语词，含词性变化）| article_plural（冠词/复数，如 der, die, -en）| pos（词性）| chinese（中文意思）| example_de（德语例句）| example_zh（例句中文）| source（来源：听力/工作/生活/第X集）| date_added（YYYY-MM-DD）| status（unused 待用 / used 已用）| used_in_episode（用在哪集，如 ep38，空表示未用）

使用规则：
1. 做新一集时，优先从 status=unused 的词里挑 20 个，按主题分组，不要重复已用词。
2. 挑完后把这 20 个词的 status 改成 used，并填 used_in_episode。
3. 不要改其他列，不要删行。

原始文件地址（可直接读）：
https://raw.githubusercontent.com/JieDong726/Germanlearning/main/wordbank/vocabulary.csv
