# Pricing compute by the kilowatt-hour: a test with our own machines

**Tier 2 research note · Economy & Information · Running on the Substrate**  
**Filed:** 2026-12-30 · **Author:** Jodson Graves  
**Standard cited:** [Janus Facing Architecture](https://github.com/NTARI-RAND/Janus/blob/3b38a5e/janus-facing-architecture.md) (JFA), `main` at `3b38a5e`

## Summary

A platform on the substrate runs on computers that it does not own. So it needs a fair price for the work that those computers do. Cloudy, the substrate's frontend, has a pricing rule for this: the buyer pays for the electricity that the work uses, plus a markup that the computer's owner chooses.

We tested this rule with our own machines: three computers, one laptop and two old phones. We measured the power of the three computers, estimated the rest, and used the residential electricity rate in Louisville, Kentucky.

If all six machines worked at full load day and night, they would use about 254 kWh in 30 days. The owner would be paid:

| Markup | In 30 days | In a year |
|---|---:|---:|
| 0% (power cost only) | $29.17 | $354.86 |
| 10% | $32.08 | $390.34 |
| 30% | $37.92 | $461.31 |
| 50% | $43.75 | $532.28 |

This is a ceiling, not a forecast. Real machines do not work at full load all the time.

Three results matter for the pricing rule:

1. **The amounts are small.** Even a 50% markup adds less than $15 in 30 days for all six machines together.
2. **The rule pays for power, not for work.** Two of our computers did the same job at almost the same speed, but one used 41% more energy. Under the rule, with the same markup, its owner would be paid 41% more.
3. **The rule does not say if idle power counts.** For our three computers, that choice changes the price by 31%. That is as much as a 30% markup.

## Terms used here

- **Watt (W).** How fast a machine uses energy at one moment.
- **Kilowatt-hour (kWh).** The unit on a power bill. A machine that draws 100 W for 10 hours uses 1 kWh.
- **Owner.** The member whose computer does the work. Cloudy calls this member the *producer*.
- **Markup.** What the owner adds to the power cost, as a percentage of that cost. Cloudy calls this the *margin*. In accounting, a margin is usually a share of the price, so this note says markup.
- **Full load.** All processor cores are busy.
- **Idle.** The machine is on, but it has almost nothing to do.

## What we measured

On 2026-12-30 we put the three computers at full load for 60 to 90 seconds. All three are connected to one battery backup unit (UPS), which reports its output power. We stopped the computers one after the other, and each stop showed how much power that computer had added.

| State | Power |
|---|---:|
| All three almost idle | 66 W |
| Desktop A (6 cores) at full load | +46 W |
| Desktop B (6 cores, 12 threads) at full load | +68 W |
| Workstation (6 cores, 12 threads) at full load | +97 W |
| **All three at full load** | **277 W** |

As a second check, we read the energy counters inside two of the processors. They showed 63 W for Desktop B and 73 W for the workstation. These numbers are lower than the UPS numbers because they leave out the rest of the computer.

The test also gave a warning. The workstation's processor reached 93 °C, and its limit is 100 °C. That computer needs better cooling before it can work like this day and night.

## What we estimated

- **The laptop: 74 W.** We did not get a usable measurement. We use the average load figure from a published review of the same model with a faster processor. If the true number is between 60 W and 85 W, the total at a 10% markup is between $30.81 and $33.08 in 30 days.
- **The two phones: 1.4 W together.** They do volunteer computing (BOINC). We estimate their energy from the work that they report, with 0.6 W for each busy core and 0.3 W for the rest of each phone. Those two numbers are assumptions.

## The electricity rate

Louisville Gas and Electric's residential rate has been [$0.11499 per kWh](https://lge-ku.com/sites/default/files/media/files/downloads/LGE-Electric-Rates-083126.pdf) since 2026-09-01 (Sheet No. 5). We used only this energy charge.

We left out the service charge of $0.48 a day, because the owner pays it with or without this work. We also left out taxes and the [monthly adjustments](https://lge-ku.com/regulatory/rates-and-tariffs). With the adjustments for December 2026, the rate is about $0.119, and every amount in this note would be about 3% higher.

## What the work is worth

The rule is:

> Price = electricity rate × power draw while running × run time × (1 + markup)

For 30 days at full load, it gives:

| Machines | Power | Energy | Power cost | With 10% | With 30% | With 50% |
|---|---:|---:|---:|---:|---:|---:|
| Three computers (measured) | 277 W | 199 kWh | $22.93 | $25.22 | $29.80 | $34.39 |
| Laptop (estimate) | 74 W | 53 kWh | $6.13 | $6.74 | $7.96 | $9.19 |
| Two phones (estimate) | 1.4 W | 1 kWh | $0.11 | $0.13 | $0.15 | $0.17 |
| **All six** | **352 W** | **254 kWh** | **$29.17** | **$32.08** | **$37.92** | **$43.75** |

The amounts are rounded, so a column can differ from its total by one cent.

Today only the two phones do this kind of work. With these markups, their work is worth 13 to 17 cents in 30 days.

## What the owner keeps

The markup is the owner's whole gain only if the machines are switched on just for this work. A computer that already runs all day costs less extra, because its idle power is already on the bill. For our three computers, idle power costs $5.46 in 30 days.

| Markup | Gain if all machines are switched on for this work | Gain if the three computers run anyway |
|---|---:|---:|
| 10% | $2.92 | $8.38 |
| 30% | $8.75 | $14.21 |
| 50% | $14.58 | $20.05 |

These gains are for 30 days and all six machines. They do not include wear, cooling, the network connection or the owner's time, so the real gain is smaller.

**A platform fee can use up a small markup.** As an example only: if a fee took 10% of the owner's price, an owner with a 10% markup would lose $0.29 in 30 days in our example. With that fee, the markup must be at least 11.1% to cover the power.

## The same job on three computers

We then gave the three computers the same job and measured their speed. The job was to encrypt data. This table shows what it would cost to encrypt 1,000 terabytes. It counts only the extra power above idle.

| Computer | Speed | Time | Energy | Power cost | With 10% | With 30% | With 50% |
|---|---:|---:|---:|---:|---:|---:|---:|
| Desktop A | 16.6 GB/s | 16.8 h | 0.78 kWh | 8.9¢ | 9.8¢ | 11.6¢ | 13.4¢ |
| Desktop B | 25.8 GB/s | 10.8 h | 0.73 kWh | 8.4¢ | 9.2¢ | 10.9¢ | 12.6¢ |
| Workstation | 26.1 GB/s | 10.7 h | 1.03 kWh | 11.9¢ | 13.0¢ | 15.4¢ | 17.8¢ |

Desktop B and the workstation need almost the same time. But the workstation uses 41% more energy, so its price is 41% higher at the same markup. With a 10% markup, the workstation costs the buyer slightly more than Desktop B with a 50% markup. So the choice of computer can matter more than the choice of markup.

## Does idle power count?

The rule uses the computer's "power draw while running". That can mean two things:

- **The whole draw.** For our three computers this is 277 W, or $22.93 in 30 days at cost.
- **Only the extra draw that the work causes.** This is 211 W, or $17.46.

The owner states the power draw, and nothing checks it, by design. So two honest owners with the same computer could state different numbers. The whole draw also raises a second question: if two jobs run at the same time, does each one pay for the whole computer?

## How this fits the JFA

- The dollar amounts measure cost. They apply where a trade settles in dollars, under escrow (Line 10).
- They do not set a value for any community's credit. Each community keeps its own unit (Line 3), and credit is never redeemable for national currency (Line 2).
- The owner chooses the markup. This note does not propose a fixed price or a limit.

## Limits

- Full load lasted 60 to 90 seconds, not days. Over a longer time a computer can get hotter, and its speed and power can change.
- The UPS readings moved by a few watts from second to second, so we used averages. The power that the UPS itself uses is not included.
- We assume that only the three computers were on the UPS. If a small device such as a router was also connected, the 66 W and the 277 W are a little too high. The power that each computer added does not change.
- Power and speed come from two tests, about an hour apart, with the same program. Other work ran on Desktop B during the second test, so we used only its four undisturbed runs out of nine.
- The test used the processor only. Jobs that use memory, disks or graphics chips can give other results.
- This is one city and one rate.

## Questions for #federation-economy-information

1. Should a platform suggest a starting markup to new owners: 10%, 30%, 50% or none?
2. Does "power draw while running" mean the whole draw or only the extra draw? And what does each job pay when two jobs run at the same time?
3. Should an offer also show how much work the computer does with each kWh, for example as the price of one standard job?
4. Should owners check a computer's temperature at full load before they offer long jobs?

## Method and ethics

The measurements, the calculations and this text were made by Claude (Anthropic) at the direction of the author. The tests ran on our own machines at the lowest priority, and the other services on them kept running. No member's computer, account or personal data was used. This note leaves out the names, makes and network details of the machines on purpose.

The test program is part of [OpenSSL](https://docs.openssl.org/3.5/man1/openssl-speed/), which is free. To repeat the test on a Linux computer, run this command and read the power from a meter or a UPS:

```
nice -n 19 openssl speed -evp chacha20 -multi "$(nproc)" -seconds 60 -bytes 16384
```

---

*Licensed under the [GNU Affero General Public License, version 3 only](../../LICENSE) (AGPL-3.0-only), under governance registry Entry 9.*
