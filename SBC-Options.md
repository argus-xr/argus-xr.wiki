# Reason for this page
The VR kit will likely be a lot better (reprojection and basic untethered apps) and more convenient (central point for controllers to connect to) if the headset contains a fairly powerful SBC. We still have to decide what SBC to aim for. Note that people who mainly care for tethered use can probably go with cheaper, less powerful devices.

# Options:
Our main choice is simple: x86/x64, ARM or "Other" (RISC-V?).
The benefit of x86/x64 is that it allows regular games to run and is basically a PC in every sense, though it will likely need to run Linux for efficiency.
The benefit of ARM is that it could possibly run some form of Android and maybe play Quest games, though actually getting those games on it in official ways might be tricky until we're established.

## x86/x64 options
### Udoo Bolt V8
This is what Atmos planned to use. I's pretty huge (12x12 cm) and doesn't come with any RAM built in, but this also means the RAM can be extended to whatever amount you want. We can probably make it fit, though the headset will be huge, and this thing costs $418. Since one of the draws of open-source projects is often price, we might want to find something cheaper. It has an AMD Ryzen Embedded V1605B, with a Passmark score of 7124, coming close to a modern midrange CPU. Pretty beastly for something this size. The graphics unit is a Vega 8, with a Passmark score of 1737. A GTX 1060, for comparison, scores 9096. This board won't be doing any serious gaming, though it could run games that are tailor-made for it. That sort of game would often be found on the Quest, built for Android.

### Udoo Bolt V3
A cheaper version of the V8, with an AMD Ryzen Embedded V1202B. Its Passmark score is 4447, making it about half as fast as a modern midrange CPU. The graphics unit is a Vega 3, with a Passmark score of 1065.

## ARM options
These boards can't be directly compared to x86 boards, so I'll use Geekbench for them. Geekbench v5 gives the Ryzen 5 1600X a score of roughly 5000, while Passmark gives it 13203, so I'll treat 1 Geekbench v5 point as 2.64 Passmark points.
### Odroid N2
A $80 board with a huge passive heat-sink that keeps it down to 73 degrees at full power in a 35 degree C room. It's cheap, it's quiet (useful on a headset) and has 4 GB of RAM, which should be enough for basic stuff. It's hard to compare its performance to the x86 options. It's 90x90x17 mm. It gets a geekbench v5 score of 990, which would be equivalent to 2614 on Passmark, making it a fair bit slower than the Udoo Bolt V3. It's still reasonable for the price and size, though.

### ROCKPro64
Another $80 board (if you go with 4GB), that's slightly slower than the N2 according to [this review](https://androidpctv.com/comparative-amlogic-s922x/) where the s922x is the N2 and the rk3399 is the ROCKPro64. It is somewhat longer and thicker but narrower, at 133x80x19 mm.

### HardRock64
Announced at FOSDEM 2020, the HardRock64 looks to be basically a ROCKPro64 scaled down to the size of a Raspberry Pi. The specs will likely be identical to the ROCKPro64 as a result. Currently, Pine64 is looking at ~$55 for the 4GB model, and have a tentative release date of April 2020. They have noted that it will likely run hot, and that a heatsink is "pretty much mandatory", however. [More information on their announcement blog post](https://www.pine64.org/2020/02/03/fosdem-2020-and-hardware-announcements/).