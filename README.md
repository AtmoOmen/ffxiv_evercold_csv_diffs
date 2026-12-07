# CSV 版本差分

`csv/` 使用统一表名保存 CSV，编码为 UTF-8 无 BOM，换行符为 LF。

- 首个提交：7.59 基线，仅保留与8.0共有的165张表。
- 第二个提交：8.0数据，共166张表，包括1张新增表。
- 7.59独有的表不进入提交，避免产生无关的删除差分。
- 两个原始导出目录保留且已忽略，不修改原始文件。
- 两版导出的列标题不同，结构及标题变化也会出现在差分中。

查看版本改动汇总：`git diff HEAD~1 HEAD --stat`

查看单表版本差分：`git diff HEAD~1 HEAD -- csv/Action.csv`

导出版本补丁：`git diff HEAD~1 HEAD --binary --output=changes-7.59-to-8.0.patch`

查看后续未提交修改：`git diff`
