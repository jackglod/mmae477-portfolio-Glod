# Reflection — precision-sizing pass

In my first sizing pass, I used rough mass and cost ranges for most of the components. For this pass, I replaced those estimates with specific parts and their actual published masses and prices. I also changed the motor selection to the iFlight XING2 2207 1855KV so that I could use a 6S-compatible motor with documented thrust data. The updated component masses gave a total onboard vehicle mass of 1073.36 g.


## Your numbers

- Total onboard vehicle mass, W (g): 1073.36 g
- Battery cell count (S): 6S
- Hover thrust needed per motor, T = W / 4 (g): 268.34 g
- Motor you're checking against: iFlight XING2 2207 1855KV
- That motor's max thrust at a matching cell count (g), and where you found it (name + link): 1436 g at 24 V (6S) using a 5.1 x 4.0 propeller — Thingbits iFlight XING2 2207 product/test data: [source link]
- Margin = T / max thrust (%): (268.34 / 1436) x 100 = 18.7%
- Does this clear the 35% target?: Yes. 18.7% is below the 35% target, leaving sufficient thrust headroom above the thrust required to hover.

Source link: https://www.thingbits.net/products/iflight-xing2-2207-unibell-fpv-brushless-motor
## Anything still hard to pin down

The exact motor performance with my selected propeller is still somewhat uncertain because published thrust tests do not necessarily use the exact same propeller as my build. I used documented thrust data from a 6S test with a similar 5-inch propeller as the closest available comparison. Actual thrust may vary depending on the final propeller, battery voltage under load, and vehicle conditions.

