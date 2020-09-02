Status: Complete ✔️

![Linear SV](https://i.imgur.com/0PjeJ2H.png)

## Purpose

Creates a linear change of velocity over a specified timespan with n points. It can also handle negative values as well.

## Example

It can create a linear change from 0.5x to 2.0x over the timespan of offset 500ms to 1500ms, while placing 10 intermediate points, which would result in following:

| Time     | 500   | 600   | 700   | 800   | 900   | 1000  | 1100  | 1200  | 1300  | 1400  | 1500  |
| -------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Velocity | 0.50x | 0.65x | 0.80x | 0.95x | 1.10x | 1.25x | 1.40x | 1.55x | 1.70x | 1.85x | 2.00x |

Refer to the image at the top of the page for the settings used in iceSV to create that specific effect. Please note, that the final SV does not count towards the 10 intermediate SV count.

