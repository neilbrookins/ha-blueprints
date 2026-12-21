# Home Assistant blueprints

Blueprints for [Home Assistant](https://www.home-assistant.io/). Each one is imported by its own file, so you can take just the ones you want.

| Blueprint | Import |
|---|---|
| [Alarmo off-site state log and crash-and-smash alert](#alarmo-off-site-state-log-and-crash-and-smash-alert) | [![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fneilbrookins%2Fha-blueprints%2Fblob%2Fmain%2Fautomation%2Falarmo_healthchecks.yaml) |
| [Motion-activated Light (with conditions)](#motion-activated-light-with-conditions) | [![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fneilbrookins%2Fha-blueprints%2Fblob%2Fmain%2Fautomation%2Fmotion_light_conditional.yaml) |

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
   - **Grace time:** your entry delay plus a margin. This is how long healthchecks.io waits after the entry delay starts before alerting. The web form only accepts whole minutes (minimum 1). For a 60-second entry delay, 1 minute is too tight (a disarm in the last second may not reach healthchecks.io in time), so set 2 minutes here, then optionally tighten it to 90 seconds with the API (see below).
4. Under **Integrations**, set up how you want to be alerted (email, Pushover, and so on). A Pushover integration with **Emergency** priority repeats until you acknowledge it. Email alerts include the last message, such as which door started the entry delay.
5. **Optional: set a grace time in seconds (for example 90).** The [Management API](https://healthchecks.io/docs/api/) takes `grace` in seconds (minimum 60). You need:
   - the check's **UUID**: the long ID in the address bar when you open the check (`healthchecks.io/checks/<uuid>/details/`), not the ping key or slug in a slug-style ping URL;
   - a **read-write API key** from your project's **Settings** page (a read-only key can't change checks).

   Set it:

   ```
   curl -X POST https://healthchecks.io/api/v3/checks/YOUR-CHECK-UUID \
     -H "X-Api-Key: YOUR-READ-WRITE-API-KEY" \
     --data '{"grace": 90}'
   ```

   A successful update returns the check as JSON, including `"grace": 90`. (A plain `OK` means the request went to the ping URL instead of the API.) To read the setting back later:

   ```
   curl -H "X-Api-Key: YOUR-API-KEY" https://healthchecks.io/api/v3/checks/YOUR-CHECK-UUID
   ```

   The web pages round 90 seconds to whole minutes when they display it, but the API shows the stored value. Don't save the check's schedule form again afterwards, or the form will overwrite 90 with whole minutes.
6. Copy the check's ping URL. It looks like `https://hc-ping.com/<uuid>` or `https://hc-ping.com/<ping-key>/<slug>`. Treat it like a password: anyone who has it can send pings to your check.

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

- **Strongly recommended: also monitor Home Assistant's internet connection.** If your internet is already down when the entry delay starts, the start ping can't get out either, so there is nothing for healthchecks.io to time. Cover that with a second healthchecks.io check fed by the [custom-components/healthchecksio](https://github.com/custom-components/healthchecksio) integration (installed from HACS / the Home Assistant Marketplace): it pings a check you choose every 5 minutes, so healthchecks.io alerts you if Home Assistant or its internet connection goes silent. Create a separate check for it rather than reusing the Alarmo check, and give the integration a read-write API key.

  Recommended settings for the two checks:

  | Check | Period | Grace time | Why |
  |---|---|---|---|
  | Internet heartbeat (custom-components/healthchecksio) | 5 minutes | 6 minutes | Matches the integration's fixed 5-minute ping. The alert comes about 11 minutes after the last ping, so one missed ping (a Home Assistant restart, a brief blip) doesn't cause a false alarm, and the extra minute covers the next ping arriving slightly late. |
  | Alarmo (this blueprint) | 30 days | 90 seconds | Every arm and disarm resets the period. 90 seconds is a 60-second entry delay plus 30 seconds for the disarm's ping to reach healthchecks.io. With a different entry delay, use that delay plus about 30 seconds. | It also shows your other checks, including this Alarmo one, as entities in Home Assistant.
- Sensor names in the messages are the sensor's friendly name followed by its device class, for example "Back door door".
- Requires Home Assistant 2024.10 or later.

---

## Motion-activated Light (with conditions)

Home Assistant's built-in **Motion-activated Light** blueprint, with one addition: a **Conditions** input that goes in the automation's own conditions section.

**The problem:** the built-in blueprint has no conditions, so the only way to add one is **Take control**, which turns each automation into its own copy of the logic.

**What this blueprint does:** the same as the built-in one (light on when motion starts, off after the wait time once motion clears, timer restarts on new motion), but the light only turns on when all of your conditions pass. When a condition fails, the automation doesn't run, so the logbook shows no "triggered" entry for it. A trace is still kept, which shows that it stopped at the condition.

With **Conditions** left empty, it behaves like the built-in blueprint, so you can move existing motion lights over without changing anything else.

### Setup

1. Click the **Import** button at the top of this page, or import this URL in **Settings → Automations & scenes → Blueprints**:
   `https://github.com/neilbrookins/ha-blueprints/blob/main/automation/motion_light_conditional.yaml`
2. Create an automation from it: pick the motion sensor, the light and the wait time, then add any conditions.
3. To move an automation that already uses the built-in blueprint, open it, choose this blueprint under **Blueprint to use**, and pick the same sensor, light and wait time again.

### Example: skip the light when solar output is high

A room gets enough daylight when the solar panels are producing a lot, so the light isn't needed then. `binary_sensor.solar_above_1k_watts` is a template binary sensor that is on above 1.5 kW. Use a **Not** condition around "is on", rather than "is off":

```yaml
conditions:
  - condition: not
    conditions:
      - condition: state
        entity_id: binary_sensor.solar_above_1k_watts
        state: "on"
```

Only a known "on" blocks the light. If the solar sensor is `unknown` or `unavailable` (for example, the inverter drops offline), the motion light still works. A plain "is off" condition would block it in those cases.

### Notes

- If the light is already on when a condition starts failing, new motion is ignored, and the run already in progress still turns the light off when the wait time ends.
- Requires Home Assistant 2024.10 or later.
