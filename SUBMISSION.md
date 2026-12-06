# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `analyze.sh` and `alert.sh`: your two scripts, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Tell the story of the night in 5-8 lines: when did the outage start and end, which endpoint failed, and what was the peak minute? Back every claim with the command that produced it.

**Your answer:**

outage start at 10/Nov/2026:03:12:44
outage end at 10/Nov/2026:03:18:59
which endpoint failed 1112 /shorten
what was the peak minute 03:15 187

### Q2. Which IP is scraping Clippy and how do you know it is a bot and not a busy customer? Which IP is attacking the admin login and what evidence shows it?

**Your answer:**

198.51.100.77 IP is scraping Clippy
awk '$1 == "198.51.100.77" {print substr($4,2), $5}' data/access.log |
  sort | sed -n '1p;$p'
10/Nov/2026:09:00:03 +0000]
10/Nov/2026:11:59:57 +0000]
(it tried for more or less 3 hours)
awk '$1 == "198.51.100.77" && $9 == 404' data/access.log | wc -l
2062
(That returns 2,062. The IP made 3,500 requests in total, and 2,062 of them returned 404.)
### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

== analyze.sh ==
PASS  analyze.sh exists and is executable
PASS  analyze.sh uses strict mode
PASS  output matches exactly on the incident log
PASS  output matches exactly on a different log (no hard-coding)
PASS  works on a log with no server errors at all
PASS  a missing file gives exit code 2 and a message
PASS  no argument gives a usage message and exit code 2
== alert.sh ==
PASS  alert.sh exists and is executable
PASS  2.3% errors with threshold 1% -> ALERT, exit 1
PASS  2.3% errors with threshold 5% -> OK, exit 0
PASS  quiet log with threshold 0.5% -> OK
PASS  no arguments: usage and exit code 2

ALL CHECKS PASSED (12/12)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

PASS  data/ (the generated log) is gone

TEARDOWN VERIFIED (1/1)
