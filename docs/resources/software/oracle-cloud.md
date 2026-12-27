# Software Notes: Oracle Cloud (OCI)

> Updated: 2026-12-27 12:00:00 | Scope: Initial notes from Trilium

Back to [software/index.md](./index.md).

- **Docs:** https://docs.oracle.com/en-us/iaas/Content/home.htm
- **Quirks / Gotchas:**
  - OCI Ubuntu images ship `iptables` rules allowing only SSH followed by a final `REJECT`. Opening a port in the OCI NSG alone is **not enough**—you must insert `ACCEPT` rules above that `REJECT` for both IPv4 (`iptables`) and IPv6 (`ip6tables`).
  - Persist firewall rules with `iptables-persistent` (`sudo netfilter-persistent save`).
  - Reserved public IPv4 persists if unassigned; ephemeral IPv6 stays tied to the VNIC.
  - IPv6 requires VCN prefix, subnet prefix, `::/0` route to internet gateway, NSG IPv6 ingress/egress, and VNIC address assignment.
  - Before disabling the default `ubuntu` user, create your admin user (e.g., `creator`), copy `authorized_keys`, grant `sudo`, and verify login in a second terminal.

## Open Ports Above OCI `REJECT` Rule

```bash
POS4=$(sudo iptables -L INPUT -n --line-numbers | awk '/REJECT/ {print $1; exit}')
POS6=$(sudo ip6tables -L INPUT -n --line-numbers | awk '/REJECT/ {print $1; exit}')
for p in 80 443; do
  sudo iptables -I INPUT "$POS4" -p tcp --dport "$p" -m state --state NEW -j ACCEPT
  [ -n "$POS6" ] && sudo ip6tables -I INPUT "$POS6" -p tcp --dport "$p" -m state --state NEW -j ACCEPT
done
sudo netfilter-persistent save
```

If `POS6` is empty, append with `-A INPUT` instead of `-I INPUT "$POS6"`.
