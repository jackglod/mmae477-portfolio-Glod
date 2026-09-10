# Reflection — precision-sizing pass

## What changed since your first pass (00)

Since the first sizing pass, I replaced several rough component estimates with actual sourced components and verified their masses. I also corrected the battery to a 4S LiPo and updated the motor selection to the iFlight XING2 2207 2755KV. After updating the onboard components, the total vehicle mass became 541.86 g. Using the updated mass gave a much more realistic per-motor hover thrust requirement and allowed me to compare it against an actual motor thrust test.

## Your numbers

- Total onboard vehicle mass, W (g): 541.86 g
- Battery cell count (S): 4S
- Hover thrust needed per motor, T = W / 4 (g): 135.465 g
- Motor you're checking against (one of the README's 3 candidates, or your own from `00`): iFlight XING2 2207 2755KV
- That motor's max thrust at a matching cell count (g), and where you found it (name + link): 1321 g at 16.0 V using a 5.1 x 4.0 prop, from the iFlight XING2 2207 motor thrust data — https://www.getfpv.com/iflight-xing2-2207-motor-1855kv-2755kv.html
- Margin = T / max thrust (%): 135.465 / 1321 x 100 = 10.25%
- Does this clear the 35% target? (yes / no, and if no, what would you change): Yes. The required hover thrust is about 10.25% of the motor's listed maximum thrust, which is below the 35% target.

## Anything still hard to pin down

The main uncertainty is that the motor thrust data was measured using a 5.1 x 4.0 propeller, while the propeller selected for the drone is the Ethix S5 5 x 4 x 3. Because the propellers are not identical, the real maximum thrust and efficiency may be different from the published test value. Actual thrust will also depend on battery voltage and real operating conditions, so this should be checked again once the final propulsion setup is tested.
