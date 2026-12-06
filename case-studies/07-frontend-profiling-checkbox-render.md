# Profiling a 20 s frontend freeze: an O(n²) checkbox plugin on a 500-row admin list

**Stack:** Rails views, jQuery, iCheck, AdminLTE, Chrome DevTools Performance

**Role:** Profiling, root-cause analysis, fix design and follow-up PoCs

## Problem

On the admin job list, after a search or a page change, the action buttons on each row took **about 20 s** to appear on a typical office Windows PC. Opening the per-row settings popup froze the page for **19–21 s**.

- The list shows up to **500 jobs per page**
- Each row has up to 5 checkboxes for bulk actions, so a page can hold **2500 checkboxes**

## Measuring before guessing

The server responded in under a second, so the time was going into the browser. I recorded Chrome Performance profiles from the moment **Search** was clicked, with **6× CPU slowdown** to mimic slow client machines, and split the timeline into three parts: the permissions script, the checkbox plugin, and style/layout.

Three runs at 6× slowdown:

| | Time |
|---|---|
| Total script time | 16.8–19.2 s |
| Of which the iCheck checkbox plugin | **13.4–16.3 s (~80%)** |

## Root cause

- **The checkbox plugin scales quadratically.** iCheck initializes checkboxes one by one, and each initialization searches the whole document rather than just its row. With n checkboxes, that is about n × n work: 10× more rows (50 → 500) made the processing about **100× slower**
- **The buttons waited on the checkboxes.** Row buttons were rendered in the same pass, so they only appeared after all 2500 checkboxes were done
- **The popup re-ran it all.** The admin template's form script re-initialized iCheck for the whole page every time a popup opened, so each popup paid for 2500 checkboxes again

## Solution

1. **Replace iCheck with native browser checkboxes on the rows.** The "select all" checkbox keeps its existing look. A native checkbox costs the browser almost nothing to render, and removing the plugin removes the n × n search entirely
2. **Insert the row buttons into the DOM once for the whole list**, instead of once per job, so the browser does one layout pass instead of 500
3. **Stop re-initializing iCheck when a popup opens.** Initialize only the popup's own elements

I rejected fixing the buttons alone and leaving the checkboxes for later: decoupling the two would have meant redesigning the render flow, and would have taken longer to ship than simply removing the plugin from the rows.

## Results

Measured on a test environment, 3 runs each, from clicking **Search** until the page finished loading:

| Machine | Before | After |
|---|---|---|
| Windows PC | 24 / 25 / 22 s | **12 / 12 / 11 s** |
| Mac, normal CPU | 15 / 15 / 13 s | **9 / 9 / 10 s** |
| Mac, 6× CPU slowdown | 42 / 44 / 41 s | **13 / 13 / 11 s** |

- Time after the table had loaded (Windows): **21 s → 8 s**
- Opening the settings popup: **26 s → 0.5 s** (Windows), **6 s → 0.5 s** (Mac)
- Overall: **35–71% faster**, depending on the machine

## Follow-up PoCs for the remaining time

With the browser fixed, the rest of the time was server-side HTML rendering and extra round trips. I prototyped three further improvements:

1. **Batch the per-row `COUNT` queries.** Each row ran its own count query for plan and option summaries. A single grouped query removes up to **500 SQL statements** per page view
2. **Start the permissions request earlier.** Fire the bulk-permissions AJAX call as soon as its data element is parsed, so the server works on it while the browser is still building the page
3. **Lazy-load the action-column buttons.** Rendering that column took **529 ms of the 899 ms** (59%) of HTML rendering time on the server

## What I'd highlight

- Profiled with CPU throttling to reproduce what slow client machines see, instead of trusting a fast developer laptop
- Recognized an O(n²) pattern from the scaling behaviour (10× rows → ~100× time)
- Removed the cost at its source instead of tuning around it
