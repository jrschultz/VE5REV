---
title: Fatty Deluxe
date: 2026-12-04 06:00:00 -0600
categories: [ham radio,builds,EFHW]
tags: [EFHW,transformer]
---

![FD](/assets/FattyDeluxe/FattyDeluxe.webp)

Colin, MM0OPX, did a pile of research into EFHW cores. He concluded that the 2643251002 (Size: 1.540” Dia (39.12mm) OD.) core was the efficiency champ & affectionately known as the "Fatty 43." He took the testing to the next level and stacked two of them together. His complete testing data can be seen in [this spreadsheet](https://docs.google.com/spreadsheets/d/1OCBE5aVc_kkPXRaPDy-xGL7LLEAjUilN/edit?gid=775856149#gid=775856149). It is this double stacked version that caught my attention for the low band peformance such that I am calling this configuration the "Fatty Deluxe!"

## 💫 Performance

The double-stack build configuration for the following data is 14/2 turns, wide spacing with 100pF capacitor.

From Colin's Testing Data:

| **Band** | **dB Loss** | **% efficiency** |
| 160M | -0.17 | 96.16% |
| 80M  | -0.24 | 94.62% |
| 40M  | -0.26 | 94.19% |
| 20M  | -0.36 | 92.04% | 

## 🛠️ My Build
  
I decided to go with a 64:1 (16/2) configuration instead of the 49:1 that Colin made as my build will be a temporary antenna, slung lower to the earth than optimal. I also used a 100pF capacitor (CC45SL3FD101JYNNA). I put it in a project box and snugged up everything with a little slice of pool noodle.

 ![FD](/assets/FattyDeluxe/FattyDeluxe-04.webp)

 ![FD](/assets/FattyDeluxe/FattyDeluxe-03.webp)

 ![FD](/assets/FattyDeluxe/FattyDeluxe-02.webp)

 ![FD](/assets/FattyDeluxe/FattyDeluxe-01.webp)

## ⚡ The Antenna

I decided to use this for a 80M EFHW to see how the double stacked cores would perform. I cut a .05λ piece of wire for a counterpoise. The main radiating wire is cut from the 5 billion foot spool of cable our club salvaged. I setup the military mast and hoisted the transformer and the 1:1 choke (type 31) to about 20' or so. I ran the other end of the wire out to the fishing pole mast, tied it on with a wire tie and jammed it in a shrub to keep it taught.
 
![FD](/assets/FattyDeluxe/FattyDeluxe-11.webp)

![FD](/assets/FattyDeluxe/FattyDeluxe-10.webp)

![FD](/assets/FattyDeluxe/FattyDeluxe-07.webp)

## 🤓 Testing

I calibrated the Nano VNA with the 50' of coax in place. Here are the scans:

### 80M

![FD](/assets/FattyDeluxe/FattyDeluxe-12.webp)

The Icom IC-705 concurred:

![FD](/assets/FattyDeluxe/FattyDeluxe-08.webp)

### 40M

![FD](/assets/FattyDeluxe/FattyDeluxe-13.webp)

The initial observations are that it's a rather high Q build with narrow bandwidth! The higher band harmonics were all hot garbage so I didn't include scans of them. But here is 80M-10M just for fun:

![FD](/assets/FattyDeluxe/FattyDeluxe-09.webp)

### 80M-10M

![FD](/assets/FattyDeluxe/FattyDeluxe-05.webp)

## 🧐 Verdict 

For CW/Digi on 80M, it's pretty swell. But that's about it. This puppy is just too narrow for a resonant EFHW (not to mention pretty much no harmonics north of 40M). We're going from 1.3:1 at 3.5MHz to almost 5:1 by 3.7MHz!🤯 This is just not ideal for an EFHW, unless your sole purpose was JS8Call or FT8 or CW. 

40M was likewise pretty narrow. It was ~2.6:1 at its worst, which is usable, but just not that great as an all rounder. 

No doubt on these resonant frequencies that this double stacked build will be highly efficient. But for portable use with no tuner, the juice ain't worth the squeeze. 

**Next Steps:**

🔷 Try pulling two secondary turns out and dropping it down to the good ol' 49:1 ratio to see what that does

🔷 Use a random wire end fed build instead (like 148'). It seems like the harmonics are never right with the low bands anyways, so if you need to use a tuner, you might as well just tune your life away on an EFRW instead.

![FD](/assets/FattyDeluxe/FattyDeluxe-06.webp)

73 de VE5REV
