Welcome to the kapl wiki!

> [!Note]
> Detailed assembly instructions are published on my blog. https://keyzog.com/post/kapl-build-guide (RU)

![kapl](https://user-images.githubusercontent.com/7888825/153416153-cb8e2263-27bd-494c-9055-8509c6332ca2.jpg)

# Bill of Materials

| Picture | Component name, description | Need | Link |
|:-:|-|:-:|:-:|
| <img src="https://user-images.githubusercontent.com/7888825/153469118-31c5f538-846c-41f1-8dda-30cde3749406.jpg" width="73" height="73"/> | **Pro Micro  (18mm wide)**<br/>Recommended Black MicroUSB | 2 | [$8.7](https://aliexpress.ru/item/32849563958.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473417-8c5ec34d-e78b-4421-b42c-4a26499889e0.jpg" width="73" height="73"/> | **Diodes 1N4148** | 70 | [$0.8/100](https://aliexpress.ru/item/32729204179.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473424-c768919f-8fa5-4537-9929-4355bdde814f.jpg" width="73" height="73"/> | **Cheapest 3-pin switches**<br/>If you want you can buy expensive branded switches, choose switches with a hole for SMD LEDs (if you need a backlight). | 70 | [$15/75](https://aliexpress.ru/item/4000903885289.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473427-2849060a-a7b6-406b-9f9c-7165470ed314.jpg" width="73" height="73"/> | **Very cheap switches** *(alt for prev)*<br/>If previous switches are still expensive | 70 | [$9.4/110](https://aliexpress.ru/item/1005003522671152.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473430-0c845f2b-3042-4134-96b5-b60778d38fa7.jpg" width="73" height="73"/> | **TRRS sockets, PJ320A** | 2 | [$1.4/10](https://aliexpress.ru/item/32368285821.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473432-de324274-ef2c-4e8f-aea6-2ec041c8fe7c.jpg" width="73" height="73"/> | **TRRS Cable 20 cm**<br/>This my favorite cable, but that any TRS 3-pin audio cable is ok. | 1 | [$4.2](https://aliexpress.ru/item/4001014954672.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473433-147882cc-092c-44ff-8af8-2239e88d7402.jpg" width="73" height="73"/> | **TRRS Cable 30 cm** *(alt for prev)* | 1 | [$0.69](https://aliexpress.ru/item/4000104350398.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473434-2a5cb0af-7479-4e9b-becd-b11fa93067ad.jpg" width="73" height="73"/> | **DIP 3x6x4.3mm tactile button** | 2 | [$1.3/100](https://aliexpress.ru/item/1005002490728099.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473435-ce76b478-a0ca-4772-bb09-ac2069205702.jpg" width="73" height="73"/> | **3.5mm pin headers**<br/>To hotswap Pro Micros. | 2 | [$2.9/5](https://aliexpress.ru/item/32899635835.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473439-ef78023c-f880-4c64-a9c7-596cbce00db9.jpg" width="73" height="73"/> | **My favorite keycaps**<br/>Or any set with 68x1u and 2x1.5u keycaps. | 68x1u and 2x1.5u | [$75.3](https://aliexpress.ru/item/1005001935685988.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473440-024c0580-5c2e-499e-a115-f128e40965aa.jpg" width="73" height="73"/> | **M2 Standoffs**<br/>8mm for 1.5mm plate / 7mm for 2.5mm / 6mm for 3mm | 18 | [$1.19/20](https://aliexpress.ru/item/32597776358.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473442-47c41949-a5fe-49c4-93e6-a3ccba8db592.jpg" width="73" height="73"/> | **M2 laptop screws** | 36 | [$2.2/50](https://aliexpress.ru/item/32976056190.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473443-c110e4de-a1a9-44a9-9104-5d6bb961f672.jpg" width="73" height="73"/> | **3M bumpons for legs (3mm)** | 8+ | [black](https://aliexpress.ru/item/32912066603.html)<br/>or<br/>[clear](https://aliexpress.ru/item/32680543746.html)

 
## Optional
| Picture | Component name, description | Need | Link |
|:-:|-|:-:|:-:|
| <img src="https://user-images.githubusercontent.com/7888825/153473445-170b6fae-f3a7-4b39-bb92-ec5236442523.jpg" width="73" height="73"/> | **SK6812MINI LEDs**<br/>3.5x3.5 mm | 88 | [$10.9/100](https://aliexpress.ru/item/1005002315506929.html) |
| <img src="https://user-images.githubusercontent.com/7888825/153473451-03bef254-80a4-4c57-a1a7-c78c36b11a80.jpg" width="73" height="73"/> | **Micro USB Cable (2m)**<br/>Or any ±2m | 1 | [$3](https://aliexpress.ru/item/1005002512628778.html) |


# Build guide

Assembling step by step: https://imgur.com/gallery/7m69tiw

## RGB LEDs
**Warning! Only SK6812MINI LEDs!**

![rgb leds pins](https://raw.githubusercontent.com/keyzog/kapl/main/images/leds_pin.png)

## Addressable rgb led strip
The board has 3 special contacts for connecting an addressable LED strip. Use 5 volt tape. Number of LEDs that can be connected 1-44. 

[Work demo](https://imgur.com/gallery/QuNEziP)

![rgb leds pins](https://raw.githubusercontent.com/keyzog/kapl/main/images/leds_strip.jpg)

# Cases
## Acrylic Case

| img | name |
|:-:|-|
| <a href="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/acrylic/top.jpg" target="_blank"><img src="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/acrylic/top.jpg" width="100"/></a> | The top plate universal and can be used with all bottom plates<br/>[case/dxf/top.dxf](https://github.com/keyzog/kapl/blob/main/case/dxf/top.dxf) |
| <a href="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/acrylic/bottom_withLeds_withMKcut.jpg" target="_blank"><img src="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/acrylic/bottom_withLeds_withMKcut.jpg" width="100"/></a> | Bottom plate with cut for leds and Arduino and eth. components<br/>[case/dxf/bottom_withLeds_withMKcut.dxf](https://github.com/keyzog/kapl/blob/main/case/dxf/bottom_withLeds_withMKcut.dxf) |
| <a href="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/acrylic/bottom_withLeds.jpg" target="_blank"><img src="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/acrylic/bottom_withLeds.jpg" width="100"/></a> | Bottom plate with cut only for leds<br/>[case/dxf/bottom_withLeds.dxf](https://github.com/keyzog/kapl/blob/main/case/dxf/bottom_withLeds.dxf) |


## From PCB

| img | name |
|:-:|-|
| <a href="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/top.jpg" target="_blank"><img src="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/top.jpg" width="100"/></a> | The top plate universal and can be used with all bottom plates<br/>[gerbers/case/top.zip](https://github.com/keyzog/kapl/raw/main/gerbers/case_from_pcb/top.zip) |
| <a href="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/bottom_withLeds_withMKcut.jpg" target="_blank"><img src="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/bottom_withLeds_withMKcut.jpg" width="100"/></a> | Bottom plate with cut for leds and Arduino and eth. components<br/>[gerbers/case/bottom_withLeds_withMKcut.zip](https://github.com/keyzog/kapl/raw/main/gerbers/case_from_pcb/bottom_withLeds_withMKcut.zip) |
| <a href="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/bottom_withLeds.jpg" target="_blank"><img src="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/bottom_withLeds.jpg" width="100"/></a> | Bottom plate with cut only for leds<br/>[gerbers/case/bottom_withLeds.zip](https://github.com/keyzog/kapl/raw/main/gerbers/case_from_pcb/bottom_withLeds.zip) |
| <a href="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/bottom_withMKcut.jpg" target="_blank"><img src="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/bottom_withMKcut.jpg" width="100"/></a> | Bottom plate with cut only for Arduino and eth. components<br/>[gerbers/case/bottom_withMKcut.zip](https://github.com/keyzog/kapl/raw/main/gerbers/case_from_pcb/bottom_withMKcut.zip) |
| <a href="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/bottom.jpg" target="_blank"><img src="https://raw.githubusercontent.com/keyzog/kapl/main/images/case/pcb/bottom.jpg" width="100"/></a> | Blank botton plate<br/>[gerbers/case/bottom.zip](https://github.com/keyzog/kapl/raw/main/gerbers/case_from_pcb/bottom.zip) |

# Firmware Examples
- **ZMK firmware for nice!nano** — implemented by [LittlePlanlessFool](https://github.com/LittlePlanlessFool), with a default keymap available in the [LittlePlanlessFool/kapl-module](https://github.com/LittlePlanlessFool/kapl-module) repository. And a separate gaming keymap (used with only one half of the keyboard) can be found in their [LittlePlanlessFool/zmk-config](https://github.com/LittlePlanlessFool/zmk-config) repo.
<br/>A great reference for adapting Kapl to work with ZMK and nice!nano.
