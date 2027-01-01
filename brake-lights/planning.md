 - Mechanical said the chain guard (the thing the brake light is attached to) will not change much, so measure that, choose some red LED's, and get started on an FPC to take the place of those messy LED strips. - Luca's comment
 - FSAE relevant rules:
 - - T.3.4 Brake Light Section
 - - T.3.4.1 The vehicle must must have a brake light that is clearly visible from the rear in very bright sunlight.
  - - T.3.4.2 The brake light must be: red in color on a black background; rectangular, triangular or near round shape with a minimum shining surface of 15cm^2; mounted between the wheel centerline and driver's shoulder level vertically and approximately on vehicle centerline laterally
  - - T.3.4.3 When LED lights are used without a diffuser, they must not be more than 20 mm apart.
  - - If a single line of LEDs is used, the minimum length is 150 mm.


# Candidate LEDs
https://www.digikey.com/en/products/filter/led-color-lighting/125?s=N4IgjCBcoMwOxVAYygMwIYBsDOBTANCAPZQDaIMAnAKwBMYlIAuoQA4AuUIAyuwE4BLAHYBzEAF9CANkbQQKSBhwFiZEABYADJSoxmbTpB79hYySGrUIchUryESkcrUoAOSmASEYm%2Bur3ScO4BIHBgmtSaIIRwcBFeoa7hUTGu8CFBUjAh6uqUUmnRoTQw1EVwlHDqZYRp-ikgdaVFTVItMLk5eQVttepw1K4tea41jVZSDaPqLi3UlOq9jVJgUuotWXC0Rbn5oy1u-kUevlMFMK7rhB4MITf5x-4XO92U29fUA0PXa5pLlPkskVwmA8g1wpYPC9KpoQuEsp5gX8ggkwOF-GUWCAOFxeIJRBJCAx3Ih5GgsPZVE4QFEmOJ6UA 


GR JTLPS1.23-G7H4-45-1-150-R33
- https://www.digikey.com/en/products/detail/ams-osram-ag/GR-JTLPS1-23-G7H4-45-1-150-R33/16820467 
- Active product, non-bulk ordering
- Cheap unit price, $0.33 per unit
- Red, 620nm wavelength
- 2.2V at 150mA
- 74 lm/W
- https://jlcpcb.com/partdetail/C17189008 Also on JLC, which is where the flexible PCB is ordered

Latest connection comment:
- Brake light is low side switched from VCU right now, so just need to give a positive and negative connection and appropriate constant current circuit or series resistors

# V1.1 Notes
Following input from Luca, power to the configuration is controlled by a high side switch configuration rather than the originally planned low side switch. The rail is calculated from its max, 13.8V.

From work done on paper:
13.8V/2.2V ~= 6 LEDs per set
V(set) = 6*2.2V = 13.2V
R(set) = 13.2V/0.15A = 88ohm ~= 100ohm resistor on each set
2A (goal current draw) => 2A/0.15A ~= 12 LED sets, actual is 13.33 sets

4 lines of 3 sets each, 72 LEDs total

Pull up resistor:
Only value I didn't know how to calculate, got an estimate while researching and found this site: https://techweb.rohm.com/product/transistors-diodes/transistors/27412/
For a 12V line, they recommended 10k - 100k ohm, so I'll go in the middle and pick 50k ohm.

ao3400 - alt p-type
  - turns out this is an n-type, but the actual ideal alternate seems to be the AO3401A
  - 4A, 30V should be significantly more than necessary providing the necessary buffer to prevent overheating

RC0603FR-07100RL - 100ohm resistor
ERJ-2RKF4992X - 50kohm resistor