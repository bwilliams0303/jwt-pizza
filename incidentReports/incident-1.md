# Incident: 2026-12-02 20-06-11

All times are UTC. Local time (MST, UTC-7) is shown in parentheses where it helps.

## Summary

Between **20:06 UTC on 2026-12-02 and 04:09 UTC on 2026-12-03** (13:06 to 21:09 MST), every pizza order placed through JWT Pizza failed. Diners got `500 Failed to fulfill order at factory` and no pizza JWT. The trigger was the JWT Pizza Factory, the third-party vendor that makes every pizza: it entered a chaos state and rejected every order with `{"message":"chaos monkey"}`. The chaos test had been scheduled the evening before from the factory vendor dashboard.

Grafana alerts detected the failure about 2.5 minutes after it started and emailed the on-call engineer (me). I did not see those emails until 8 hours later. Once I looked, the diagnosis and fix took about one minute: the failing order responses and the factory logs both contained the vendor's `reportUrl` (returned to diners as `followLinkToEndChaos`). Opening that support link ended the chaos, and orders succeeded immediately afterwards.

This was a **SEV-1** for ordering: 100% of orders failed for **8 hours 3 minutes**. Browsing the menu, logging in, and franchise pages were not affected. The only orders during the window came from my synthetic traffic generator, so no real customers or support tickets were involved.

## Detection

The incident was detected by Grafana alerting. Two alert rules on the Pizza Dashboard data went from Normal to Pending at 20:07:40 and to Firing at **20:08:40**, about 2.5 minutes after the first failed order:

- **Pizza factory failures**: more than 20% of orders rejected by the factory over 5 minutes (it reached 100%).
- **Error-level logs**: more than one error log of a type in 5 minutes. It fired separately for `http` (500 responses) and for `factory` (rejected factory calls).

Both rules notify the **JWT Pizza Email** contact point. Detection worked as designed. Acknowledgement did not: email was the only notification channel, there was no escalation, and I did not check my email until 04:08 UTC. That turned a 2.5-minute detection into an 8-hour outage.

Monitoring was also weak earlier in the day. Traffic was simulated by a script running on my laptop, and the laptop stopped sending traffic from 14:46 to 19:59 UTC (07:46 to 12:59 MST), with only two short bursts in between. The **No pizza orders** rule caught this and fired at 14:54, 16:40 and 17:02 UTC, but those emails also went unseen. If the factory chaos had started during that gap, nothing would have failed and nothing would have alerted until traffic came back.

How to cut time to detection and response in half (or better):

- Send alerts to a channel that interrupts me: Grafana IRM (OnCall) push notifications or SMS through an escalation chain, not only email.
- Generate baseline traffic from something that does not sleep, such as a Grafana Synthetic Monitoring multi-step check or a scheduled job in AWS, instead of a laptop.

## Impact

For **8 hours 3 minutes**, between 20:06 UTC on 2026-12-02 and 04:09 UTC on 2026-12-03, every attempt to buy a pizza failed with HTTP 500.

- **562 of 562** orders placed in that window failed (100% of orders). All of them came from the synthetic diner account used by the traffic generator.
- Every failed order was still written to the JWT Pizza database before the factory call, so those orders exist without a pizza JWT.
- Read-only traffic was healthy: 8,524 menu requests returned 200, and logins, logouts and franchise requests kept working.
- No support tickets or social media reports were raised, because no real customers were using the system.

## Timeline

All times are UTC.

**Lead-up**

- _2026-12-01 ~23:45_ (~16:45 MST): Chaos initiated from the JWT Pizza Factory vendor dashboard (status: `chaotic`). Chaos was expected sometime between 15:00 and 22:00 UTC on 2026-12-02 (8am to 3pm MST).
- _2026-12-02 14:46_: The traffic generator on my laptop stops sending requests. The laptop was probably asleep or offline.
- _14:54:40_: **No pizza orders** fires. The email goes unseen.
- _16:23 to 16:25_ and _16:45 to 16:47_: Traffic briefly resumes. The alert recovers at 16:24:40 and 16:46:40, then fires again at 16:40:40 and 17:02:40.
- _19:59:28_: Traffic resumes for good. **No pizza orders** recovers at 20:00:40.

**Incident**

- _20:05:19_: Last successful order.
- _20:06:11_: First failed order. The factory responds `{"message":"chaos monkey","reportUrl":"https://pizza-factory.cs329.click/api/support/*****/report/ons3yghp"}`, and jwt-pizza-service returns `500 Failed to fulfill order at factory` with that link as `followLinkToEndChaos`.
- _20:07:40_: **Pizza factory failures** and **Error-level logs** (`http`, `factory`) go to Pending.
- _20:08:40_: Both alerts fire and email the on-call engineer. **First alert notification.**
- _20:08 to 04:08_: Every order fails, about 70 per hour. Alerts stay firing. No acknowledgement.
- _2026-12-03 04:08_ (21:08 MST on 12-02): I come online and check status. The traffic log shows every order failing since 20:06.
- _~04:09_: I place one test order by hand. It fails with the same 500 and the same `followLinkToEndChaos` link.
- _~04:09:20_: I open the support link. The factory responds `{"message":"Problem resolved. Pizza is back on the menu!"}`. **Incident ends.**
- _04:09:29_: Three test orders return 200.
- _04:13:40_: **Pizza factory failures** returns to Normal.
- _04:14:40_: **Error-level logs** returns to Normal once the 5-minute window clears.

## Response

The alert emails went out at 20:08:40 UTC. I was the only person on call and did not see them, so nobody responded for 8 hours. There was no escalation path: no second notification channel and no backup responder.

When I did come online at 04:08 UTC, I worked through the incident with Claude Code (an AI assistant) helping. We:

1. Read the traffic generator log, which showed every order returning 500 since 20:06 UTC and menu requests still returning 200. That narrowed the failure to order creation.
2. Placed one order by hand to see the full error body. It returned `Failed to fulfill order at factory` and a `followLinkToEndChaos` URL pointing at the factory's support API. The same `reportUrl` appears in the factory error logs on the Pizza Dashboard (with the API key masked by the logger).
3. Opened the support link, confirmed the factory's "Problem resolved" response, and placed three test orders that succeeded.

The response was not slowed by diagnosis. It was slowed entirely by not seeing the alert.

## Root cause

The JWT Pizza Factory, an external dependency that every order passes through, was put into a chaos state by the vendor and rejected every order. JWT Pizza has no fallback for the factory, so a factory outage is a complete ordering outage.

The cause of the long duration was in our operations, not the code: alerts were delivered only by email to one person, with no escalation and no notification that would interrupt them.

## Resolution

Service was restored by reporting the problem to the vendor through the support URL the factory returned with each failure (`followLinkToEndChaos` / `reportUrl`). The factory confirmed with "Problem resolved. Pizza is back on the menu!" Recovery was confirmed three ways: test orders returned 200, the traffic generator's orders returned 200, and both firing alerts returned to Normal within 5 minutes. No JWT Pizza code or infrastructure change was needed.

To cut time to mitigation in half: act on the first alert. The fix was available from 20:06 UTC in every failed order response and in the factory logs, and took under a minute once someone looked. The alert descriptions already point at the factory logs. An escalation chain with phone notifications is the change that would have shortened this incident.

## Prevention

Related events with the same root cause (the factory as an unprotected single point of failure):

- **2026-12-01 18:54 UTC**: One order failed when the factory returned an empty body. jwt-pizza-service tried to parse it as JSON, threw `Unexpected end of JSON input`, and returned a 500. Because it was a single error, it stayed under the alert threshold, and nothing was changed.
- **Planned failures during testing**: The traffic script's "hungry diner" orders 22 pizzas, which the factory rejects. These are expected, so they were switched off for this test (`--no-hungry-diner`) to keep alerts meaningful.
- **2026-12-01 00:40 UTC chaos drill**: An internal chaos endpoint (`PUT /api/order/chaos/true`) made half of all orders fail. The Error-level logs alert fired after 2 minutes and resolved after the drill. Detection was proven then too. Acknowledgement was the untested part.

## Changes made

The alerts did trigger for this chaos, so no alert rules needed fixing afterwards. These are the changes I made to prepare for and detect this incident:

- **jwt-pizza-service**
  - Added an admin-only chaos endpoint, `PUT /api/order/chaos/:state`, that fails half of all orders, to test alerts on demand.
  - Added a `--no-hungry-diner` option to `scripts/generatePizzaTraffic.sh` so the planned factory failures don't trigger the alerts.
- **Grafana alerting** (folder `JWT Pizza`, evaluated every minute, notifying `JWT Pizza Email`)

  | Alert                              | Fires when                                                                      |
  | ---------------------------------- | ------------------------------------------------------------------------------- |
  | Pizza factory failures             | Factory rejects more than 20% of orders over 5 min (for 1 min)                  |
  | Pizza factory latency high         | Average factory time per order over 2 s (for 2 min)                             |
  | Endpoint latency high              | Average request latency over 2 s (for 3 min)                                    |
  | Error-level logs                   | More than 1 error log of a type (`http`, `factory`, `exception`, `db`) in 5 min |
  | CPU usage high / Memory usage high | Over 80% / 85% (for 5 min)                                                      |
  | Service not reporting              | No requests or no metrics for 5 min                                             |
  | No pizza orders                    | No orders in 10 min, which catches a stopped traffic generator                  |

- **Pizza Dashboard**: Added an errors row with error-level logs per minute by type, a panel of the error log lines, and a list of the JWT Pizza alerts with their current state.

## Action items

1. **Escalation that wakes someone up.** Set up Grafana IRM (OnCall) with the IRM mobile app and phone verification. Route the JWT Pizza alerts through an escalation chain: push notification, then SMS after 5 minutes, then a phone call. Keep email as a backup. Owner: me, before the next on-call period.
2. **Traffic that never sleeps.** Replace the laptop traffic generator with a Grafana Synthetic Monitoring multi-step check (log in, order, log out) or a scheduled job in AWS, so a factory outage is detected at any hour. Owner: me.
3. **Handle bad factory responses.** In `orderRouter.js`, handle a non-JSON or empty factory response as a factory failure (count it in `pizza_creation_failures`, log it at error level, return a clear 500) instead of crashing on `r.json()`. Owner: me.
4. **Runbook in the alert.** Add a short playbook to the Pizza factory failures alert description: check the Factory request logs panel, open the `reportUrl`, then confirm with a test order. This makes the fix obvious to any responder. Owner: me.
