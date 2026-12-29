# Snowflake query-cost reconciliation

This is an implementation note for `SnowflakeEngine.fetch_actual_cost`, which
remains a stub until the adapter can be validated against a Snowflake account.
It covers standard virtual warehouses, not Adaptive Warehouses.

## Lookup by query ID

`SnowflakeEngine.execute` returns the connector's `Cursor.sfqid`. Use that ID
rather than a SQL-text hash: two executions of the same statement can have
different costs.

[QUERY_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/query_history)
contains scanned bytes, but does not expose the warehouse compute credits of
an individual query. Join it to
[QUERY_ATTRIBUTION_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/query_attribution_history),
which attributes compute usage to each execution.

Use the following statement with the connector's default
[parameter binding](https://docs.snowflake.com/en/developer-guide/python-connector/python-connector-example#binding-data):
`cursor.execute(sql, (query_id,))`. Do not interpolate the ID into the SQL.

```sql
SELECT
    q.query_id,
    q.bytes_scanned,
    a.credits_attributed_compute,
    a.credits_used_query_acceleration,
    a.credits_attributed_compute
        + COALESCE(a.credits_used_query_acceleration, 0) AS attributed_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY AS q
LEFT JOIN SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY AS a
    ON a.query_id = q.query_id
WHERE q.query_id = %s;
```

An unaccelerated query has NULL acceleration credits; its compute credits are
still meaningful. A missing attribution row leaves the calculated total NULL
rather than reporting a zero-cost query. The left join preserves scanned bytes
even during the delay before attribution becomes available.

## Mapping to SpendGuard

| Query result | Destination or use |
| --- | --- |
| `query_id` | `ActualCost.query_id` |
| `bytes_scanned` | `ActualCost.billed_bytes` (scanned bytes, not a byte-priced charge); retain NULL as unknown |
| `credits_attributed_compute` | Attributed warehouse credits |
| `credits_used_query_acceleration` | Extra acceleration credits when present |
| `attributed_credits` | Input to `pricing.snowflake.credits_to_usd(credits, usd_per_credit=contract_rate)` when available |

The last result measures **attributed query compute cost**, not the complete
amount on the account's invoice. The model's field `billed_cost_usd` currently
describes real billed cost, so do not fill it as a precise invoice total
without first deciding how to represent the partial attribution. The credit
conversion must use the customer's applicable USD-per-credit price, not assume
the default pricing constant matches their contract. Reconciliation remains
unimplemented; only the stub's documentation and error guidance change.

For example, a synthetic execution with 2048 scanned bytes, 0.25 compute
credits and 0.05 acceleration credits has 0.30 attributed credits. At an
illustrative rate of USD 3/credit its attributed cost is USD 0.90. This is not a
quote or a live billing measurement.

## Availability and boundaries

- Query history may arrive up to 45 minutes late; attribution can take up to
  eight hours. If history is missing, retry later; if only attribution is
  absent, keep the cost unknown and retry as appropriate. Neither condition
  means the statement was free. Both views have a one-year retention window.
- Queries around 100 ms or shorter can be absent from attribution even after
  the delay. Adaptive Warehouse usage needs its separate
  [QUERY_METERING_HISTORY](https://docs.snowflake.com/en/sql-reference/account-usage/query_metering_history)
  view; no fallback is proposed here.
- Attribution allocates shared compute across concurrent queries. It excludes
  idle warehouse costs, cloud services, data transfer, storage and other
  separately metered usage; account-level metering cannot be treated as a
  per-query invoice.
- The connection role must be permitted to read both views. Snowflake lists
  `SNOWFLAKE.GOVERNANCE_VIEWER` for both in its
  [database-role reference](https://docs.snowflake.com/en/sql-reference/snowflake-db-roles).
  Arrange appropriately scoped read access with the account administrator;
  do not default the connector to ACCOUNTADMIN or grant roles automatically.
- Keep the result lookup separate from query execution: polling can itself
  consume warehouse compute. Use bounded retries, and do not re-run the
  original statement to obtain its cost.

## Verification

The selected fields, join key, availability and access requirements were
checked against the linked Snowflake references. The join and NULL behavior
were exercised offline with synthetic rows (including an accelerated query,
an unaccelerated query, missing attribution, a real zero and a missing query).
The fixture validates relational logic, not live Snowflake compatibility.
Account access, connector execution and actual cost reconciliation still
require a live validation by an authorized operator.
