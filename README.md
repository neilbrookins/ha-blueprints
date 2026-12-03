# Home Assistant blueprints

Blueprints for [Home Assistant](https://www.home-assistant.io/). Each one is imported by its own file, so you can take just the ones you want.

| Blueprint | Import |
|---|---|
| [Alarmo off-site state log and crash-and-smash alert](#alarmo-off-site-state-log-and-crash-and-smash-alert) | [![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fneilbrookins%2Fha-blueprints%2Fblob%2Fmain%2Fautomation%2Falarmo_healthchecks.yaml) |

---

## Alarmo off-site state log and crash-and-smash alert

For [nielsfaber/alarmo](https://github.com/nielsfaber/alarmo), using a free [healthchecks.io](https://healthchecks.io) check.

**The problem:** Alarmo runs on your Home Assistant server. If an intruder comes in through an entry-delay door and destroys the server (or cuts its internet) before the entry delay ends, the alarm never goes off and no alert is ever sent. Alarm companies call this a "crash and smash" attack.

**What this blueprint does:**

- **Crash-and-smash alert.** When the entry delay starts, Home Assistant tells healthchecks.io. When you disarm, it tells healthchecks.io again. If that second message never arrives, healthchecks.io alerts you from its own servers, even though your server is gone.
- **Off-site event log.** Every Alarmo state change is sent with a short message, which healthchecks.io keeps in the check's event log. Examples:
  - `Arming (armed away): exit delay 60 s`
  - `Armed away; bypassed: Kitchen window window`
  - `Pending (armed away): 60 s entry delay started by Back door door`
  - `TRIGGERED (was armed away) by Back door door`
  - `Disarmed by Alice (was pending)`
- **Immediate off-site alert when the alarm triggers**, as a backup to your other notifications.

| Alarmo state | Ping sent | Effect on the check |
|---|---|---|
| Armed (any mode) or disarmed | success | Up. Also resets the check after any alert. |
| Arming (exit delay) | `/log` | Recorded only, no change (can be turned off) |
| Pending (entry delay) | `/start` | Alerts if no success arrives within the grace time |
| Triggered | `/fail` | Down, alerts immediately |

### Setup

**1. Create the healthchecks.io check**

1. Sign up at [healthchecks.io](https://healthchecks.io) (the free plan is enough) and click **Add Check**.
2. Give it a name, for example "Alarmo".
3. Open **Change Schedule** and choose **Simple**:
   - **Period:** the longest you might go without arming or disarming, for example 30 days. Every arm and disarm resets it.
   - **Grace time:** your entry delay plus a margin. This is how long healthchecks.io waits after the entry delay starts before alerting. The web form only accepts whole minutes (minimum 1). For a 60-second entry delay, 2 minutes works; for a tighter value such as 90 seconds, set it through the [Management API](https://healthchecks.io/docs/api/) (`grace` is in seconds). If you do that, don't save the schedule form again afterwards, or it will round the value back to whole minutes.
4. Under **Integrations**, set up how you want to be alerted (email, Pushover, and so on). A Pushover integration with **Emergency** priority repeats until you acknowledge it. Email alerts include the last message, such as which door started the entry delay.
5. Copy the check's ping URL. It looks like `https://hc-ping.com/<uuid>` or `https://hc-ping.com/<ping-key>/<slug>`. Treat it like a password: anyone who has it can send pings to your check.

**2. Add the REST command to `configuration.yaml`**

Home Assistant needs a REST command to send the pings. Add this under `rest_command:` (create that section if you don't have one), using your own ping URL:

```yaml
rest_command:
  # Alarmo off-site state log + crash-and-smash check (healthchecks.io).
  # suffix: "" = success, "/start" = entry delay began, "/fail" = alarm triggered,
  # "/log" = record only. message = text kept in the healthchecks.io event log.
  alarmo_hcio_ping:
    url: "https://hc-ping.com/YOUR-PING-URL-HERE{{ suffix }}"
    method: post
    payload: "{{ message }}"
    content_type: "text/plain; charset=utf-8"
    timeout: 10
```

Then check the configuration and reload REST commands (**Settings → Developer tools → YAML**, named **Tools → YAML** in newer releases).

**3. Import the blueprint and create the automation**

1. Click the **Import** button at the top of this page, or import this URL in **Settings → Automations & scenes → Blueprints**:
   `https://github.com/neilbrookins/ha-blueprints/blob/main/automation/alarmo_healthchecks.yaml`
2. Create an automation from it and pick your Alarmo alarm panel.

**4. Test it**

- **Event log:** arm, then disarm. The check's event log on healthchecks.io should show the messages, and the check should be up.
- **Crash-and-smash alert, without setting off your sirens:** arm away and leave. Come back in through an entry-delay door and wait about 5 seconds, so the entry delay's start ping reaches healthchecks.io. Then unplug your router's internet (WAN) cable and disarm as usual. Home Assistant still disarms locally, but the disarm's success ping can't get out, so healthchecks.io should alert you once the grace time passes. Switch your phone to mobile data so the alert can reach you, plug the WAN cable back in, then arm and disarm once to reset the check.

### Notes

- If your internet is down when the entry delay starts, the start ping can't get out either, so there is nothing for healthchecks.io to time. Watching for internet outages (for example with a regular heartbeat check from Home Assistant) covers that case.
- Sensor names in the messages are the sensor's friendly name followed by its device class, for example "Back door door".
- Requires Home Assistant 2024.10 or later.
