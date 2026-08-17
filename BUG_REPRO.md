# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

当 subsidy_unit 为 EUR/MWh 时，2 GWh 容量、25 EUR/MWh 的补贴被计算为 50,000,000 EUR，而正确总额应为 50,000 EUR，后续成本与 NPV 均被放大。请修复该单位换算，其他补贴单位行为保持不变。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/go-annot-260817-b15-52ed361b-08
- 仓库地址：https://github.com/zhanglei10281852-gif/go-annot-260817-b15-52ed361b-08.git
- parent SHA：999f9c88f7ad1263892db7c09a2f47cc88d87b3a

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/go-annot-260817-b15-52ed361b-08.git bug-repro
cd bug-repro
git checkout --detach 999f9c88f7ad1263892db7c09a2f47cc88d87b3a
go test -timeout=120s -count=1 ./internal/clean -run "^TestCleanSubsidyEURMWhConversion$"
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test -timeout=120s -count=1 ./internal/clean -run "^TestCleanSubsidyEURMWhConversion$"
--- FAIL: TestCleanSubsidyEURMWhConversion (0.00s)
    clean_test.go:60: subsidy total = 5e+07, want 50000
FAIL
FAIL	eurobatt/internal/clean	0.003s
FAIL

```

stderr：

```text
warning: internal/clean/clean_test.go has type 100755, expected 100644
warning: internal/clean/clean_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test -timeout=120s -count=1 ./internal/clean -run "^TestCleanSubsidyEURMWhConversion$"
--- FAIL: TestCleanSubsidyEURMWhConversion (0.01s)
    clean_test.go:60: subsidy total = 5e+07, want 50000
FAIL
FAIL	eurobatt/internal/clean	0.174s
FAIL

```

stderr：

```text
warning: internal/clean/clean_test.go has type 100755, expected 100644
warning: internal/clean/clean_test.go has type 100755, expected 100644

```

## 通过条件

EUR/MWh 补贴应按 1 GWh 等于 1000 MWh 换算为总额，示例结果为 50,000 EUR；其他单位测试保持通过，gold 全量测试通过。
