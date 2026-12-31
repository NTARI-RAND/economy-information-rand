# Study plan: can a platform rely on devices that it does not own?

**Tier 2 study plan · Economy & Information · Running on the Substrate**  
**Draft:** 2026-12-30 · **Author:** Jodson Graves  
**Builds on:** [Pricing compute by the kilowatt-hour](https://github.com/NTARI-RAND/economy-information-rand/pull/6)  
**Standard cited:** [Janus Facing Architecture](https://github.com/NTARI-RAND/Janus/blob/3b38a5e/janus-facing-architecture.md) (JFA), `main` at `3b38a5e`

## Why

No single host may be able to stop the network (JFA, Line 11). So a platform that runs on other people's devices must know how often they fail to finish their work. Our first note tested one day, which cannot show that.

## Question

**Over six months, do our devices finish their tasks on time, and how much electricity does each task need?**

Volunteer computing projects take the place of the platform: they send tasks to our devices, which they do not own.

## What we measure

We use two old phones and one tablet that have no other use. Every day, we record the tasks that they receive, start and finish on time, and their electricity use. One project sends all three the same type of task, so we can compare them.

For each month, we report: tasks finished on time, days with a finished task, electricity per task, electricity in standby, and the price at the local rate with a 10%, 30% and 50% markup.

## What the trial month showed

Both phones have the same type of processor and started on the same day. The tablet joined later.

| 3 to 29 December 2026 | Phone A | Phone B |
|---|---:|---:|
| Tasks that never started | 47 | 9 |
| Tasks that started | 116 | 33 |
| Started tasks that finished on time | 115 (99%) | 29 (88%) |
| Days with a task finished on time | 24 of 27 | 11 of 27 |

Some tasks never started because the phone had received more than it could finish in time. They used almost no electricity, and a platform could send them to another device. So we count them apart.

## How we will judge the results

We set these limits before the study starts:

1. **A device is reliable** if, in every month, it finishes on time at least 90% of the tasks that it starts.
2. **A price per kWh does not fit the work** if, in most months, the same task needs over 20% more electricity on one device than on another.
3. **Standby matters for the price** if it uses more than 20% of a device's electricity.

## Rules

- **Period:** 1 January to 30 June 2027. Results come in April and July, after the first note and this plan are approved.
- **Electricity:** each phone and the tablet get a USB power meter, which leaves out the charger's loss. Until then, we use estimates, and we do not judge points 2 and 3 above. A one-hour pause each month shows the standby.
- **Daily data:** the devices have no other use, so it shows nothing about people. We publish it too, under neutral names.
- **Changes:** we report every change to a device or its settings.
- **One addition:** once our team of volunteer reviewers is assembled, we will add one more variable. It is secret until then, and we will describe it in this plan before we measure it.
- **Others can join** with their own devices. We publish no names, and only monthly totals for devices in daily use.

## Limits

The study covers one home and three small devices. Devices in daily use may be less reliable. The tasks are volunteer work, so the study cannot show what buyers would pay. In July, the federation decides if it stops, continues or grows.

---

*This plan was written by Claude (Anthropic) at the direction of the author. Licensed under the [GNU Affero General Public License, version 3 only](../../LICENSE) (AGPL-3.0-only), under governance registry Entry 9.*
