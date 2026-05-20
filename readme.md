# Configure Timezone and Time Synchronization (RHEL 9)
### RHCSA EX200 Lab | Part of [linux-ops-mastery](https://github.com/kelvintechnical/linux-ops-mastery)
> Configure the system timezone to `America/New_York` and enable NTP-based time synchronization on a RHEL 9 node so the correct time is maintained automatically and persists across reboots.

![RHCSA](https://img.shields.io/badge/RHCSA-EX200-EE0000?style=flat&logo=redhat&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-System_Time-blue)

---

## 📋 Scenario

On **Node1**, the system timezone is incorrectly set and time synchronization is not configured. You need to set the timezone to `America/New_York` and ensure the system clock stays accurate automatically via NTP.

## 🎯 Requirements

1. Set the system timezone to `America/New_York`.
2. Enable and start the `chronyd` NTP service.
3. Ensure `chronyd` starts automatically at boot.
4. Verify the timezone is set correctly.
5. Verify time synchronization is active and the system clock is synced.

## ✅ Tasks

- Use `timedatectl` to set the timezone
- Enable and start `chronyd` via `systemctl`
- Verify with `timedatectl status` and `chronyc tracking`

---

## 📚 Command Decision Map

| Lab Phrase | Question Being Asked | Tool |
|------------|---------------------|------|
| "Set timezone" | What command manages system time settings? | `timedatectl set-timezone` |
| "America/New_York" | Where do valid timezone names come from? | `timedatectl list-timezones` |
| "Time synchronization" | What service handles NTP on RHEL 9? | `chronyd` |
| "Ensure starts at boot" | How do I persist a service across reboots? | `systemctl enable` |
| "Verify synchronized" | How do I confirm NTP is actively syncing? | `timedatectl status` + `chronyc tracking` |

---

## Step 1 — Set the timezone

```bash
sudo timedatectl set-timezone America/New_York
```

> **What this does:** Writes the timezone to `/etc/localtime` by symlinking it to the correct zone file in `/usr/share/zoneinfo/`. Survives reboots automatically — no service restart needed.

**Confirm it took effect:**
```bash
timedatectl | grep "Time zone"
# Expected: Time zone: America/New_York (EST, -0500) or (EDT, -0400)
```

---

## Step 2 — Enable and start chronyd

```bash
sudo systemctl enable --now chronyd
```

> **What this does:** `--now` combines `enable` (persist at boot) and `start` (activate immediately) in one command. `chronyd` is the NTP daemon on RHEL 9 — it contacts time servers and continuously disciplines the system clock.

---

## Step 3 — Verify timezone and sync status

```bash
timedatectl status
```

**Expected output:**
```
               Local time: Wed 2026-05-20 14:32:10 EDT
           Universal time: Wed 2026-05-20 18:32:10 UTC
                 RTC time: Wed 2026-05-20 18:32:10
                Time zone: America/New_York (EDT, -0400)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

**The two lines that matter for the exam:**
- `Time zone: America/New_York` ✓
- `System clock synchronized: yes` ✓

---

## Step 4 — Deep verify with chronyc

```bash
chronyc tracking
```

**Expected output (key fields):**
```
Reference ID    : A29FC801 (time.google.com)
Stratum         : 2
System time     : 0.000123456 seconds fast of NTP time
RMS offset      : 0.000456789 seconds
Leap status     : Normal
```

> `Leap status: Normal` = fully synced. If you see `Not synchronised`, wait 30–60 seconds and recheck — `chronyd` needs time to contact NTP servers on first start.

---

## 🧠 Key Concepts

| Concept | What it means |
|---------|--------------|
| `timedatectl` | Systemd utility to manage timezone, NTP toggle, and clock display |
| `chronyd` | NTP daemon (replaces `ntpd` on RHEL 7+) — syncs clock to remote time servers |
| `systemctl enable --now` | Enables at boot AND starts immediately — one command, two effects |
| `/etc/localtime` | Symlink that defines the active timezone |
| `timedatectl list-timezones` | Lists all valid timezone strings — pipe to `grep` to search |
| Stratum | NTP hierarchy level — stratum 1 = GPS/atomic, stratum 2 = syncs from stratum 1, etc. |

---

## ⚠️ Pitfalls

- **Using `tzdata` directly instead of `timedatectl`** → Works but bypasses systemd; use `timedatectl` on RHEL 9
- **Starting `chronyd` without enabling it** → Syncs now, stops syncing after reboot; always use `enable --now`
- **`System clock synchronized: no` after start** → Normal for 30–60 seconds; `chronyd` needs time to reach servers
- **Typo in timezone string** → `timedatectl set-timezone Amercia/New_York` fails silently on some versions; always verify with `timedatectl status`
- **Firewall blocking NTP (port 123/UDP)** → `chronyd` can't reach servers; check with `chronyc sources`

---

## Bonus — Useful chronyc commands

```bash
# See which NTP servers chronyd is using
chronyc sources

# Force immediate sync (useful after a long clock drift)
sudo chronyc makestep

# List all available timezones matching a pattern
timedatectl list-timezones | grep America
```

---

## 🔗 Related Labs

- [Configure a Static IP Address](https://github.com/kelvintechnical/linux-ops-mastery/blob/master/01-system-management/README.md#lab-01--configure-a-static-ip-address)
- [Configure Repository Access](https://github.com/kelvintechnical/linux-ops-mastery/blob/master/01-system-management/configure-repo-access.md)
- [Full RHCSA/RHCE Study Guide →](https://github.com/kelvintechnical/linux-ops-mastery)

---

## 👤 Author

**Kelvin R. Tobias** — [kelvinintech.com](https://kelvinintech.com) | [GitHub](https://github.com/kelvintechnical) | [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)