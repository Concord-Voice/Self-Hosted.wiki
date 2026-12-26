If a send fails with `message_storage_capacity`, check the database’s message ID limits. Deleting messages or attachments will not restore this capacity. For an upload refusal on its own, check [file limits](https://github.com/Concord-Voice/Self-Hosted/wiki/Desktop-Messages-and-Uploads) first.

## Recognize the problem

Self-Hosted v0.6.0 reserves a unique ID for each new message. That reservation survives message deletion. It contains the ID alone. The server tracks how many new reservations it can issue, separately from free disk space.

* The HTTP endpoint returns status **507** with `message_storage_capacity`. A WebSocket send reports `message_storage_capacity` in an error event.
* A single account can reach its limit even with capacity left for the installation. The error does not identify which limit you hit.
* System messages count against the account that triggered them. Changes to [message expiration](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention#explain-message-expiration-to-members) can fail if they require a new event. A DM call can finish without a new history entry.

## Check the active limits

Use an authorized, read-only PostgreSQL connection to the application database. These checks return aggregate values. Keep account and server identifiers out of public reports.

First check whether the operator activated separate capacity pools. Installing migration `000215` leaves them inactive.

```sql
SELECT activated
FROM message_id_quota_capacity
WHERE singleton;
```

**If false**, check the remaining installation allowance. The initial total is 5,000,000 new reservations across 64 rows. Your operator may have changed it. The counter excludes old IDs that the migration copied into the reservation table.

```sql
SELECT sum(issued) AS issued, sum(max_issued) AS maximum,
       sum(max_issued - issued) AS remaining
FROM message_id_reservation_quota;
```

**If true**, check each pool instead. The earlier query now shows historical use only.

```sql
SELECT p.pool_id, p.is_public, sum(s.issued) AS issued,
       sum(s.max_issued - s.issued) AS remaining
FROM message_id_quota_pools AS p
JOIN message_id_quota_pool_shards AS s USING (pool_id)
GROUP BY p.pool_id, p.is_public;
```

A channel message uses a protected pool only if the author and server belong to that same pool. A DM uses the author’s pool. Otherwise, the public pool applies.

**In both modes**, check the account limit. The initial limit is 250,000 over the life of an active account. It does not reset each day. This query counts accounts at the limit without listing their IDs.

```sql
SELECT p.max_per_account,
       count(u.issued) FILTER (WHERE u.issued >= p.max_per_account) AS at_limit
FROM message_id_reservation_policy AS p
LEFT JOIN message_id_reservation_account_usage AS u ON true
WHERE p.singleton
GROUP BY p.max_per_account;
```

## Decide what to do next

1. Check free disk, expected growth and backup capacity. Identify which limit applies before changing any allowance.
2. Have the database operator review the [reservation procedures](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/design/message-id-reservation-baseline.md). The procedures for existing limits and [activated pools](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/docs/design/message-id-reservation-baseline.md#isolated-issuance-pools-migration-000215) differ. Never reset the counters or discard reservations.
3. After the change, send one new message in the affected conversation. Verify delivery on a second authorized device. Recheck remaining capacity.

[Initial limits](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/migrations/000208_bound_message_id_reservation_growth.up.sql) · [Pool accounting](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/migrations/000215_message_id_quota_isolation.up.sql) · [Server response](https://github.com/Concord-Voice/Self-Hosted/blob/v0.6.0/services/control-plane/internal/reservationquota/errors.go) · [Data retention](https://github.com/Concord-Voice/Self-Hosted/wiki/Data-Retention)
