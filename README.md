# MyHomeAssistant.top Relay

Check the temperature, switch off a lamp or run a script from a private dashboard in your browser. Choose what to share in Home Assistant. Relay works behind CGNAT without port forwarding, a VPN or YAML.

**Five entities free, with no time limit or credit card.** [Start free](https://myhomeassistant.top/relay) · [Setup guide](https://myhomeassistant.top/relay-guide#marketplace)

![Free Relay dashboard with three sensor charts and two light switches. Sample data.](https://raw.githubusercontent.com/s2kta4/myhomeassistant-relay/main/assets/dashboard.png)

![Free Relay dashboard on a phone with sample data](https://raw.githubusercontent.com/s2kta4/myhomeassistant-relay/main/assets/mobile.png)

## From tap to confirmation

![The reading lamp stays on while the request is pending, then shows Off when Home Assistant confirms it. Sample data.](https://raw.githubusercontent.com/s2kta4/myhomeassistant-relay/main/assets/lamp.gif)

The dashboard waits for Home Assistant to report the new state. This demo shortens the wait. On Free, Home Assistant checks for requests once a minute.

## Before you install

You'll need Home Assistant **2026.9 or later**, internet access and a [Relay account](https://myhomeassistant.top/relay). In Relay settings, open **Advanced → Connection token** and copy your token. If you don't have one yet, save an entity selection there first.

<!-- ha-marketplace:exclude-start -->

## Install My Home Assistant Relay

- **2026.11 or later** — Open **Settings → Marketplace**, search for **My Home Assistant Relay** and select **Install**. Restart if prompted.
- **2026.9 or 2026.10** — Open **HACS**, search for **My Home Assistant Relay**, download it and restart Home Assistant.

[Custom repository and manual ZIP instructions](https://myhomeassistant.top/relay-guide#marketplace)

<!-- ha-marketplace:exclude-end -->

## Choose your entities

1. If setup doesn't open automatically, go to **Settings → Devices & services → Add integration** and select **My Home Assistant Relay**.
2. Select **Choose entities in this integration**. Paste your Relay token into **Private connection key**.
3. Pick your entities and finish setup. Open your [Relay dashboard](https://myhomeassistant.top/my-home) to see the first update.

Change your selection in the integration's options. If you're switching from a Relay automation or YAML package, disable it first. Use one client per connection.

## Plans

| | Free | Standard | Large |
|---|---:|---:|---:|
| Annual price (USD) | $0 | $60 | $108 |
| Entities | 5 | 100 | 200 |
| Scheduled updates and action checks | 60 sec | 15 sec | 10 sec |
| Sensor history | 24 hours | 7 days | 7 days |
| Extra dashboard users | 0 | 1 | 4 |

Paid plans include a personal subdomain and outage and recovery emails. They renew annually. [Compare plans](https://myhomeassistant.top/plans)

![Standard Relay dashboard with sample data](https://raw.githubusercontent.com/s2kta4/myhomeassistant-relay/main/assets/standard.png)

## What leaves your home

Home Assistant connects to myhomeassistant.top over outbound HTTPS. For selected entities, Relay sends the ID, state, display name, area, unit, change or trigger time and supported features when available. The service stores readings for the history period above. Your Home Assistant history database, camera feeds and automation definitions stay at home.

Selecting a lock or cover can enable supported remote controls for the owner once Home Assistant confirms the selection. Only share devices and scripts you want to operate remotely. Uncollected requests expire after five minutes.

Relay shows selected entities only. It doesn’t provide camera streams, the full Home Assistant interface, your Home Assistant history or a Companion app server address. [Full Proxy](https://myhomeassistant.top/proxy) is a separate service for access to the full Home Assistant interface.

## Troubleshooting

- **Invalid key or token** — Copy the current token for this connection and use Home Assistant's reauthentication prompt. Keep the token private.
- **Unable to reach myhomeassistant.top** — Check that Home Assistant can connect to the internet. If you see “Unable to reach the relay service”, check the same connection before retrying.
- **The service asked this client to wait** — Try again later and check for another client using the same license. If you see “Wait before editing again”, pause before saving more configuration changes.
- **Already configured** — Open the existing integration's options to change your selection.
- **Entity limit** — Select at least one entity and stay within your plan's limit.
- **Stale readings or requests to wait** — Check outbound internet access and the last update time. Check for a second Relay client using the same connection before retrying.

[Account and billing support](https://myhomeassistant.top/support) · [Report an integration bug](https://github.com/s2kta4/myhomeassistant-relay/issues)

<!-- ha-marketplace:exclude-start -->

If Relay helps you access your home, a GitHub star helps others discover it.

<!-- ha-marketplace:exclude-end -->

MIT licensed. My Home Assistant Relay is an independent integration from MyHomeAssistant.top, unaffiliated with Home Assistant or Nabu Casa.
