INDIAN RAILWAY SIMULATOR - R37 (FINAL, v2)
Entry: www/game/railway37.html  (www/index.html isse khulta hai)

R37 me kya badla
1. WAP-4: tumhara naya model (orange WAP-4) laga diya, purana hata diya.
2. WDP-4: tedha-pan (yaw) theek kiya aur bada kiya (23 m).
3. Goods wagon: tumhara Indian goods wagon (BOXN ki jagah) lagaya.
4. Plane (Air India A320): aasmaan me chhota sa udta rehta hai. CAREER > TRAIN SELECTION > "Air India A320 (FLY)"
   chuno -> plane ud ke control hota hai:
   throttle slider = speed, joystick = mudna/upar-neeche, UP/DOWN = height, BRAKE = slow, CAM = chase / cockpit.
5. Cities: har station ke paas bade shehar, nayi building facade (khidki, balcony, AC, shutters, rang-birange),
   raat me khidkiyan jalti hain.
6. Trees ~half size. Narmada pul ke baad Palej station tak ghana jungle.
7. Colour grading: saturation/contrast badhaya, naya home screen (real in-game render).
8. Loading: bhaari models halke kiye (WAP-5, WAG-12, WAG-9, SAR, farm, tanker, LHB gen, WAP-4 new 441k->87k tris),
   textures 1024 max, announcement ke 30 missing-file requests hata di.

R37 v2 (tumhare feedback par)
- PLANE: ab game ke andar HUD me "PLANE" button hai (MENU/HORN wale buttons ke saath). Dabao -> plane wahi se ud jata hai;
  throttle slider = speed, joystick = mudna/upar-neeche, UP/DOWN = height, BRAKE = slow. "TRAIN" dabao -> wapas train par.
  Aasmaan me chhota Air India plane apne aap bhi udta dikhta hai (ab neeche aur paas se guzarta hai, fog me gayab nahi hota).
  Career me bhi "Air India A320 (FLY)" card hai. Plane ka landing gear hata diya (retracted look).
- Bade trees chhote kiye (sab type + random size range kam).
- WAP-4 bada kiya (23.6 m x 3.55 m x 5.5 m).
- Colour grading: halka, natural haze wala asmaan/fog, olive ground, kam saturation + thoda contrast.
- Home screen: tumhari di hui "BHARTIYE RAILWAY SIMULATOR" image laga di (home_bg.jpg).

R37 size note: heavy models (WAP-5, WAG-12, WAG-9, SAR, tanker, LHB gen, farm, Pala bridge) full-quality originals me wapas daale gaye (zip 100+ MB).
Trade-off: load thoda slow aur fps thoda kam ho sakta hai.

R37 v3
- WAP-4: attribute-aware simplification (UV seams safe) -> kaale scribble/toote roof wali problem hatayi (110k tris, 2048 tex).
- WAP-5: tumhari real glb, ab sahi size (19.9 m x 3.15 m x 5.4 m; pehle 27 m tha).
- ICF: SketchUp wala glitchy model hata kar naya saaf ICF coach (blue), khidkiyan/darwaze/bogie ke saath. (icf_clean_red.glb bhi hai.)
- Double Decker coach (tumhari FBX se) custom coach menu me "Double Decker" (code D).
- City: chhote, tightly-packed rang-birange tiered buildings (khidki + balcony), station ke bilkul paas; dusty yard ground, hare gumbad wali station building + tiranga + yellow name board, red-cream signal cabins; Bharuch ke baad city.
- Trees: aur chhote kiye, count kam.

R37 v4 - Cinematic + World Pack
Colour grading (cinematic): teal-orange tint filter, warm-top/cool-bottom soft-light overlay, film grain, vignette, sun lens flare.
Top-right buttons: CINE (letterbox bars), SNAP (screenshot save), FX ON/OFF (saari extra details + grain band/chalu).
Naye coach: Shatabdi LHB (tumhare .skp se nikaala, custom coach code Z), Double Decker (D).
Extra details (R37 world pack):
 1 km posts | 2 whistle boards | 3 relay huts | 4 sleeper stacks | 5 rail stacks | 6 HT pylons + wires | 7 mobile towers
 8 street lamps (raat me glow) | 9 billboards (ads) | 10 water towers | 11 factory chimneys + 12 animated smoke | 13 storage tanks
 14 gas flare (flicker) | 15 wind turbines (ghoomte hue) | 16 solar fields | 17 temples + flags | 18 farm huts | 19 haystacks | 20 cows
 21 ponds | 22 birds (animated) | 23 kites (animated) | 24 trucks/buses at level crossings | 25 auto-rickshaws | 26 fuel stations
 27 yard compound walls | 28 low-poly trees | 29 palm trees | 30 flowering bushes | 31 roadside shops + awnings | 32 clock towers
 33 welcome gates | 34 tricolour flag poles | 35 grass tufts (tumhari Grass.skp ke greens, low-poly) | 36 sun lens flare
 37 film grain | 38 warm/cool grade overlay | 39 CINE bars | 40 SNAP screenshot | 41 FX toggle | 42 station name boards
 43 signal cabins | 44 green-dome station frontage + flag | 45 dusty yard ground | 46 tiered coloured city blocks | 47 balcony slabs
 48 roof water tanks + stair rooms | 49 urban roads/ground | 50 clean ICF coach | 51 Shatabdi coach | 52 Double Decker coach | 53 WAP-5 correct size

R37: tumhari asli Grass.skp wali grass (real blades, koi low-poly nahi) compress karke game me: 68k blades me se ~1/60 rakhe (9k tris),
texture 512 webp, geometry quantized (320 KB se kam). Ye 28 patches tak trackside par lagti hai, size ~4-7 m patch.

R37 fixes
- Shatabdi: bada kiya (25.6 x 3.45 x 4.4 m).
- Double Decker: file me asli colour nahi tha (FBX me sab grey 0.5 thi), isliye material ke naam (Red/White/Yellow/Sea Green/Light blue...) ke hisaab se colour bhare.
- BOXN wagon: purana toota hua model hata ke saaf model (32k tris, attribute-aware), sahi size 11.1 x 2.95 x 3.0.
- Utkrisht aur ICF: 0.3 m upar. WAP-4 aur WAP-5: 0.3 m upar.
- Grass: soil wala plateau hata diya, sirf asli blades (9k tris).
- Low-poly cheezein hata di: trees, palms, bushes, cows, huts/haystacks, mandir, ponds, auto, trucks, birds/kites, dukaan, low-poly grass.

R37 update 2
- Double Decker: photo jaisa livery (orange-red band, yellow body, black windows, grey roof, white logo panel). Pehle sab materials merge ho gaye the.
- Shatabdi: ek taraf ki deewar gayab thi (faces ulte the) - ab double-sided, andar ka hissa nahi dikhega.
- ICF: safed roof + roof vents + roof plate add kiya.
