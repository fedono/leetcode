# LCR178-训练计划 VI

[原题](https://leetcode.cn/problems/shu-zu-zhong-shu-zi-chu-xian-de-ci-shu-ii-lcof/) · 中等（Medium）

## 题目

教学过程中，教练示范一次，学员跟做三次。该过程被混乱剪辑后，记录于数组 `actions`，其中 `actions[i]` 表示做出该动作的人员编号。请返回教练的编号。

**示例 1：**

```text
输入：actions = [5, 7, 5, 5]
输出：7
```

**示例 2：**

```text
输入：actions = [12, 1, 6, 12, 6, 12, 6]
输出：1
```

**提示：**

- `1 <= actions.length <= 10000`
- `1 <= actions[i] < 2^31`

## 思路

和「只出现一次的数字 II」完全一样：除一个数外，其他数都出现 3 次。按位统计 1 的个数并模 3，剩下的位就是答案。

## 代码

```javascript
var trainingPlan = function (actions) {
  let res = 0;

  for (let i = 0; i < 32; i++) {
    let count = 0;
    for (const num of actions) {
      if ((num >> i) & 1) count++;
    }
    if (count % 3) res |= 1 << i;
  }

  return res | 0;
};
```

复杂度：时间 O(32n)，空间 O(1)
