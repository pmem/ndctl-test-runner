# NDCTL Test Runner

## Mainline Tag Results

All Unit Tests are run against Linus mainline release tags (vX.Y, vX.Y-rcN) using the [ndctl pending branch](https://github.com/pmem/ndctl/tree/pending). Each tag is tested once and may be rerun if needed. The table shows the latest result for each tag. Click pass/fail results to view logs and details (links are retained for 30 days).
- <span style="color:green">pass</span> = all tests passed (pass [N] means N tests were skipped)
- <span style="color:red">fail</span> = one or more failures occurred (test failure, build failure, or workflow/infrastructure failure); a trailing [#N] links its tracking issue, <span class="issue-status issue-open">●</span> open, <span class="issue-status issue-closed">✓</span> resolved

<div id="mainline-table-container" markdown="1">

| Kernel Tag | Date Tagged | Date Tested | Result |
|------------|-------------|-------------|--------|
| v7.4 | 2026-12-20 | 2026-12-21 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/50779478170) [3] |
| v7.4-rc7 | 2026-12-13 | 2026-12-14 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/49366513988) [3] |
| v7.4-rc6 | 2026-12-06 | 2026-12-07 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47826541559) [3] |
| v7.4-rc5 | 2026-11-29 | 2026-11-30 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/46427624655) [3] |
| v7.4-rc4 | 2026-11-22 | 2026-11-23 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45249257343) [3] |
| v7.4-rc4 | 2026-11-22 | 2026-11-23 | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45233268734) [#23](https://github.com/pmem/ndctl-test-runner/issues/23) <span class="issue-status issue-closed">✓</span> |
| v7.4-rc3 | 2026-11-15 | 2026-11-16 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/43853471811) [1] |
| v7.4-rc2 | 2026-11-08 | 2026-11-09 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42607967081) [1] |
| v7.4-rc1 | 2026-11-01 | 2026-11-02 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41518689514) |
| v7.3 | 2026-10-18 | 2026-10-19 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/39293746998) |
| v7.3-rc7 | 2026-10-11 | 2026-10-12 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38300227616) |
| v7.3-rc6 | 2026-10-04 | 2026-10-07 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/37362447677) |
| v7.3-rc5 | 2026-09-27 | 2026-09-28 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36463338794) |
| v7.3-rc4 | 2026-09-20 | 2026-09-21 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35625877970) |
| v7.3-rc3 | 2026-09-13 | 2026-09-14 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34868272996) |
| v7.3-rc2 | 2026-09-06 | 2026-09-07 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34140568336) |
| v7.3-rc1 | 2026-08-30 | 2026-09-01 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33536661621) |
| v7.2 | 2026-08-16 | 2026-08-17 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/32021959228) [1] |
| v7.2-rc7 | 2026-08-09 | 2026-08-10 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31383585563) [1] |
| v7.2-rc6 | 2026-08-02 | 2026-08-03 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30817529262) [1] |
| v7.2-rc5 | 2026-07-26 | 2026-07-27 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30269939594) [1] |
| v7.2-rc4 | 2026-07-19 | 2026-07-20 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29742204649) [1] |
| v7.2-rc3 | 2026-07-12 | 2026-07-13 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29250849094) [1] |
| v7.2-rc2 | 2026-07-05 | 2026-07-06 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28797344765) [1] |
| v7.2-rc1 | 2026-06-28 | 2026-06-29 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28379508764) |
| v7.1 | 2026-06-14 | 2026-06-15 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27573852969) |
| v7.1-rc7 | 2026-06-07 | 2026-06-08 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27144818896) |
| v7.1-rc6 | 2026-05-31 | 2026-06-01 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26767313370) |
| v7.1-rc5 | 2026-05-24 | 2026-05-25 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26403585961) |
| v7.1-rc4 | 2026-05-17 | 2026-05-18 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26038371655) |
| v7.1-rc3 | 2026-05-10 | 2026-05-11 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25672722173) |
| v7.1-rc2 | 2026-05-03 | 2026-05-04 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25317995626) |
| v7.1-rc1 | 2026-04-26 | 2026-04-28 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25082127859) |
| v7.0 | 2026-04-12 | 2026-04-28 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25082119712) [2] |

<div class="pagination-controls" style="margin: 20px 0; text-align: center; display: flex; justify-content: center; align-items: center;">
  <button class="prev-btn" style="padding: 5px 10px; margin: 0 5px; cursor: pointer; font-size: 0.85em;">← prev</button>
  <span class="page-info" style="margin: 0 10px; font-size: 0.9em;"></span>
  <button class="next-btn" style="padding: 5px 10px; margin: 0 5px; cursor: pointer; font-size: 0.85em;">next →</button>
</div>

</div>

## Daily Branch Results

Daily automated test runs against active development branches using the [ndctl pending branch](https://github.com/pmem/ndctl/tree/pending). Click pass/fail results to view logs and details (links are retained for 30 days).
- <span style="color:green">pass</span> = all tests passed (pass [N] means N tests were skipped)
- <span style="color:red">fail</span> = one or more failures occurred (test failure, build failure, or workflow/infrastructure failure); a trailing [#N] links its tracking issue, <span class="issue-status issue-open">●</span> open, <span class="issue-status issue-closed">✓</span> resolved
- `—` = testing skipped, both kernel and ndctl branches unchanged since last successful run

<style>
/* Shrink each table container to its table so the pagination controls
   center under the table rather than across the page. */
#mainline-table-container,
#results-table-container {
  width: fit-content;
  max-width: 100%;
}
#results-table-container table td:first-child {
  white-space: nowrap;
}
/* Open/closed marker trailing an issue link inside a fail cell. */
.issue-status { font-weight: 600; }
.issue-open { color: #cf222e; }    /* red: issue still open */
.issue-closed { color: #1a7f37; }  /* green: issue resolved */
</style>

<div id="results-table-container" markdown="1">

| **Date (UTC)** | [cxl/next](https://git.kernel.org/pub/scm/linux/kernel/git/cxl/cxl.git/log/?h=next) | [cxl/fixes](https://git.kernel.org/pub/scm/linux/kernel/git/cxl/cxl.git/log/?h=fixes) | [nvdimm/next](https://git.kernel.org/pub/scm/linux/kernel/git/nvdimm/nvdimm.git/log/?h=for-next) | [nvdimm/fixes](https://git.kernel.org/pub/scm/linux/kernel/git/nvdimm/nvdimm.git/log/?h=fixes) | [linux-next](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/log/?h=master) |
|----------|:--------------------:|:----------------------:|:-------------------------------------:|:------------------------------------:|:-----------------------------------:|
| **Test Scope** | cxl | cxl | nvdimm/dax | nvdimm/dax | cxl/nvdimm/dax |
|----------|:--------------------:|:----------------------:|:-------------------------------------:|:------------------------------------:|:-----------------------------------:|
| 2027-01-02 | — | — | — | — | — |
| 2027-01-01 | — | — | — | — | — |
| 2026-12-31 | — | — | — | — | — |
| 2026-12-30 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/52691450036) |
| 2026-12-29 | — | — | — | — | — |
| 2026-12-28 | — | — | — | — | — |
| 2026-12-27 | — | — | — | — | — |
| 2026-12-26 | — | — | — | — | — |
| 2026-12-25 | — | — | — | — | — |
| 2026-12-24 | — | — | — | — | — |
| 2026-12-23 | — | — | — | — | — |
| 2026-12-22 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/50991579281) |
| 2026-12-21 | — | — | — | — | — |
| 2026-12-20 | — | — | — | — | — |
| 2026-12-19 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/50446099973) |
| 2026-12-18 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/50229623355) |
| 2026-12-17 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/49985494617) |
| 2026-12-16 | — | — | — | — | — |
| 2026-12-16 | — | — | — | — | — |
| 2026-12-15 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/49627656528) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/49626659554) [3] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/49627518148) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/49626665129) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/49627287770) |
| 2026-12-14 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/49302393856) | — | — | — | — |
| 2026-12-13 | — | — | — | — | — |
| 2026-12-12 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48986995806) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48986600459) [3] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48986932829) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48986630777) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48986863297) |
| 2026-12-11 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48807798096) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48806828072) [3] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48807649971) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48806868704) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48807504874) |
| 2026-12-10 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48566580598) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48566193878) |
| 2026-12-09 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48288326863) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48287938082) |
| 2026-12-08 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48043935824) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/48043548285) |
| 2026-12-07 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47775471926) |
| 2026-12-06 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47622475548) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47622377580) | — | — |
| 2026-12-05 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47494707229) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47494042713) [3] | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47461516639) [#24](https://github.com/pmem/ndctl-test-runner/issues/24) <span class="issue-status issue-closed">✓</span> | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47494072108) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47494462318) |
| 2026-12-04 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47239860036) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47239479501) [3] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47239842739) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47239435551) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47239709359) |
| 2026-12-03 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47166846050) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47166908763) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/47176762582) |
| 2026-12-03 | — | — | — | — | — |
| 2026-12-02 | — | — | — | — | — |
| 2026-11-30 | — | — | — | — | — |
| 2026-11-29 | — | — | — | — | — |
| 2026-11-28 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/46122001826) |
| 2026-11-27 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45963900878) |
| 2026-11-26 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45780058391) |
| 2026-11-25 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45575166869) |
| 2026-11-24 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45368207283) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45367554478) [3] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45368174923) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45367490225) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/45367908028) |
| 2026-11-23 | — | — | — | — | — |
| 2026-11-22 | — | — | — | — | — |
| 2026-11-21 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44877853812) |
| 2026-11-20 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44692240155) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44691568925) [3] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44692153116) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44691546012) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44691929838) |
| 2026-11-19 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44478233464) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44478059109) |
| 2026-11-19 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44478233464) | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44478059109) [#22](https://github.com/pmem/ndctl-test-runner/issues/22) <span class="issue-status issue-closed">✓</span> |
| 2026-11-18 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44257608074) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44256562923) [2] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44257486979) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44256567884) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44257285142) |
| 2026-11-17 | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44040884257) [1] | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/44041342455) |
| 2026-11-16 | — | — | — | — | — |
| 2026-11-15 | — | — | — | — | — |
| 2026-11-14 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/43564838597) |
| 2026-11-13 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/43379019553) |
| 2026-11-12 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/43172374582) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/43172273135) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/43171912893) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/43172242612) |
| 2026-11-11 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42969645691) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42969569617) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42968929963) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42969279841) |
| 2026-11-10 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42773286864) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42773088268) |
| 2026-11-09 | — | — | — | — | — |
| 2026-11-08 | — | — | — | — | — |
| 2026-11-07 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42344457515) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42344090321) [1] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42344470470) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42344088103) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42344351617) |
| 2026-11-06 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42174979464) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42173898297) [1] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42174903867) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42173927630) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/42174669462) |
| 2026-11-05 | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41980564201) [1] | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41980579572) [2] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41981177831) |
| 2026-11-04 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41822422775) [1] |
| 2026-11-03 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41612950946) [1] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41612430534) [1] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41621581383) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41621632084) [2] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41627306980) [1] |
| 2026-11-02 | — | — | — | — | — |
| 2026-11-01 | — | — | — | — | — |
| 2026-10-31 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41190837676) |
| 2026-10-30 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/41041071519) |
| 2026-10-29 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/40857679852) |
| 2026-10-28 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/40668987289) |
| 2026-10-27 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/40480255097) |
| 2026-10-26 | — | — | — | — | — |
| 2026-10-25 | — | — | — | — | — |
| 2026-10-24 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/40073957957) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/40073779504) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/40076417587) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/40076442196) [2] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/40077952392) |
| 2026-10-23 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/39927618921) |
| 2026-10-22 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/39751548124) |
| 2026-10-21 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/39572772708) |
| 2026-10-20 | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/39393190239) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/39396706098) |
| 2026-10-19 | — | — | — | — | — |
| 2026-10-18 | — | — | — | — | — |
| 2026-10-17 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/39015948131) |
| 2026-10-16 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38866325741) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38871193691) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38874262373) |
| 2026-10-15 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38706880768) |
| 2026-10-14 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38530426956) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38539505146) |
| 2026-10-13 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38388562587) |
| 2026-10-12 | — | — | — | — | — |
| 2026-10-11 | — | — | — | — | — |
| 2026-10-10 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38038505427) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/38043884486) |
| 2026-10-09 | — | — | — | — | — |
| 2026-10-08 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/37766855872) |
| 2026-10-07 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/37608477952) |
| 2026-10-06 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/37452219238) |
| 2026-10-05 | — | — | — | — | — |
| 2026-10-04 | — | — | — | — | — |
| 2026-10-03 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/37113080374) |
| 2026-10-02 | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36990909898) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36993394091) |
| 2026-10-01 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36849400983) |
| 2026-09-30 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36691183575) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36699777575) |
| 2026-09-29 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36544126489) | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36553789274) [#21](https://github.com/pmem/ndctl-test-runner/issues/21) <span class="issue-status issue-closed">✓</span> |
| 2026-09-28 | — | — | — | — | — |
| 2026-09-27 | — | — | — | — | — |
| 2026-09-26 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36230991230) |
| 2026-09-25 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/36116608887) |
| 2026-09-24 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35977237863) |
| 2026-09-23 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35839463628) |
| 2026-09-22 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35701257377) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35706907714) |
| 2026-09-21 | — | — | — | — | — |
| 2026-09-20 | — | — | — | — | — |
| 2026-09-19 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35429192491) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35431639681) |
| 2026-09-18 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35319495654) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35324767954) |
| 2026-09-17 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35196237663) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35202355837) |
| 2026-09-16 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35070106210) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/35076114597) |
| 2026-09-15 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34943797260) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34949977893) |
| 2026-09-14 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34827050793) [#20](https://github.com/pmem/ndctl-test-runner/issues/20) <span class="issue-status issue-closed">✓</span> |
| 2026-09-13 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34747982180) [#19](https://github.com/pmem/ndctl-test-runner/issues/19) <span class="issue-status issue-closed">✓</span> |
| 2026-09-12 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34680116400) | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34682522433) [#18](https://github.com/pmem/ndctl-test-runner/issues/18) <span class="issue-status issue-closed">✓</span> |
| 2026-09-11 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34578645885) [#17](https://github.com/pmem/ndctl-test-runner/issues/17) <span class="issue-status issue-closed">✓</span> |
| 2026-09-10 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34455095950) [#16](https://github.com/pmem/ndctl-test-runner/issues/16) <span class="issue-status issue-closed">✓</span> |
| 2026-09-09 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34328894339) [#15](https://github.com/pmem/ndctl-test-runner/issues/15) <span class="issue-status issue-closed">✓</span> |
| 2026-09-08 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34204012377) [#14](https://github.com/pmem/ndctl-test-runner/issues/14) <span class="issue-status issue-closed">✓</span> |
| 2026-09-07 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34101739264) [#13](https://github.com/pmem/ndctl-test-runner/issues/13) <span class="issue-status issue-closed">✓</span> |
| 2026-09-06 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/34021011696) [#12](https://github.com/pmem/ndctl-test-runner/issues/12) <span class="issue-status issue-closed">✓</span> |
| 2026-09-05 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33951249654) | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33953723242) [#11](https://github.com/pmem/ndctl-test-runner/issues/11) <span class="issue-status issue-closed">✓</span> |
| 2026-09-04 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33847992420) | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33852479407) [#10](https://github.com/pmem/ndctl-test-runner/issues/10) <span class="issue-status issue-closed">✓</span> |
| 2026-09-03 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33732637821) [#9](https://github.com/pmem/ndctl-test-runner/issues/9) <span class="issue-status issue-closed">✓</span> |
| 2026-09-02 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33602154753) | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33607185843) [#8](https://github.com/pmem/ndctl-test-runner/issues/8) <span class="issue-status issue-closed">✓</span> |
| 2026-09-01 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33484190192) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33484093792) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33487604405) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33487633211) | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33489545272) [#7](https://github.com/pmem/ndctl-test-runner/issues/7) <span class="issue-status issue-closed">✓</span> |
| 2026-08-31 | — | — | — | — | — |
| 2026-08-30 | — | — | — | — | — |
| 2026-08-29 | — | — | — | — | — |
| 2026-08-28 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33186411635) |
| 2026-08-27 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/33084274374) |
| 2026-08-26 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/32930194454) |
| 2026-08-25 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/32808847081) |
| 2026-08-24 | — | — | — | — | — |
| 2026-08-23 | — | — | — | — | — |
| 2026-08-22 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/32551335031) |
| 2026-08-21 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/32446840755) |
| 2026-08-20 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/32331612929) |
| 2026-08-19 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/32215522027) |
| 2026-08-18 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/32098811913) |
| 2026-08-17 | — | — | — | — | — |
| 2026-08-16 | — | — | — | — | — |
| 2026-08-15 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31863981342) |
| 2026-08-14 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31772703417) |
| 2026-08-13 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31670162092) |
| 2026-08-12 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31566160927) |
| 2026-08-11 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31459978542) |
| 2026-08-10 | — | — | — | — | — |
| 2026-08-09 | — | — | — | — | — |
| 2026-08-08 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31240065727) |
| 2026-08-07 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31147777654) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31150509176) |
| 2026-08-06 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31074207108) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/31076846775) |
| 2026-08-05 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30980745532) |
| 2026-08-04 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30880680518) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30883439162) |
| 2026-08-03 | — | — | — | — | — |
| 2026-08-02 | — | — | — | — | — |
| 2026-08-01 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30687457940) |
| 2026-07-31 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30607720484) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30607695654) [1] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30609308326) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30609313380) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30610008327) |
| 2026-07-30 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30518916137) |
| 2026-07-29 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30427882660) |
| 2026-07-28 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30334191828) |
| 2026-07-27 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30244108033) |
| 2026-07-26 | — | — | — | — | — |
| 2026-07-25 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/30145726271) | — | — | — | — |
| 2026-07-24 | — | — | — | — | — |
| 2026-07-23 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29982577835) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29982534124) [1] | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29984098811) [#5](https://github.com/pmem/ndctl-test-runner/issues/5) <span class="issue-status issue-closed">✓</span> | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29984101349) | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29984760381) [#6](https://github.com/pmem/ndctl-test-runner/issues/6) <span class="issue-status issue-closed">✓</span> |
| 2026-07-22 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29893941182) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29893923480) [1] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29895497563) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29895502194) | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29896311408) [#4](https://github.com/pmem/ndctl-test-runner/issues/4) <span class="issue-status issue-closed">✓</span> |
| 2026-07-21 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29806645313) |
| 2026-07-20 | — | — | — | — | — |
| 2026-07-19 | — | — | — | — | — |
| 2026-07-18 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29633036804) |
| 2026-07-17 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29559107313) |
| 2026-07-16 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29475769112) |
| 2026-07-15 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29390783417) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29391996749) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29393066263) |
| 2026-07-14 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29310057171) |
| 2026-07-13 | — | — | — | — | — |
| 2026-07-12 | — | — | — | — | — |
| 2026-07-11 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29142206208) |
| 2026-07-10 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29076513361) |
| 2026-07-09 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/29001471992) |
| 2026-07-08 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28921970923) |
| 2026-07-07 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28846216787) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28849053973) |
| 2026-07-06 | — | — | — | — | — |
| 2026-07-05 | — | — | — | — | — |
| 2026-07-04 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28697941040) |
| 2026-07-03 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28643783443) |
| 2026-07-02 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28571510815) |
| 2026-07-01 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28499051900) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28498993831) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28500528013) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28500527462) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28502658828) |
| 2026-06-30 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28425202239) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28425159745) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28426394727) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28426406992) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28428319035) |
| 2026-06-29 | — | — | — | — | — |
| 2026-06-28 | — | — | — | — | — |
| 2026-06-27 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28281549308) |
| 2026-06-26 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28224333608) |
| 2026-06-25 | — | — | — | — | — |
| 2026-06-24 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28082527359) |
| 2026-06-23 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/28010093488) |
| 2026-06-22 | — | — | — | — | — |
| 2026-06-21 | — | — | — | — | — |
| 2026-06-20 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27864520263) |
| 2026-06-19 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27815885324) |
| 2026-06-18 | — | — | — | — | — |
| 2026-06-17 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27677266901) |
| 2026-06-16 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27607107655) |
| 2026-06-15 | — | — | — | — | — |
| 2026-06-14 | — | — | — | — | — |
| 2026-06-13 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27459194897) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27460550241) |
| 2026-06-12 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27403501332) |
| 2026-06-11 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27330195504) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27333929613) |
| 2026-06-10 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27258400633) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27261843802) |
| 2026-06-09 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27191093219) |
| 2026-06-08 | — | — | — | — | — |
| 2026-06-07 | — | — | — | — | — |
| 2026-06-06 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27055315036) |
| 2026-06-05 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26999954182) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/27002895626) |
| 2026-06-04 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26939366068) |
| 2026-06-03 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26869694859) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26869637052) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26872870554) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26872881945) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26873780836) |
| 2026-06-02 | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26806753932) | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26807399522) |
| 2026-06-01 | — | — | — | — | — |
| 2026-05-31 | — | — | — | — | — |
| 2026-05-30 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26676264768) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26677074034) |
| 2026-05-29 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26622175533) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26624886318) |
| 2026-05-28 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26561728079) |
| 2026-05-27 | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26495278088) | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26498373027) |
| 2026-05-25 | — | — | — | — | — |
| 2026-05-24 | — | — | — | — | — |
| 2026-05-23 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26325734734) |
| 2026-05-22 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26272210334) | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26274726335) |
| 2026-05-21 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26212404930) |
| 2026-05-20 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26145540758) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26145530130) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26146580460) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26146583556) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26148225653) |
| 2026-05-19 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/26083062048) |
| 2026-05-18 | — | — | — | — | — |
| 2026-05-17 | — | — | — | — | — |
| 2026-05-16 | — | — | — | — | — |
| 2026-05-15 | — | — | — | — | — |
| 2026-05-14 | — | — | — | — | — |
| 2026-05-13 | — | — | — | — | — |
| 2026-05-12 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25716061910) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25716046263) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25717207199) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25717215091) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25717601830) |
| 2026-05-11 | — | — | — | — | — |
| 2026-05-10 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25621805550) |
| 2026-05-09 | — | — | — | — | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25593714112) [#3](https://github.com/pmem/ndctl-test-runner/issues/3) <span class="issue-status issue-closed">✓</span> |
| 2026-05-08 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25539331276) |
| 2026-05-07 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25479736528) |
| 2026-05-06 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25419834190) |
| 2026-05-05 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25356936167) |
| 2026-05-04 | — | — | — | — | — |
| 2026-05-03 | — | — | — | — | — |
| 2026-05-02 | — | — | — | — | — |
| 2026-05-01 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25202347015) |
| 2026-04-30 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25147575656) |
| 2026-04-29 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25091032041) |
| 2026-04-28 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/25034144009) |
| 2026-04-27 | — | — | — | — | — |
| 2026-04-26 | — | — | — | — | — |
| 2026-04-25 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24921958625) |
| 2026-04-24 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24871982445) |
| 2026-04-23 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24816367663) |
| 2026-04-22 | — | — | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24759704519) |
| 2026-04-21 | — | — | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24703524511) | — | — |
| 2026-04-21 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24700726311) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24700728870) [2] | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24700730266) [#2](https://github.com/pmem/ndctl-test-runner/issues/2) <span class="issue-status issue-closed">✓</span> | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24700731725) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24700733076) |
| 2026-04-20 | — | — | — | — | — |
| 2026-04-19 | — | — | — | — | — |
| 2026-04-18 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24597877527) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24598073311) [2] | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24598121074) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24598096412) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24598099329) |
| 2026-04-16 | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24497568304) | [<span style="color:red">fail</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24527494181) [#1](https://github.com/pmem/ndctl-test-runner/issues/1) <span class="issue-status issue-closed">✓</span> | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24497288926) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24498382832) | [<span style="color:green">pass</span>](https://github.com/pmem/ndctl-test-runner/actions/runs/24498495818) |

<div class="pagination-controls" style="margin: 20px 0; text-align: center; display: flex; justify-content: center; align-items: center;">
  <button class="prev-btn" style="padding: 5px 10px; margin: 0 5px; cursor: pointer; font-size: 0.85em;">← prev</button>
  <span class="page-info" style="margin: 0 10px; font-size: 0.9em;"></span>
  <button class="next-btn" style="padding: 5px 10px; margin: 0 5px; cursor: pointer; font-size: 0.85em;">next →</button>
</div>

</div>

<script>
// Client-side pagination. Each container holds a markdown table plus a
// .pagination-controls block; controls hide when one page is enough.
(function() {
  function paginate(containerId, rowsPerPage, headerRows) {
    const container = document.getElementById(containerId);
    if (!container) return;
    const table = container.querySelector('table');
    const controls = container.querySelector('.pagination-controls');
    if (!table || !controls) return;

    // Get all rows from table (not just tbody); markdown |---| separators
    // are not rendered as rows.
    const allRows = Array.from(table.querySelectorAll('tr')).slice(headerRows);
    const totalPages = Math.ceil(allRows.length / rowsPerPage);
    const prevBtn = controls.querySelector('.prev-btn');
    const nextBtn = controls.querySelector('.next-btn');
    const pageInfo = controls.querySelector('.page-info');
    let currentPage = 1;

    if (totalPages <= 1) {
      controls.style.display = 'none';
      return;
    }

    function showPage(page) {
      const start = (page - 1) * rowsPerPage;
      const end = start + rowsPerPage;
      allRows.forEach((row, index) => {
        row.style.display = (index >= start && index < end) ? '' : 'none';
      });
      prevBtn.disabled = page === 1;
      nextBtn.disabled = page === totalPages;
      pageInfo.textContent = `Page ${page} of ${totalPages}`;
    }

    prevBtn.addEventListener('click', () => {
      if (currentPage > 1) showPage(--currentPage);
    });
    nextBtn.addEventListener('click', () => {
      if (currentPage < totalPages) showPage(++currentPage);
    });
    showPage(1);
  }

  function init() {
    paginate('mainline-table-container', 10, 1);  // Kernel Tag header <tr>
    paginate('results-table-container', 20, 2);   // Date header + Test Scope <tr>
  }

  // Run after page loads
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
</script>

<script>
// Live open/closed status for the issue marker trailing a fail cell.
// The committed markdown carries the last-known status as a glyph span
// (<span class="issue-status issue-open">●</span> / issue-closed ✓), refreshed
// daily by the nightly-results workflow. This layer only re-checks markers still
// showing "open" so a freshly-closed issue flips right away, without waiting for
// the next daily run. Closed markers are never re-queried, and answers are cached
// in localStorage (~10 min) to stay well under GitHub's unauthenticated rate limit
// (60 req/hr/IP). Degrades gracefully: if JS is off or the API is unreachable, the
// committed glyph is shown as-is.
(function() {
  const REPO = 'pmem/ndctl-test-runner';
  const TTL_MS = 10 * 60 * 1000;  // cache lifetime
  const ISSUE_RE = new RegExp('/' + REPO.replace('/', '\\/') + '/issues/(\\d+)$');
  const CLOSED_GLYPH = '✓';  // ✓

  function cacheGet(n) {
    try {
      const raw = localStorage.getItem('issue-state-' + n);
      if (!raw) return null;
      const { state, ts } = JSON.parse(raw);
      return (Date.now() - ts < TTL_MS) ? state : null;
    } catch (e) { return null; }
  }
  function cacheSet(n, state) {
    try {
      localStorage.setItem('issue-state-' + n, JSON.stringify({ state, ts: Date.now() }));
    } catch (e) { /* ignore quota/availability errors */ }
  }

  // Flip a single marker span to closed. Touches only this element, so markers
  // in other cells (or the same row) are never disturbed.
  function markClosed(span) {
    span.classList.remove('issue-open');
    span.classList.add('issue-closed');
    span.textContent = CLOSED_GLYPH;
  }

  async function refresh(n, span) {
    const cached = cacheGet(n);
    if (cached) { if (cached === 'closed') markClosed(span); return; }
    try {
      const resp = await fetch(
        'https://api.github.com/repos/' + REPO + '/issues/' + n,
        { headers: { 'Accept': 'application/vnd.github+json' } }
      );
      if (!resp.ok) return;  // rate-limited or missing: keep committed glyph
      const data = await resp.json();
      if (data && data.state) {
        cacheSet(n, data.state);
        if (data.state === 'closed') markClosed(span);
      }
    } catch (e) { /* offline etc: keep committed glyph */ }
  }

  function init() {
    // Only re-check markers the committed file still shows as open.
    const spans = Array.from(document.querySelectorAll('span.issue-status.issue-open'));
    spans.forEach(span => {
      const cell = span.closest('td');
      if (!cell) return;
      const anchor = Array.from(cell.querySelectorAll('a'))
        .find(a => ISSUE_RE.test(a.getAttribute('href') || ''));
      if (!anchor) return;
      const n = anchor.getAttribute('href').match(ISSUE_RE)[1];
      refresh(n, span);
    });
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
</script>
