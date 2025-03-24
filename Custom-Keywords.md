````markdown
# 关键词
在基础游戏中，关键词是像“格挡”、“保留”、“弱”、“脆弱”等这样的东西，这些词会被高亮显示并且有相关的工具提示信息。

# API
`addKeyword(String[] names, String description)` - 只在你从 `EditKeywordsSubscriber` 得到的 `receiveEditKeywords` 回调中调用这个方法，否则你的关键词可能不会被正确初始化。

* `names` - 这应该是一个包含与目标单词相似的单词的数组。`(类似这样 {"block", "blocks"})`。名称必须全部为小写，否则将无法工作。
* `description` - 这是关键词的描述。

# 示例
在你的 EditKeywordsSubscriber 方法中，假设你想创建一个名为“Ice”的关键词，其文本为“将对下一次带有‘冰’描述的攻击应用一个增益。”：

```java
BaseMod.addKeyword({"ice"},"将对下一次带有‘冰’描述的攻击应用一个增益。");
```

就是这么简单！示例和方法由 `@Blank The Evil` 提供。
````