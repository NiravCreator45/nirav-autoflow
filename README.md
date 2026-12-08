# nirav-autoflow


Nirav AutoFlow - Chrome Extension
YouTube:  https://www.youtube.com/@TechWithNirav-45

INSTALL (Chrome)
1. ZIP ko extract karein (right click > Extract All).
2. Chrome mein chrome://extensions kholein.
3. Upar right side "Developer mode" ON karein.
4. "Load unpacked" dabayein aur extracted folder "Nirav AutoFlow" select karein
   (wo folder jis ke andar manifest.json hai).
5. Puzzle icon se extension ko pin karein.

ISTEMAL
1. https://flow.google.com kholein aur Google account se login karein.
2. Extension icon par click karein - side panel khul jayega.
3. Mode chunein, settings set karein, prompts likhein (har prompt ke beech 1 khali line).
   File naming (Prompt Tag + time code): prompt ke shuru mein #0:04 likhein -> file 0-04.mp4 banegi.
   2 outputs ho to 0-04_1.mp4, 0-04_2.mp4. Tag na ho to "3 video.mp4" (prompt number).
4. "Start AutoFlow" dabayein. Flow tab khula rehne dein.

ZAROORI
- Chrome Settings > Downloads mein "Ask where to save each file" OFF rakhein.
- Chalte waqt upar "started debugging this browser" ki patti aayegi - ye normal hai,
  extension isi se clicks/typing karti hai. Usay Cancel na karein.
- Files Downloads/<folder name> mein save hongi (Settings tab se folder badal sakte hain).
- Agar Google Flow ka design badal jaye: Settings > Advanced > Custom selectors.

v1.1.0 (Flow UI update fixes)
- @Character auto pick: "@Name" ya sirf "Name" (Auto @character ON) - "@@" nahi banta, chip select hoti hai.
- Text to Video: pehle character, phir voice select hoti hai; voice na mile to step fail nahi hota.
- Chain: edit previous image - pichhli image prompt mein attach / editor mein open / reference upload hoti hai.
- Agent Automation: naya toggle + "never ask" setting + agent confirmation auto-accept.
- Models: Nano Banana Pro / 2.1 / 2.1 Light; Veo 3.1 Lite / Fast / Quality; Omni 1.1 Flash.
- Voices: 30 built-in + "Sync voices from Flow" button (aapki Flow voice library parh leta hai).
- Submit hamesha Generate button se (random Enter khatam).
- Agar koi button Flow mein na mile: Logs tab dekhein, phir Settings > Advanced > Custom selectors.
