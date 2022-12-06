**Intro**
- This is a TL;DR on what I did to setup my micro using QMK
- I'm a noob to both key mapping, creator micro, and GitHub
- Please feel free to suggest edits if I'm wrong on anything.

**Scenarios, notes, and Specs**
- Software is QMK (I tried Via, but couldn't get it to support Rotary)
- Example is Figma
- Inspiration for the mapping for Figma is found here
- [figma](https://www.tiktok.com/@worklouder/video/7121333240316660997?item_id=7121333240316660997) 

**[QMK Setup](https://docs.qmk.fm/#/newbs_getting_started)**
1. Install [[Homebrew Setup](https://brew.sh.)]
2. Install QMK CLI: add this to terminal `brew install qmk/qmk/qmk` 
 (In most situations you will want to answer `y` to all of the prompts.)
3. Setup QMK: After installing QMK, launch terminal and write: `qmk setup`
4. build a firmware for your keyboard: `qmk compile -kb <keyboard> -km default`
Ex. For me, it's  `qmk compile -kb /Users/[name of root folder]/qmk_firmware/keyboards/work_louder/micro -km default`
5. Create new Keymap:


Instructions can be found here: 

