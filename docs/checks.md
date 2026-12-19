# Checks

## Kerberoasting not detected

Key `kerberoasting_detected`, severity critical, weight 20. Service-ticket requests enable offline cracking. Fix: Detect anomalous TGS requests for service accounts.

## DCSync not alerted

Key `dcsync_alerted`, severity critical, weight 18. Replication rights abuse steals every hash. Fix: Alert on directory replication from non-DC hosts.

## ACL changes not monitored

Key `acl_changes_monitored`, severity high, weight 14. ACL abuse grants quiet, durable control. Fix: Monitor privileged ACL and group changes.

## Delegation abuse not checked

Key `delegation_abuse_checked`, severity high, weight 12. Unconstrained delegation impersonates anyone. Fix: Audit delegation settings and ticket use.

## AS-REP roasting not detected

Key `asrep_roasting_detected`, severity high, weight 12. Pre-auth disabled accounts leak crackable material. Fix: Detect AS-REP requests for such accounts.

## Golden-ticket signals absent

Key `golden_ticket_signals`, severity medium, weight 10. Forged tickets bypass normal authentication logs. Fix: Correlate ticket lifetime and encryption anomalies.

## Admin tiering not enforced

Key `tiering_enforced`, severity medium, weight 8. Flat admin access shortens every attack path. Fix: Enforce tiered administration and PAWs.

## Attack paths not reviewed

Key `attack_paths_reviewed`, severity low, weight 6. Unreviewed graphs hide shortest paths to DA. Fix: Review AD attack paths quarterly with tooling.
