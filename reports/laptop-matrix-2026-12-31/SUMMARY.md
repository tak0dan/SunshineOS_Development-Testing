# Laptop install matrix, 2026-12-31

QEMU/KVM, live 1.19 ISO, software rendering. Raw data in data/, runner output in logs/, last failures in failures/.

- UEFI btrfs installs passed for Eliz, Betelgeuse, Capella, Sol and Polaris. ext4/BIOS rows were not run (disk limit).
- Updates on the 1.19 image mostly fail with "exists in filesystem" for unowned /usr/share/sunshine files (s2-03m).
- s2-26d (bridge patch): /usr was read-only and `sunshine-readonly open` made it writable; the bridge pacman then could not lock the database, so the bridge is NOT proven.
- One row (s2-02i) was stopped by a local disk guard, not by the product.

## Rows as printed
```
FAIL s2-25+update sunshine-update-run --yes exit 1 (update-update-run.log)
PASS s2-25 expected=SUCCESS 2845.5s ~/sunshineos-test/SunshineOS/test/matrix-logs/s2-25.log
FAIL s2-26+update sunshine-update-run --yes exit 1 (update-update-run.log)
PASS s2-26 expected=SUCCESS 2502.6s ~/sunshineos-test/SunshineOS/test/matrix-logs/s2-26.log
FAIL s2-03f+update RuntimeError: qvm: bootstrap command was not received or SSH did not start; take a screenshot and look
PASS s2-03f expected=SUCCESS 4752.7s ~/sunshineos-test/SunshineOS/test/matrix-logs/s2-03f.log
FAIL s2-03k expected=SUCCESS 391.7s ~/sunshineos-test/matrix-co/test/matrix-logs/s2-03k.log
FAIL s2-02i expected=SUCCESS 1866.1s ~/sunshineos-test/matrix-co/test/matrix-logs/s2-02i.log
PASS s2-cap-btrfs-uefi+update
PASS s2-cap-btrfs-uefi expected=SUCCESS 3501.4s ~/sunshineos-test/matrix-co/test/matrix-logs/s2-cap-btrfs-uefi.log
FAIL s2-sol-btrfs-uefi+update sunshine-update-run --yes exit 1 (update-update-run.log)
PASS s2-sol-btrfs-uefi expected=SUCCESS 2409.0s ~/sunshineos-test/matrix-co/test/matrix-logs/s2-sol-btrfs-uefi.log
FAIL s2-03l expected=SUCCESS 1551.7s ~/sunshineos-test/matrix-co/test/matrix-logs/s2-03l.log
FAIL s2-03l+update sunshine-update-run --yes exit 1 (update-update-run.log)
PASS s2-03l expected=SUCCESS 1754.1s ~/sunshineos-test/matrix-co/test/matrix-logs/s2-03l.log
FAIL s2-26b+update sunshine-update-run --yes exit 1 (update-update-run.log)
PASS s2-26b expected=SUCCESS 1403.7s ~/sunshineos-test/matrix-co/test/matrix-logs/s2-26b.log
FAIL s2-26c+update sunshine-update-run --yes exit 1 (update-update-run.log)
PASS s2-26c expected=SUCCESS 1944.7s ~/sunshineos-test/matrix-co2/test/matrix-logs/s2-26c.log
PASS s2-sol-b+update
PASS s2-sol-b expected=SUCCESS 3082.3s ~/sunshineos-test/matrix-co2/test/matrix-logs/s2-sol-b.log
FAIL s2-03m+update ip protocol icmp xt match "icmp" counter packets 0 bytes 0 accept
PASS s2-03m expected=SUCCESS 3530.2s ~/sunshineos-test/matrix-co2/test/matrix-logs/s2-03m.log
FAIL s2-26d+update sunshine-update-run --yes exit 1 (update-update-run.log)
PASS s2-26d expected=SUCCESS 5402.0s ~/sunshineos-test/matrix-bridge/test/matrix-logs/s2-26d.log
```
