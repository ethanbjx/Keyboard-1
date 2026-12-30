---
title: "Custom Keyboard"
github: "https://github.com/ethanbjx/Keyboard-1"
description: "A custom Key Board to fit me"
created_at: "2026-12-21"
total_time: "21h 36m"
---

# December 23, 2026: Routed PCB, Wired USB-C Port, Boot Switch, Chip .
<!-- fabricate:entry 7394 -->

![](https://fabricate.hackclub-assets.com/9597f7eed43aba736f3059cb34b04697858633c22be66e9374306447e131eba8/image-png/image.png)
![](https://fabricate.hackclub-assets.com/a978e0ccef0cadc19ebed2f0bac400801bd3c3d398f2c2711aaba1570fb3c320/image-png/image.png)

![](https://fabricate.hackclub-assets.com/1a61265e94d8f38c55457fb5168d5b0f1bfa1487d41be72d8dd11dd3f32a2abe/image-png/image.png)
![](https://fabricate.hackclub-assets.com/ee235ada36a3b5b25cc7edfcf88a7c2f3fe7918894dcf21deddebd729ec941e5/image-png/image.png)
![](https://fabricate.hackclub-assets.com/30a2e140c4e0c51544b1d7568110197cc0f4a5a650b401f6c1f5f052e3247899/image-png/image.png)

![](https://fabricate.hackclub-assets.com/91598f398812e221b4e2002aa97d00a6fcbd876dd7d4a65d0fa9d04d9cc2cbf8/image-png/image.png)
![](https://fabricate.hackclub-assets.com/38e74688e185c8363168cc85f5c15d69c52ebf69ec28706a2540d48ff97ceb04/image-png/image.png)



Followed Joe Scotto to learn the basic on how to route PCB and built my custom layout to include a 128x64 oled screen. Wired a usb C port, power switch and also the chip my own way. Align key switch pixel perfect to the layout I want but not fully. It took me so long to move one pixel at a time using 0.0100mm to make it look organise and need but it not yet done I wished I had more time today to do that but I am planning for a 75% layout keyboard with a oled screen so I can put some stuff on it also it took so long to plan which GPIO to route to which item to go to where but I manage to do it. Also selected what kind of switches I want using footprints which selecting what kind of Processor I used. I followed this keyboard size chart.

https://www.deskfinds.com/guide/keyboard-size-chart

https://www.youtube.com/watch?v=8WXpGTIbxlQ

https://www.youtube.com/watch?v=o7SF2TPVV6o

**Total time spent: 6h**

# December 23, 2026 (entry 2): Updated PCB Routing, keyboard layout, wired PCB
<!-- fabricate:entry 7523 -->

![](https://fabricate.hackclub-assets.com/e93d785be0700bedb540279a80b715a8b431456a7b64d49eed6fb7da58cebdde/image-png/image.png)

![](https://fabricate.hackclub-assets.com/08d0312037fc7f4f93d46b40e46544292986a4e3a301c25c6757cc6f20059b40/image-png/image.png)

![](https://fabricate.hackclub-assets.com/d7e32c03ca965f04e78d8d15bfd9f530289c0dece4367eaac550b874961f076c/image-png/image.png)
![](https://fabricate.hackclub-assets.com/82283007398a2c102e81b4a2238588ab9ba4718f92de5bd89c3afb8079d41eac/image-png/image.png)
![](https://fabricate.hackclub-assets.com/2037b4a8217b532d02b2d842554f9b8e6d229c11d21ec6da0f07e105adbf42b7/image-png/image.png)
![](https://fabricate.hackclub-assets.com/9d3a8c8c91a6de4cc5f1da65c2ad0ed8306e3fa6eaf6ce9c49e8444a845b0f6f/image-png/image.png)

I have wired and done the layout of the PCB according to what I want I added a volume knob control so it will be easier to control the volume. I wished there was an easier way to do the layout because every time I drag a component i need to zoom in to check if it was pixel perfect (I know I have OCD but it is fine) but managed to found a manageable way to do it with the align button helping me save some time but new row or column I need to do it myself also I got tired from calculating the layout for what ik my switches are 19.15mm and every time I add one key (eg. tab) I need to follow and multiply then divide by 2 to find the exact pixel to place the centre of switch on with was a very troublesome thing to do. But I am glad I am finally done with it.

**Total time spent: 6h**

# December 25, 2026: Realign switches, build plate 2d image
<!-- fabricate:entry 7682 -->

When I was on my way to using the layout editor so it would be easier for me to build the case and plate, I just found out one key switch is 19.05mm, so I needed to fix all the mistakes which make it not pixel perfect(Ik my OCD) and found out I can set custom margins and set the grid origin, and like omg it would be so much easier if I had known much earlier. I should have watched the tutorial fully. And omg the switches at the side (eg tab) I needed to recalculate everything again and place it in the correct place, but at least I got the margins of multiple u to double-check my calculations. Example of off-pixel below: there were like more than 100 of these omggg.

![](https://fabricate.hackclub-assets.com/5f2c2bf047fcf2e894bf1b07c1e0303253672e7e1e36fd01b4f96df373090367/image-png/image.png) 

But now I started to use 0.0010mm, 0.0015mm, 0.0025mm to make sure everything is pixel perfect and also 1u, 0.5u, 0.25u, 0.125u to double-check everything. And I found out when I place my origin and want to put the switch centered and use the u margins the center is off centers by (-0.0500mm, -0.0500mm) and this was so annoying omg but I managed in the end to complete everything and I found out my gaps in the keyboard layout for the switches like the gaps are not is units of u but I was just too lazy to rewire everything and do it again so i just divide the spacing by 19.05 to get the multiple.

![](https://fabricate.hackclub-assets.com/acdb7ffabf4d78a8f6f5a02f0761fb1551d2d6936a2cb916d2b14e8ac3ebb867/image-png/image.png)

Finally done with the final PCB

![](https://fabricate.hackclub-assets.com/c9c748285df06e3835d2600de6111a62fb0dd751af76e6e65577dd51cebe0f7b/image-png/image.png)


Using that multiple of u I go to the keyboard layout editor and fit the layout according to my pcb.

![](https://fabricate.hackclub-assets.com/1f935cde6e721f280d1f5343409f83ca7cf8e0b5303cf11fe490b7ca2e54959b/image-png/image.png)

![](https://fabricate.hackclub-assets.com/28088f7c2c71e0bb03326035a926bdcd1867d70f26e30c335e5a84e46275b53e/image-png/image.png)



https://www.youtube.com/watch?v=7azQkSu0m_U
https://www.keyboard-layout-editor.com/#/
http://builder.swillkb.com/

**Total time spent: 5h**

# December 28, 2026: 3d Cad desaign added
<!-- fabricate:entry 8141 -->

![](https://fabricate.hackclub-assets.com/653a9e8ecf42abcc12e44ff21d14a23f9557527a9030e42e6f2674d1a6ffaff9/image-png/image.png)
![](https://fabricate.hackclub-assets.com/0d204c725822685b23221bd4aad6663804ca8ef460ffc3c0eba380ed839ceffb/image-png/image.png)

Added resistor and capacitor to rotary encoder

![](https://fabricate.hackclub-assets.com/0c1979191669c3952ce51991362a8a8aca33fe58604deaf2f6cde5284a4eec7e/image-png/image.png)
Did the 3d cad design for the case and plate and now i need to know where to put the srews and stuff but i still thinking how to do that

**Total time spent: 2h**

# December 28, 2026 (entry 2): Added gap holes on plate
<!-- fabricate:entry 8191 -->

![](https://fabricate.hackclub-assets.com/54afbb4d16bb223bca3f357fab4bd3c3ffc6f350c9a61c1bf3396bbc1a8f764e/image-png/image.png)
![](https://fabricate.hackclub-assets.com/142640d34aa10be241eba2ffd9726a5f18bcf4e555a816baa983923e3e9ccb47/image-png/image.png)
![](https://fabricate.hackclub-assets.com/4756be2f96e5082d86cf124ed80bbaa9d8de6b0d425dfbb1a4bd458bae17141f/image-png/image.png)
Added holes for the USB-C connection, screen, and rotary encoder on the plate. It took many tries and errors for the USB-C, as sometimes it would be into the body or the holes did not match the USB-C port, but at last I managed to do it with a 1.25mm curvature.

**Total time spent: 1h**

# December 30, 2026: Redesign case
<!-- fabricate:entry 8550 -->

![](https://fabricate.hackclub-assets.com/4c33910b11e635fbea4b898e7212de4ce1367fad240c363d314f67881a3e9822/image-png/image.png)
Added mounting holes to pcb
![](https://fabricate.hackclub-assets.com/bc681b357035c48280d42a58619d43e1ae6cfc1eafbcec4d3245d5331538d869/image-png/image.png)
Addedd mounting holes to plate
![](https://fabricate.hackclub-assets.com/1665ee5f0428b8a131b0c5c223154a708c61feed8b3cb673960474d7d930d14c/image-png/image.png)
Added tilt to case
![](https://fabricate.hackclub-assets.com/c2aab61f8bcfafaea2132d6cb44961ab7f53864fb8b279ab6cd1a1c26a4959ec/image-png/image.png)
Rounded off conners

I really wish my computer was faster as takes soooo lonmg for me to loadd my project and ddo any eddits maybe because my pcb is in the 3d renderer and my laptop has no graphic card but why fusion 360 lag so much.

**Total time spent: 1h 36m**
