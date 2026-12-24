# Offline CSV Reconcile — Compare two CSVs by exact ID and amount / 对账小工坊

**Find differences without guessing IDs or silently summing duplicate rows.** Compare two UTF-8 CSVs using one or two exact key columns and amounts in the same currency/unit. Flag duplicates, invalid amounts and unmatched rows; export XLSX/JSON. Chinese UI, single local HTML file, no upload or installation. Source files are unchanged.

**Try the included fictional example** using the [HTML download](./index.html) (choose Download raw file). Load the sample, generate the report and inspect these expected, previously verified results:

| Scope | Result |
| --- | --- |
| Source records | 16 |
| Trusted pairs | 4 (1 equal, 3 different) |
| Trusted totals, left vs right | 113.33 vs 113.10 |
| Trusted difference, left minus right | 0.23 |

Only unique valid pairs contribute to those totals. Nonmatched and ambiguous records remain separate; this is not proof of payment or accounting completeness.

**Try in your browser:** Open the [index.html file page](./index.html), click **Download raw file** (the download-arrow button, not **Raw**), then open the saved HTML in a desktop browser, click 载入合成示例（替换当前两表）, then 生成核对报告（左减右）. Expected: 16 synthetic input rows, 4 trusted pairs, 1 equal and 3 different, totals 113.33 vs 113.10, difference 0.23. Export a complete JSON, eight-sheet static-text XLSX, or three-sheet service XLSX (Differences / Review / Scope). Duplicate keys, invalid amounts and unmatched rows are isolated, not silently summed or guessed. All reported workbook values are text, not formulas.

**中文：** 打开 [index.html 文件页](./index.html)，点击 **Download raw file（下载原始文件）**，保存后在桌面浏览器本地打开，载入合成示例，再生成核对。支持UTF-8 CSV的单/双复合键精确匹配，重复键整组隔离；只比较双方唯一、合法金额的记录。可信金额按整数分精确计算。输入须同币种、同口径；每表最多4 MiB、10000行、128列、250000单元格。不支持直接XLSX/PDF输入或部分付款、多对多结算。完整JSON含原始值和文件名，输出文件也可能有敏感数据，务必本地保存，未经许可不外传。XLSX遇到保真限制会拒绝导出，JSON仍可下载；不要把公式样文本粘贴到会自动执行公式的软件。刷新/关闭清除内存状态，已下载文件不会被自动删除。此工具不提供审计、税务或到账确认。

**Verification:** Actual inline JS regression 26/26 and service tests 15/15, executed in Node with DOM/event substitute; real Chrome on a private preview verified the built-in synthetic workflow and three-sheet XLSX/JSON download, which were checked against expected counts and exact amounts. Actual two-file custom local browser import, Windows file://, Excel/WPS GUI, mobile and real customer inputs are not validated.

## Starting from an XLSX file? / 从 XLSX 开始？

This browser tool accepts CSV only. For narrowly supported workbooks with actual stored text, the separate [XLSX Literal Bridge](https://github.com/21313314132131312/xlsx-literal-bridge#optional-take-the-synthetic-csvs-into-offline-csv-reconcile--联动对账) provides an offline Python CLI and a synthetic two-file walkthrough. Use its manifest to choose **key order** and amount columns; never open generated CSVs directly in Excel/WPS, since literal formula-like text is preserved. Its `row_map` links physical CSV starting lines to original worksheet rows. It refuses unsupported workbook structures; neither tool promises arbitrary Excel support or accounting accuracy.

The combined synthetic workflow was tested using the actual downloaded CLI and embedded JS in a Node DOM/event substitute: 13 records covered, two trusted pairs, trusted difference CNY 0.01, service workbook contained three sheets and zero formula cells. Actual custom two-file browser import and real customer trials remain unverified.
