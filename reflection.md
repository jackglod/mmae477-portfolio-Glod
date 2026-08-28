# Reflection — precision-sizing pass

## What changed since your first pass (00)

In my first sizing pass, I used rough mass and cost ranges for most of the components. For this pass, I replaced those estimates with specific parts and their published masses and prices. I also tightened the motor selection to the iFlight XING2 2207 2755KV so that the motor matches the 4S battery used in the build and has documented thrust data at a matching voltage. After correcting the onboard mass calculation and excluding the handheld RC transmitter, the total onboard vehicle mass is 541.86 g.

## Your numbers

- Total onboard vehicle mass, W (g): 541.86 g
- Battery cell count (S): 4S
- Hover thrust needed per motor, T = W / 4 (g): 541.86 / 4 = 135.47 g
- Motor you're checking against: iFlight XING2 2207 2755KV
- That motor's max thrust at a matching cell count (g), and where you found it (name + link): 1321 g at 16.0 V using a 5.1 x 4.0 propeller. Source: Thingbits iFlight XING2 2207 Prop Test Report
- Margin = T / max thrust (%): (135.47 / 1321) x 100 = 10.25%
- Does this clear the 35% target?: Yes. The calculated margin is 10.25%, which is below the 35% target and leaves substantial thrust headroom above the thrust required for hover.

Source link: https://www.thingbits.net/products/iflight-xing2-2207-unibell-fpv-brushless-motor

## Anything still hard to pin down

The published thrust test does not use the exact same propeller as my build. My selected Ethix S5 propeller is a 5 x 4 three-blade propeller, while the closest published test uses a 5.1 x 4.0 propeller. Because the diameter and pitch are very close, I used that test as the closest available comparison. Actual thrust may differ slightly due to propeller geometry, battery voltage under load, and real operating conditions.
