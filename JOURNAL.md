
---
title: madogotchi
github: https://github.com/gloomymoon777/madogotchi
description: soul gem tamagotchi! collect happy experiences to prevent your magical girl soul from going dark and turning into a witch..
created_at: "2026-12-18"
---

# December 18th: starting the project - schematics + pcb layout
After setting up the footprints and symbols, I made the schematic according to the guide :D 
I also worked on making the shape of the soul gem on figma, which took longer than expected but i love the result sm
Since I wanted the pcb to have gold highlights for the art, I decided to put sparkles and other designs on the copper and mask layers!
I then arranged everything to look good and added text for my name + date 

<img width="437" height="238" alt="Screenshot 2026-12-21 at 1 35 54 PM" src="https://github.com/user-attachments/assets/ff721c1b-a128-4f3b-b421-818623c35ac2" />
<img width="283" height="381" alt="Screenshot 2026-12-21 at 1 35 31 PM" src="https://github.com/user-attachments/assets/c89809d4-31c0-4d46-aec1-1a1d18c981a8" />
<img width="318" height="424" alt="Screenshot 2026-12-21 at 1 37 31 PM" src="https://github.com/user-attachments/assets/5cc0b907-1d2a-4327-8d40-fbf634c21762" />


**total time spent: 5hr** < lowk super slow im so sorry...

# December 21: edits to the layout + routing

I decided to remove the ascii design on the back because it was interfering with the wires :c but anyways i kept changing my mind about the layout in the middle (AFTER routing..) so I kept having to redo it T-T 
at some point there were too many errors that i just decided to redo the whole thing!

<img width="957" height="656" alt="Screenshot 2026-12-21 at 1 41 29 PM" src="https://github.com/user-attachments/assets/1a7b2afb-fde5-4c05-9e7f-1677f5fdb596" />

after rearranging, troubleshooting, crying, and lwk crashing out for a while, it looks much better! i realized midway that we actually were going to make an enclosure later so now i feel dumb for spending so long making the pcb look good oops

yay!
<img width="414" height="549" alt="Screenshot 2026-12-21 at 2 35 46 PM" src="https://github.com/user-attachments/assets/fc50b40d-2ccd-4505-9cbd-8968d096ae07" />

**total time spent: 3hr**

# December 21: github cleanup and pcb ordering
I spent some time organizing the github and ordering pcbs! 
<img width="838" height="343" alt="Screenshot 2026-12-21 at 8 19 20 PM" src="https://github.com/user-attachments/assets/4d0437e3-4d15-4b64-a503-ba588140f8ea" />


**total time spent: 45 min**


# December 22: redoing like everything bc i messed up!! 

Ok so apparently you were supposed to choose the XIAO DIP SMD model but my dumbahh chose XIAO SMD so! when i tried to assign the 3d models on kicad the holes didn't align!!!111 nice one!!!! 

anyway i spent SO long trying to figure out what went wrong. when I realized I then spent a long time trying to figure out how to actually get the right footprint because my mac hates me, and then updating the routing TWICE because the first update had issues with the overlapping pads not being counted as the same connection. i hope this was all worth it bc that was genuinely more maddening than the entirety of ap physics c and im not even exaggerating and ik the 3d modeling part is gonna be worse omg wtf bye how do people do ts

ok i still have to update the jlcpcb order and all the files on github but here s what it looks like now :D the 3d model works at least yay

<img width="678" height="548" alt="Screenshot 2026-12-22 at 4 53 51 PM" src="https://github.com/user-attachments/assets/1a1bff16-1ec0-48a4-b851-4588fc733553" />
<img width="474" height="626" alt="Screenshot 2026-12-22 at 4 53 15 PM" src="https://github.com/user-attachments/assets/5727b19c-2cf3-4f8c-9a74-318d5c884ca8" />


**total time spent: 2hr**



# December 22: case 

this took so long and its still kinda ugly but its like cute ugly yk. also now that its in 3d it unfortunately looks like something else but its too late for me to care LMFAO anyway im really bad at fusion and i tried to make my own design for the button part but it looked ugly so i just referenced the design in the tutorial! 

i hope it looks better irl.. but yay anyway im just glad i could even make a case bc it took too many crashouts + cursing at fusion!1

<img width="818" height="493" alt="image" src="https://github.com/user-attachments/assets/940858a3-696b-4762-86c0-b1790a6c57bd" />

**total time spent: 3hr** 
oh and the hours real im just that slow haha. 

# december 25: firmware!

ok i took a break and im back!! i just finished the firmware :D I modified a pixel image of homura i found on pinterest so I made those the sprites. I also laid out the hunger/happiness/energy bars and the buttons asw. it actually looks like a real tamagotchi yay! I might make the ui better later and also add the death cutscene for the witch transformation but im lwk too lazy and will update that once I actually put it together! but yayyy im so happy lol it WAS worth the crashout in the end :>


<img width="368" height="182" alt="Screenshot 2026-12-25 at 3 21 48 PM" src="https://github.com/user-attachments/assets/9521218c-8a57-4aa3-bab4-3708843d519f" />
-> mockup of the layout when asleep!


**total time spent: 2.5hr**


**grand total time spent: 16.25 hr**









