# Slow page or report

1. Measure: debug trace of the page, find the region or process that takes the time. Also `apex_workspace_activity_log.elapsed_time`.
2. Run that SQL alone with the same bind values; get the actual plan (`dbms_xplan.display_cursor`, format `ALLSTATS LAST`).
3. Fix in this order:

| Symptom | Fix |
|---|---|
| Function call per row (balance, price) | Rewrite as join/aggregate; or wrap in scalar subquery `(select f(x) from dual)` to cache per value |
| `decode/case` inside a join condition | Rewrite so the join is hashable (UNION ALL of the two cases, or computed key) |
| Full scan on a child table joined by key | Index the join/FK column |
| `nvl(:P, col) = col`, function on a column | Separate branches or function-based index |
| Report computes all rows to show 15 | Filter in SQL, lazy loading, limit pagination "row ranges X to Y" without total |
| Same heavy result reused | Region caching, collection, or materialized view |

4. Prove the new query returns the same rows and totals (`minus` both ways) before replacing the old one.
5. Index on a busy table: `create index ... online`.
