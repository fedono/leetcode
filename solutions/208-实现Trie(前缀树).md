# 208-实现 Trie (前缀树)

[原题](https://leetcode.cn/problems/implement-trie-prefix-tree/) · 中等（Medium）

## 题目

**[Trie](https://baike.baidu.com/item/字典树/9825209?fr=aladdin)**（发音类似 "try"）或者说 **前缀树** 是一种树形数据结构，用于高效地存储和检索字符串数据集中的键。这一数据结构有相当多的应用情景，例如自动补全和拼写检查。

请你实现 Trie 类：

- `Trie()` 初始化前缀树对象。
- `void insert(String word)` 向前缀树中插入字符串 `word` 。
- `boolean search(String word)` 如果字符串 `word` 在前缀树中，返回 `true`（即，在检索之前已经插入）；否则，返回 `false` 。
- `boolean startsWith(String prefix)` 如果之前已经插入的字符串 `word` 的前缀之一为 `prefix` ，返回 `true` ；否则，返回 `false` 。

**示例：**

```text
输入
["Trie", "insert", "search", "search", "startsWith", "insert", "search"]
[[], ["apple"], ["apple"], ["app"], ["app"], ["app"], ["app"]]
输出
[null, null, true, false, true, null, true]

解释
Trie trie = new Trie();
trie.insert("apple");
trie.search("apple");   // 返回 True
trie.search("app");     // 返回 False
trie.startsWith("app"); // 返回 True
trie.insert("app");
trie.search("app");     // 返回 True
```

**提示：**

- `1 <= word.length, prefix.length <= 2000`
- `word` 和 `prefix` 仅由小写英文字母组成
- `insert`、`search` 和 `startsWith` 调用次数 **总计** 不超过 `3 * 10^4` 次

## 思路

前缀树（字典树）的每个节点是一个 Map（字符 → 子节点），外加一个 `isEnd` 标记是否是某个单词的结尾。插入和查找都沿着字符往下走；`startsWith` 只要能走完整条路径即可，不要求 `isEnd`，这正是「前缀」和「单词」的区别。

## 代码

```javascript
var Trie = function () {
  this.children = new Map();
  this.isEnd = false;
};

Trie.prototype.insert = function (word) {
  let node = this;
  for (const c of word) {
    if (!node.children.has(c)) node.children.set(c, new Trie());
    node = node.children.get(c);
  }
  node.isEnd = true;
};

// 沿着字符一路往下走，走不通返回 null
Trie.prototype.traverse = function (str) {
  let node = this;
  for (const c of str) {
    node = node.children.get(c);
    if (!node) return null;
  }
  return node;
};

Trie.prototype.search = function (word) {
  const node = this.traverse(word);
  return !!node && node.isEnd;
};

Trie.prototype.startsWith = function (prefix) {
  return !!this.traverse(prefix);
};
```

复杂度：插入/查询均为 O(L)（L 为单词长度），空间 O(总字符数)
