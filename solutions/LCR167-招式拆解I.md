# LCR167-招式拆解 I

[原题](https://leetcode.cn/problems/zui-chang-bu-han-zhong-fu-zi-fu-de-zi-zi-fu-chuan-lcof/) · 中等（Medium）

## 题目

某套连招动作记作序列 `arr`，其中 `arr[i]` 为第 `i` 个招式的名字。请返回 `arr` 中最多可以出连续不重复的多少个招式。

**示例 1：**

```text
输入：arr = "dbascDdad"
输出：6
解释：因为连续且最长的招式序列是 "dbascD" 或 "bascDd"，所以其长度为 6。
```

**示例 2：**

```text
输入：arr = "KKK"
输出：1
解释：因为无重复字符的最长子串是 "K"，所以其长度为 1。
```

**示例 3：**

```text
输入：arr = "pwwkew"
输出：3
解释：因为连续且最长的招式序列是 "wke"，所以其长度为 3。
请注意区分 子串 与 子序列 的概念：你的答案必须是 连续招式 的长度，也就是 子串。而 "pwke" 是一个非连续的 子序列，不是 子串。
```

**提示：**

- `0 <= arr.length <= 40000`
- `arr` 由英文字母、数字、符号和空格组成。

注意：本题与主站 3 题相同：<https://leetcode.cn/problems/longest-substring-without-repeating-characters/>

## 思路

同「无重复字符的最长子串」，滑动窗口 + 哈希记录每个字符最后出现的位置。遇到重复字符时，左边界跳到「上次出现位置 + 1」，但要注意不能往回退，所以取 `Math.max`。

## 代码

```javascript
var dismantlingAction = function (arr) {
  const last = new Map(); // 字符 -> 上次出现的下标
  let left = 0,
    best = 0;

  for (let i = 0; i < arr.length; i++) {
    const c = arr[i];
    if (last.has(c) && last.get(c) >= left) {
      left = last.get(c) + 1; // 左边界只能右移
    }
    last.set(c, i);
    best = Math.max(best, i - left + 1);
  }

  return best;
};
```

复杂度：时间 O(n)，空间 O(字符集大小)
