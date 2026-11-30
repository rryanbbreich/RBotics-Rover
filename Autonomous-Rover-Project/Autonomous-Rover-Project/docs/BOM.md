# Bill of Materials

Status key: **Ordered**, **Planned**, **Have**, **Printed**

## Mechanical hardware

| Item | Qty | Use | Supplier | Price | Status |
|---|---|---|---|---|---|
| 625ZZ bearing, 5 x 16 x 5 mm (pack of 10) | 1 pack | Rocker, bogie and differential pivots | ManoMano | £9.99 | Have (arrived by 30 Nov) |
| M5 A2 socket cap kit (12/16/20/25 mm, nyloc + plain nuts, washers) | 1 kit | Pivot axles, brackets | Nuts of Chorley | £22.74 incl. delivery | Have (arrived 21 Nov) |
| M5 x 16 mm socket cap + M5 nyloc (from kit above) | 2 | Bogie pivots: bolt through bogie, nyloc in hex nut trap on rocker inner face | Nuts of Chorley kit | (in M5 kit) | Have (arrived 21 Nov) |
| M3 x 150 mm A2 threaded bar | 1 | Differential link rods (cut to length) | GWR Fasteners | £7.72 incl. delivery | Have (arrived 21 Nov) |
| Ball links for M3 rods (pair), M2 bolt through ball | 2 pairs (4 links) | Differential link rod ends | Inwood Models | £10.50 incl. delivery | Have (arrived 21 Nov) |
| M2 x 12 mm socket cap screw, A4 | 4 | Lower ball link to rocker lug (self-taps into 1.8 mm pilot) | Accu | £13.55 total for M2 order incl. delivery and VAT | Have (arrived 21 Nov) |
| M2 x 20 mm socket cap screw, A2 | 4 | Upper ball link to Diff_Bar end (2.4 mm clearance hole) | Accu | (in M2 order) | Have (arrived 21 Nov) |
| M2 nyloc nut, DIN 985, A2 | 4 | Retains Diff_Bar ball link screws | Accu | (in M2 order) | Have (arrived 21 Nov) |
| M2 x 5 mm flat washer, DIN 125, A2 | 4 | Under nyloc nuts on Diff_Bar | Accu | (in M2 order) | Have (arrived 21 Nov) |
| M2 x 14 mm socket cap screw (optional upgrade) | 2 | Lower ball links: 6 mm thread engagement in lug vs 4.1 mm with M2 x 12 | TBC | TBC | Planned (optional) |

| M3 heat-set insert (approx. 4.0 mm hole, 5-6 mm long) | 8 + spares | Lid screw columns in Body | TBC | TBC | Planned |
| M3 x 8 mm socket cap screw | 8 + spares | Front and rear lids | TBC | TBC | Planned |
| M3 x 12 mm socket cap screw + M3 nut | 2 + spares | Mast base to front lid (nuts under the lid) | TBC | TBC | Planned |
| M2 x 6 mm socket cap screw | 4 + spares | Camera Module 3 to mast head bosses (self-tap 1.8 mm pilot) | TBC | TBC | Planned |

## Drive

| Item | Qty | Use | Supplier | Price | Status |
|---|---|---|---|---|---|
| Waveshare N20 12 V 200 RPM gearmotor with Hall encoder (1:150, SKU 26377) | 7 (6 + 1 spare) | Wheel drive + odometry | Waveshare | $58.93 incl. shipping | Have (arrived by 30 Nov) |
| JST-ZH 6-pin 1.5 mm cable (e.g. SparkFun CAB-18081, ZH to breadboard) | 7 | Motor/encoder leads | TBC | ~£1.70 each | Planned |
| M1.6 x 4 mm screw (length TBC by clamp design) | 12 + spares | N20 gearbox face mounting holes (7.84 mm apart) | TBC | TBC | Planned |
| TB6612FNG dual motor driver | 3 | One channel per motor | TBC | TBC | Planned |

## Electronics and power

| Item | Qty | Use | Supplier | Price | Status |
|---|---|---|---|---|---|
| Raspberry Pi 5 (4 GB) | 1 | ROS 2, vision, navigation | TBC | ~£54 | Planned |
| Raspberry Pi Camera Module 3 | 1 | Vision | TBC | ~£24 | Planned |
| Pi 5 camera cable, 22-pin to 15-pin, ~300 mm | 1 | Camera to Pi 5, routed down the mast | TBC | TBC | Planned |
| Raspberry Pi Pico | 1 | Motor PWM, encoders, battery monitoring | TBC | TBC | Planned |
| 3S LiPo, 1500-2200 mAh | 1 | Main battery | TBC | TBC | Planned |
| 3S to 5 V / 5 A buck converter | 1 | Pi 5 supply | TBC | TBC | Planned |

## Printed parts

| Part | Qty | Material | Status |
|---|---|---|---|
| Bearing fit test block | 1 | PLA | Printed, awaiting bearings |
| Rocker_L / Rocker_R | 1 each | PLA (PETG if available) | Designed |
| Bogie_L / Bogie_R | 1 each | PLA (PETG if available) | Designed |
| Diff_Bar | 1 | PLA (PETG if available) | Designed |
| Wheel (PLA, grousers) | 6 | PLA | Designed (fallback; TPU tyre version pending approval) |
| Pivot spacers (5.5 ID x 7.5 OD) | ~8 | PLA | Planned |

Rocker bogie-pivot holes include an M5 hex nut trap (8.3 mm AF x 5 mm deep) on the body-side face, because the 2 mm rocker-to-body gap leaves no room for a protruding nut.

Print settings for structural parts: 0.4 mm nozzle, 0.2 mm layers, 4 walls, 30-40% infill. Bearing seat and bolt hole fits set by `fit_seat` and `fit_clear` after the test print.
