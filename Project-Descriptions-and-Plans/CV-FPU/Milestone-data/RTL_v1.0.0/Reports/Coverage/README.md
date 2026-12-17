<!--
Copyright 2026, Eclipse Foundation
SPDX-License-Identifier: Apache-2.0 WITH SHL-2.1
-->

# CV-FPU v1.0.0 — coverage reports

This folder holds the Questa coverage reports of the v1.0.0 regression
(`simu/fpu_reg_list`). There are two reports. Each folder holds the
text report and an `html/` subfolder with the HTML report:

| Folder | Content | Text report | Source UCDB |
| --- | --- | --- | --- |
| [`code_cov/`](code_cov/) | Code coverage of the DUT `/top/dut` (`fpu_wrap`, `fpnew_top` and the vendored divider) and the RTL instances below it: statement, branch, condition, expression and FSM, after waivers. Excluded items are shown with their `exclude.do` comment. | [`code_cov_report.txt`](code_cov/code_cov_report.txt) | `merged_excluded.ucdb` (post-waiver) |
| [`funct_cov/`](funct_cov/) | Functional coverage: covergroups and cover directives, plus assertion failure and pass counts. | [`funct_cov_report.txt`](funct_cov/funct_cov_report.txt) | `merged.ucdb` |

The code coverage text report, and the numbers below, cover only the RTL of
`/top/dut` and below. The HTML report shows the whole `/top/dut` hierarchy for
easier navigation, so it also includes the checker modules that the testbench
binds into the DUT (instances ending in `_sva`), and its totals count them.

## Viewing

To view an HTML report, clone or download this repository and open `code_cov/html/index.html` or
`funct_cov/html/index.html` in a web browser. The text reports hold the same data
and can be read or searched directly.

## Results

**Code coverage**, `/top/dut`:

| Metric | Covered | Excluded (Questa) | Coverage |
| --- | ---: | ---: | ---: |
| Statement | 5253 | 110 | 100.00% |
| Branch | 3146 | 201 | 100.00% |
| Condition | 158 | 7 | 100.00% |
| Expression | 2047 | 114 | 100.00% |
| FSM state | 8 | 1 | 100.00% |
| FSM transition | 13 | 3 | 100.00% |

**Functional coverage**:

| Item | Total | Hit | Coverage |
| --- | ---: | ---: | ---: |
| Covergroups (17) — bins | 8480 | 8480 | 100.00% |
| Cover directives | 66 | 66 | 100.00% |

## Generating the reports

From `simu/` of cvfpu-uvm, after the regression, the merge of the per-test
coverage databases into `merged.ucdb`, and the waivers applied to give
`merged_excluded.ucdb`
([`../../Waivers/README.md`](../../Waivers/README.md)), the reports are
generated with Questa's `vcover report`.

`-instance=/top/dut.` (with the trailing `.`) reports `/top/dut` and its whole
subtree, including the bound `*_sva` checker modules. The HTML report uses it.
`vcover report` cannot leave part of a hierarchy out of a report, so the text
report and the summaries take one `-instance=` option per RTL instance of
`/top/dut`. The list is built from a report of the whole hierarchy, without the
`*_sva` instances (77 of 86 instances):

```
# RTL instances of /top/dut, without the bound checker modules
vcover report -code bcefs -instance=/top/dut. -output dut_all.txt regression/coverage/merged_excluded.ucdb
DUT_INST=$(grep '^=== Instance: ' dut_all.txt | sed 's/^=== Instance: /-instance=/' | grep -v '_sva$')

# HTML
vcover report -html -code bcefs -instance=/top/dut. -details -annotate -precision 2 -showexcluded \
    -output reports/code_cov/html regression/coverage/merged_excluded.ucdb
vcover report -html -annotate -details -precision 2 -assert -cvg -directive \
    -output reports/funct_cov/html regression/coverage/merged.ucdb

# Text
vcover report -code bcefs $DUT_INST -details -precision 2 -showexcluded \
    -output reports/code_cov/code_cov_report.txt regression/coverage/merged_excluded.ucdb
vcover report -detail -option -assert -cvg -directive \
    -output reports/funct_cov/funct_cov_report.txt regression/coverage/merged.ucdb

# Per-instance summaries, summed for the README tables (pre- and post-waiver)
vcover report -code bcesf $DUT_INST -output summary_pre.txt regression/coverage/merged.ucdb
vcover report -code bcesf $DUT_INST -output summary_post.txt regression/coverage/merged_excluded.ucdb
```

Tool: Questa Sim-64 2025.3_2.
