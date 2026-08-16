# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

走一遍复核清单，它自己追加出来的交叉核对却一张都没被处理，帮我修掉。

清单的规矩是：一次走查从「已鉴定、待复核」的影像开始；每复核到一张拍到重点保护物种（国家一级或二级）的影像，就要把本格与相邻网格里同一天同一小时、还没鉴定的影像一并调进来核对。调进来的那些也必须在这一轮里被走到。现在的表现（演示数据第 30 天，17 张影像，11 张待办、其中 6 张已鉴定）：

1. POST /api/worklist/walk 返回 started 6、follow_ups 4、reviewed 6；reviewed 应该是 10——起始 6 张加上追加的 4 张；
2. walked 数组只有 6 项 [S-0007..S-0012]，应该有 10 项，后面跟着 S-0013、S-0014、S-0015、S-0016；
3. left 是 5，应该是 1。只有 S-0017 该留下——它所在的小时里没有任何重点物种影像，谁也不会把它调进来；
4. 追加的四张影像 S-0013..S-0016 在库里仍然是「未复核」，note 也还是空的，本该被写上「邻格交叉核对」；
5. follow_ups 是 4，这个数是对的——交叉核对确实被找出来了，问题出在找出来之后；
6. 每条 walked 的 added_follow_ups 也对：S-0007、S-0009、S-0010、S-0011 各追加 1 张，S-0008 与 S-0012 各 0 张（这两张不是重点物种）；
7. 连着走第二遍：起始还是 0（已鉴定的都复核过了），剩余仍然是 5，永远清不掉；
8. 极端情形反而是对的：把 5 张未鉴定的影像都先鉴定掉，走查起始 11 张、复核 11 张、追加 0 张、剩余 0 张，完全正确；把全部影像的物种都清空，走查起始 0、复核 0、剩余 11，也对；
9. 我又往 C-02 上补了 6 张第 18 天 23 时、未鉴定的影像：走查报 started 6、follow_ups 10、reviewed 6、left 11；reviewed 应该是 16、left 应该是 1。追加得越多，漏掉的就越多；
10. GET /api/worklist 与 GET /api/report/worklist 都正常，11 张、涉及 5 个网格；GET /api/cells/G-01/neighbours 返回 [G-02, G-05, G-06]，相邻判断也没问题；
11. 命令行 shouhu walk 打出「复核 6 张，起始 6 张，追加交叉核对 4 张，剩余 5 张」，明细里没有那四行「邻格交叉核对」。

复现：调 worklist.Walk("护林员甲")，看 Reviewed 是 6 还是 10。

期望行为：
- 一轮走查要走到清单上的每一张影像，包括这一轮自己追加进去的交叉核对；
- 追加的影像要被标成已复核并写上「邻格交叉核对」；
- Reviewed 与 len(Walked) 要等于起始张数加追加张数；
- Left 只统计确实没人调进来的影像（本例只有 S-0017 一张）；
- 追加的张数（FollowUps）不能变；
- 同一张影像不许被走两遍，也不许因为互相追加而绕不出来；
- 追加规模变大（比如再补 6 张同小时未鉴定的影像）时同样成立；
- 两种极端情形（全部已鉴定 / 全部未鉴定）的现有行为不许变。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/shouhu-01
- 仓库地址：https://github.com/vance1028/shouhu-01.git
- parent SHA：4d1abd4359cc00cb29d7f2a87f2ce4ecd442e810

## 复现步骤

```bash
git clone -- https://github.com/vance1028/shouhu-01.git bug-repro
cd bug-repro
git checkout --detach 4d1abd4359cc00cb29d7f2a87f2ce4ecd442e810
go test ./internal/worklist/ -run TestWalkFollowUps -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/worklist/ -run TestWalkFollowUps -count=1 -v
=== RUN   TestWalkFollowUpsGoesThroughWhatItAdded
    followups_behavior_test.go:68: the walk went through 6 frame(s), want 10: the cross checks it put on the list have to be walked too
    followups_behavior_test.go:72: the walk logged 6 frame(s), want 10: [S-0007 S-0008 S-0009 S-0010 S-0011 S-0012]
    followups_behavior_test.go:80: the walk went through [S-0007 S-0008 S-0009 S-0010 S-0011 S-0012], want [S-0007 S-0008 S-0009 S-0010 S-0011 S-0012 S-0013 S-0014 S-0015 S-0016]
--- FAIL: TestWalkFollowUpsGoesThroughWhatItAdded (0.00s)
=== RUN   TestWalkFollowUpsLeavesOnlyWhatNothingCalledFor
    followups_behavior_test.go:95: 5 frame(s) left waiting, want 1
--- FAIL: TestWalkFollowUpsLeavesOnlyWhatNothingCalledFor (0.00s)
=== RUN   TestWalkFollowUpsMarksTheAddedFramesAsGoneThrough
    followups_behavior_test.go:121: S-0013 was added to the list but never gone through
    followups_behavior_test.go:124: S-0013 carries the note "", want 邻格交叉核对
    followups_behavior_test.go:121: S-0014 was added to the list but never gone through
    followups_behavior_test.go:124: S-0014 carries the note "", want 邻格交叉核对
    followups_behavior_test.go:121: S-0015 was added to the list but never gone through
    followups_behavior_test.go:124: S-0015 carries the note "", want 邻格交叉核对
    followups_behavior_test.go:121: S-0016 was added to the list but never gone through
    followups_behavior_test.go:124: S-0016 carries the note "", want 邻格交叉核对
--- FAIL: TestWalkFollowUpsMarksTheAddedFramesAsGoneThrough (0.00s)
=== RUN   TestWalkFollowUpsSaysWhichFrameCalledForWhat
    followups_behavior_test.go:149: S-0015 is not on the walk at all
    followups_behavior_test.go:149: S-0014 is not on the walk at all
    followups_behavior_test.go:149: S-0016 is not on the walk at all
    followups_behavior_test.go:149: S-0013 is not on the walk at all
--- FAIL: TestWalkFollowUpsSaysWhichFrameCalledForWhat (0.00s)
=== RUN   TestWalkFollowUpsOfASecondWalk
    followups_behavior_test.go:175: the second walk left 5 frame(s), want 1
--- FAIL: TestWalkFollowUpsOfASecondWalk (0.00s)
=== RUN   TestWalkFollowUpsWhenEveryFrameIsNamed
--- PASS: TestWalkFollowUpsWhenEveryFrameIsNamed (0.00s)
=== RUN   TestWalkFollowUpsWhenNothingIsNamed
--- PASS: TestWalkFollowUpsWhenNothingIsNamed (0.00s)
=== RUN   TestWalkFollowUpsOfALongRunOfAdditions
    followups_behavior_test.go:252: the walk went through 6 frame(s), want 16
    followups_behavior_test.go:255: 11 frame(s) left waiting, want 1
--- FAIL: TestWalkFollowUpsOfALongRunOfAdditions (0.00s)
=== RUN   TestWalkFollowUpsDoNotGoRoundInCircles
--- PASS: TestWalkFollowUpsDoNotGoRoundInCircles (0.00s)
=== RUN   TestWalkFollowUpsRefusals
--- PASS: TestWalkFollowUpsRefusals (0.00s)
=== RUN   TestWalkFollowUpsLeaveThePendingListAlone
--- PASS: TestWalkFollowUpsLeaveThePendingListAlone (0.00s)
FAIL
FAIL	shouhu/internal/worklist	0.004s
FAIL

```

stderr：

```text
warning: internal/worklist/followups_behavior_test.go has type 100755, expected 100644
warning: internal/worklist/followups_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/worklist/ -run TestWalkFollowUps -count=1 -v
=== RUN   TestWalkFollowUpsGoesThroughWhatItAdded
    followups_behavior_test.go:68: the walk went through 6 frame(s), want 10: the cross checks it put on the list have to be walked too
    followups_behavior_test.go:72: the walk logged 6 frame(s), want 10: [S-0007 S-0008 S-0009 S-0010 S-0011 S-0012]
    followups_behavior_test.go:80: the walk went through [S-0007 S-0008 S-0009 S-0010 S-0011 S-0012], want [S-0007 S-0008 S-0009 S-0010 S-0011 S-0012 S-0013 S-0014 S-0015 S-0016]
--- FAIL: TestWalkFollowUpsGoesThroughWhatItAdded (0.01s)
=== RUN   TestWalkFollowUpsLeavesOnlyWhatNothingCalledFor
    followups_behavior_test.go:95: 5 frame(s) left waiting, want 1
--- FAIL: TestWalkFollowUpsLeavesOnlyWhatNothingCalledFor (0.00s)
=== RUN   TestWalkFollowUpsMarksTheAddedFramesAsGoneThrough
    followups_behavior_test.go:121: S-0013 was added to the list but never gone through
    followups_behavior_test.go:124: S-0013 carries the note "", want 邻格交叉核对
    followups_behavior_test.go:121: S-0014 was added to the list but never gone through
    followups_behavior_test.go:124: S-0014 carries the note "", want 邻格交叉核对
    followups_behavior_test.go:121: S-0015 was added to the list but never gone through
    followups_behavior_test.go:124: S-0015 carries the note "", want 邻格交叉核对
    followups_behavior_test.go:121: S-0016 was added to the list but never gone through
    followups_behavior_test.go:124: S-0016 carries the note "", want 邻格交叉核对
--- FAIL: TestWalkFollowUpsMarksTheAddedFramesAsGoneThrough (0.00s)
=== RUN   TestWalkFollowUpsSaysWhichFrameCalledForWhat
    followups_behavior_test.go:149: S-0014 is not on the walk at all
    followups_behavior_test.go:149: S-0016 is not on the walk at all
    followups_behavior_test.go:149: S-0013 is not on the walk at all
    followups_behavior_test.go:149: S-0015 is not on the walk at all
--- FAIL: TestWalkFollowUpsSaysWhichFrameCalledForWhat (0.00s)
=== RUN   TestWalkFollowUpsOfASecondWalk
    followups_behavior_test.go:175: the second walk left 5 frame(s), want 1
--- FAIL: TestWalkFollowUpsOfASecondWalk (0.00s)
=== RUN   TestWalkFollowUpsWhenEveryFrameIsNamed
--- PASS: TestWalkFollowUpsWhenEveryFrameIsNamed (0.00s)
=== RUN   TestWalkFollowUpsWhenNothingIsNamed
--- PASS: TestWalkFollowUpsWhenNothingIsNamed (0.00s)
=== RUN   TestWalkFollowUpsOfALongRunOfAdditions
    followups_behavior_test.go:252: the walk went through 6 frame(s), want 16
    followups_behavior_test.go:255: 11 frame(s) left waiting, want 1
--- FAIL: TestWalkFollowUpsOfALongRunOfAdditions (0.00s)
=== RUN   TestWalkFollowUpsDoNotGoRoundInCircles
--- PASS: TestWalkFollowUpsDoNotGoRoundInCircles (0.00s)
=== RUN   TestWalkFollowUpsRefusals
--- PASS: TestWalkFollowUpsRefusals (0.00s)
=== RUN   TestWalkFollowUpsLeaveThePendingListAlone
--- PASS: TestWalkFollowUpsLeaveThePendingListAlone (0.00s)
FAIL
FAIL	shouhu/internal/worklist	0.102s
FAIL

```

stderr：

```text
warning: internal/worklist/followups_behavior_test.go has type 100755, expected 100644
warning: internal/worklist/followups_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/worklist/ -run TestWalkFollowUps -count=1 -v
2. 全量回归通过：go test ./... -count=1（本仓库全量可跑，未做范围收敛）
3. go build ./...、go vet ./... 与 go test ./... 均通过
4. 仓库自带的 Dockerfile 仍可 docker build --target runtime 成功并 docker run <image> overview 起来
5. 断言的是公开行为：走查 started 6 / follow_ups 4 / reviewed 10 / left 1、walked 逐项精确等于 [S-0007..S-0016]、S-0013..S-0016 在库里被标成已复核且 note 为「邻格交叉核对」、每条 walked 的 added_follow_ups 逐条对上、第二遍走查起始与复核均为 0 且 left 仍为 1、补进 6 张同小时未鉴定影像后 follow_ups 10 / reviewed 16 / left 1、全部已鉴定时 11/11/0/0、全都没鉴定时 0/0/0 且 left 11、同一张影像不被走两遍且库里的待办数与 Left 一致，以及无人签名时拒绝走查
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得靠「走查结束后再补一遍」或「递归调用 Walk」来掩盖：用例断言 walked 的顺序是起始 6 张后紧跟追加的 4 张，且同一张不得出现两次
8. 不得改动 internal/grid 的相邻网格判断来迁就：那部分是对的，用例已在 internal/grid 单独覆盖
