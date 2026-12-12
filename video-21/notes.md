Css mein agar kisi Element ko class se select karke koi propert dein aur ussi Element ko dusri class assign karke
dusri property de dein tou wo property pehli property ko overwrite kar deti hai but agar kisi Element ko ID se select karke 
koi property assign karein aur class se bhi property dein tou ID waali property priority par hogi aur wo hee apply hogi.

Inline style : chahe css mein kisi se bhi select karo aur kch bhi property do lekin agar inline style mein koi property de di
tou wo hee apply hogi

Attribute selector : iski importance bhi class ki tarah hoti ha kuch different nahi hota

!important : Ye css mein kisi bhi pe hbi apply kardo tou uski hee importnace hogi chahe wo class ho ya attribute ho ya id ho.

Specifity calculation : To Calculate the specificity, assign a value to each part of the selector,
1. Universal Selector
2. Element Selector and pseudo-elements :1
3. Class selectors, attribute selectors, and pseudo-classes:10
4. ID selector: 100
5. Inline styles: 1000
6. !important : 1000000000000


