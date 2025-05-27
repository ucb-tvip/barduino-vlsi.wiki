


## Clocks

The Barduino has one primary clock `clock` which is running at a frequency of 40 MHz.
It also has 2 peripheral clocks for serial tilelink and jtag: `tl_clock` and `jtag_TCK`. clock and tl_clock have an uncertainty of 0.1 ns, while jtag_TCK has a 1 ns uncertainty.


# Synthesis

Synthesis results are clean. The read_sdc commands all completed without any errors.

# Place and Route

Here is the floorplan after place and route

<img width="338" alt="Screenshot 2025-05-27 at 12 31 49 PM" src="https://github.com/user-attachments/assets/7d344ffa-95da-4230-8d1f-e5a66a6d9e5c" />

## Timing

### Setup

<img width="837" alt="Screenshot 2025-05-27 at 12 58 31 PM" src="https://github.com/user-attachments/assets/ac5b479d-9446-4719-8e48-7279b5fd3dcd" />

Setup timing is clean, all paths are passing. It is also clean in the slow-slow corner.

### Hold

<img width="840" alt="Screenshot 2025-05-27 at 1 09 04 PM" src="https://github.com/user-attachments/assets/902dfe83-6a91-485a-9762-d507b6ff078d" />

There is one path violating hold timing with -42810 ps of negative slack. This is the only failing path in the fast-fast corner.

<img width="688" alt="Screenshot 2025-05-27 at 1 17 50 PM" src="https://github.com/user-attachments/assets/da9843dc-f1fc-40ee-8709-4adce599a1af" />


<img width="487" alt="Screenshot 2025-05-27 at 1 12 27 PM" src="https://github.com/user-attachments/assets/02a9a334-56b3-49bc-b3f0-2133cb6e6470" />

It appears to be a documented issue. Since it is a PoR path it can be safely disregarded 



## Power

From the power reports, the total power consumed by the design is 68.48 mW. 

| Power Type            | Value (mW)     | Percentage   |
|-----------------------|----------------|--------------|
| Total Switching Power | 36.23745129    | 52.9134%     |
| Total Leakage Power   | 0.10487663     | 0.1531%      |
| **Total Power**       | **68.48439376**|              |


### Power by Category

| Category           | Internal Power (mW) | Switching Power (mW) | Leakage Power (mW) | Total Power (mW) | Percentage (%) |
|--------------------|---------------------|------------------------|---------------------|------------------|----------------|
| Sequential         | 14.46               | 3.707                  | 0.05088             | 18.22            | 26.61%         |
| Macro              | 9.919               | 4.52                   | 0.02491             | 14.46            | 21.12%         |
| IO                 | 0                   | 0                      | 1.461e-09           | ≈0               | ≈0%            |
| Physical-Only      | 0                   | 0                      | 2.93e-05            | ≈0               | ≈0%            |
| Com


### Power by Voltage Rail

| Power Rail | Voltage (V) | Internal Power (mW) | Switching Power (mW) | Leakage Power (mW) | Total Power (mW) | Percentage (%) |
|------------|--------------|---------------------|------------------------|---------------------|------------------|----------------|
| VDDA       | 3.3          | 1.918               | 0.5604                 | 0.0001059           | 2.479            | 3.62%          |
| VDD        | 1.8          | 24.47               | 31.77                  | 0.1045              | 56.35            | 82.28%         |
| VDDIO      | 3.3          | 5.755               | 3.903                  | 0.000259            | 9.658            | 14.1%          |

### Clock Domain Power

| Clock Name | Internal Power (mW) | Switching Power (mW) | Leakage Power (mW) | Total Power (mW) | Percentage (%) | Toggle Rate |
|------------|---------------------|------------------------|---------------------|------------------|----------------|-------------|
| tl_clock   | 0.09549             | 0.0873                 | 2.943e-05           | 0.1828           | 0.267%         | 10 MHz      |
| jtag_TCK   | 0.07801             | 0.08882                | 3.077e-05           | 0.1669           | 0.244%         | 8 MHz       |
| clock      | 1.509               | 2.966                  | 0.002372            | 4.478            | 6.54%          | 80 MHz      |
| **Total**  | **1.683**           | **3.142**              | **0.002432**        | **4.828**        | **7.05%**      | —           |


The leakage hotspot for this design is the L2 Sram Block, it has a 22.9 μW leakage


## Area


