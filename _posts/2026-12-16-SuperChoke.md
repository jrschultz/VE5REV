---
title: Super Choke
date: 2026-12-16 06:00:00 -0600
categories: [ham radio,builds,chokes]
tags: [chokes,choke,baluns]
---

![SuperChoke](/assets/SuperChoke/SuperChoke-00.webp)

In my [last post on chokes](https://jrschultz.github.io/VE5REV/posts/Chokes/) I learned a lot about stopping common mode current. We did a bunch of testing and we built some pretty darn good ones for our club use. We limited our testing to one kind of core at a time. But what happens if you use *two* cores?

## 🦸 Super Choke

Enter the Super Choke! It's basically two different types of ferrite mixes put together in series. I wanted to know if their powers combined would give more choking performance. 

I put my two DIY chokes back to back. One was an FT-140 43 and the other was a 1.142" mix 31. They both were wound with 12 turns of RG-316 coax. I hooked them up to the Nano VNA and quickly learned that, yep! This works!

![SuperChoke](/assets/SuperChoke/SuperChoke4331.webp)

![SuperChoke](/assets/SuperChoke/SUPERCHOKE.webp)

## 🤓 Testing 

My QTH choke that I made previously was an FT-240 31 that I wrapped a coax jumper (RG-8x?). It did pretty well. So I took it apart and tried using RG-316. There is way better performance with cores the closer the wire gets. So the RG-316 did great right off the hop. I experimented with different turn counts to establish a baseline for that core:

### 🔷 10 Turns

![SuperChoke](/assets/SuperChoke/316-31-10T.webp)

### 🔷 12 Turns

![SuperChoke](/assets/SuperChoke/316-31-12T.webp)

### 🏆 14 Turns

![SuperChoke](/assets/SuperChoke/316-31-14T.webp)

🦸 **14 Turns was the champ**

I tried winding other mixes and configurations to try to pair with it.

### 🔷 Type 61

I had an FT-140 in type 61 so I gave it a shot with 12 turns.

![SuperChoke](/assets/SuperChoke/Type61.webp)

![SuperChoke](/assets/SuperChoke/316-61-12T.webp)

As expected, the low bands were not great but the top end was really good.

### 🔷 Type 43 Binocular

I had these little 43 mix beads (2643102402) in stock, so I tried them individually and as a faux binocular core. I used 1 meter of coax and just kept winding until I couldn't put any more in. I've noticed that type 43 in that bead geometry has super crazy low band blocking.

![SuperChoke](/assets/SuperChoke/Type43Bino.webp)

![SuperChoke](/assets/SuperChoke/316-43-BINO-1M.webp)

### 🔷 Type 43 Fatty

Next up was our friend the Fatty. And just like the binocular, it has that characteristic low end dip. I had previously measured this core as seen here:

![SuperChoke](https://jrschultz.github.io/VE5REV/assets/Chokes/1_1T43-FATTY.jpg)

Using 2m of coax, I wrapped the 31 with 14 turns and the Fatty with 12 turns.

![SuperChoke](/assets/SuperChoke/SuperChoke31Fatty.webp)

![SuperChoke](/assets/SuperChoke/SUPER-CHOKE-FIN.webp)

This has pretty stellar results, especially for the low bands. 

### 🔷 FT-140 43

When our club built chokes, we built them on this core. This was that measurement of the FT-140 43 core by itself:

![SuperChoke](https://jrschultz.github.io/VE5REV/assets/Chokes/TYPE43-COAX.webp)

And this is the Super Choke with both cores in series:

![SuperChoke](/assets/SuperChoke/SuperChokeFT14043.webp)

![SuperChoke](/assets/SuperChoke/SUPERCHK-FT14043.webp)

### 🔷 FT-240 43

And finally, at long last, we have two symmetrical cores:

![SuperChoke](/assets/SuperChoke/SuperChokeChamp.webp)

![SuperChoke](/assets/SuperChoke/SUPERCHK-24043-10T.webp)

![SuperChoke](/assets/SuperChoke/SUPERCHK-FT24043-14T.webp)

## 🤔 Test Results

🔑 Chart Key:

| **Symbol** | **Core** |
|:----------:|:---------|
| 🟢          | FT-240 31 |
| 🟩          | 1.142" 31 |
| 🔵          | FT-240 43 |
| 🟦          | FT-140 43 |
| 🟧          | FT 140 61 |
| ⭕          | Fatty 43  |
| 👀          | Binocular 43 cores 1" |
| 🦸          | Super Choke |

| **Core** | **Low** | **Mid** | **High** |
|----------|---------|--------------|---------|
| 🟢 10 Turns | -27dB | -28dB       | -25dB   |
| 🟢 12 Turns | -31dB | -31dB       | -27dB   |
| 🟢 14 Turns | -34dB | -34dB       | -28dB   |
| 🟧 12 Turns | -15dB | -25dB       | -31dB   |
| 🟦 12 Turns | -31dB | -35dB       | -28dB   |
| 👀 1 meter  | -44dB | -33dB       | -18dB   |
| 🦸🟢⭕      | -41dB ✳️160M | -47dB ✳️80M | -33dB|
| 🦸🟦🟩      | -36dB | -42dB       | -37dB   |
| 🦸🟢🟦      | -39dB | -42dB       | -33dB   |
| 🦸🟢🔵      | -39dB | -44dB       | -36dB   |

## 🛠️ The Build 

I went to the dollar store and got some sweet lock n' lock tupperware for the case. I cut a cutting board down to make a mounting bracket. This way you can zip tie the cores down but still have the container sit flat on the shelf. I put the two cores on the cutting board and marked out where the zip tie holes would go. This install is good enough because this choke is going to live in the shack at the QTH.

![SuperChoke](/assets/SuperChoke/SuperChoke-Build01.webp)

Two SO-239 connectors and voila! 

![SuperChoke](/assets/SuperChoke/SuperChoke-Build02.webp)

I checked the Nano one last time after everything was installed. And to my suprise, it actually got even better results:

![SuperChoke](/assets/SuperChoke/SUPERCHOKE-FINAL.webp)

## 💫 Recommendations  

| **Super Choke** | **Best Use** |
|-----------------|--------------|
| 🦸🟢🔵          | 🥇 General   |
| 🦸🟦🟩          | 🥈 General   |
| 🦸🟢⭕          | 👑 Low Band King |

In summary, the super chokes really take the cake. The FT-240 size edges out the smaller FT-140 sizes but it's probably too close make any real world difference. You could save money and space and just use the smaller cores. The Fatty combination is really a low band choking monster! If all you worked was 160-80M, there's no question, that's the super choke I'd build. 

![SuperChoke](/assets/SuperChoke/SuperChoke-Installed.webp)

73 de VE5REV
