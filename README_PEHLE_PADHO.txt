MY CITY GAME - APK banane ke steps (GitHub Actions)
Package name: com.dev.piyush   |   Developer: PIYUSH

1) GitHub par naya repository banao (Private rakh sakte ho).
2) Is zip ke SAARE files repo me upload karo. Dhyan rahe:
   - ".github" folder bhi upload hona chahiye (usme workflow hai)
   - "game_parts" folder ke saare 5 files (game.html.gz.part00 ... part04) upload karo.
     Game file 190MB ki thi, GitHub 100MB se bada file nahi leta, isliye usko 20MB ke
     tukdo me kaata hai. Build ke time workflow khud unko wapas jod deta hai.
   - Browser se upload karte ho to ek baar me kam files daalo (har file 25MB se chhoti hai, theek hai).
3) Upload hote hi "Actions" tab me "Build APK" apne aap chalega (10-15 minute lagte hai).
   Na chale to Actions > Build APK > Run workflow dabao.
4) Build khatam hone par us run ko kholo, neeche "Artifacts" me MyCityGame-APK download karo.
   Zip ke andar app-release.apk milega. Phone me install karo.

Zaruri baatein:
- Voice call: pehli call par phone mic ki permission maangta hai, Allow karo.
- Chat aur call ke liye Firebase Realtime Database rules me mp/ ke andar chat aur rtc likhne ki ijazat honi chahiye (neeche dekho).
- Agar Database rules sirf mp/ ke liye khule hai to kuch badalne ki zarurat nahi.
- App landscape me khulta hai aur full screen hai.
- Game internet se three.js aur Firebase use karti hai, isliye internet on rakho.
- app/mycity.jks signing key hai (password: mycity123). Isko mat badalna, warna naya APK
  purane ke upar update nahi hoga. Isko safe rakhna.
- Game file badalni ho to naya html le kar:
      gzip -9 -c My_City_Game.html > game.html.gz
      split -b 20m -d -a 2 game.html.gz game_parts/game.html.gz.part
  phir game_parts ke purane files hata kar naye daalo.
- Logo: app/src/main/res/mipmap-* me hai. Play Store ke liye playstore_icon_512.png.

Firebase Realtime Database rules (agar chat ya call na chale to check karo)
Firebase console > Realtime Database > Rules me mp aur rooms login wale users ke liye khule hone chahiye:
{
  "rules": {
    "mp":    { ".read": "auth != null", ".write": "auth != null" },
    "rooms": { ".read": "auth != null", ".write": "auth != null" }
  }
}
(Agar tumhare rules me mp pehle se isi tarah khula hai to kuch nahi badalna.)
Voice call free TURN server (openrelay) use karti hai. Kisi kisi network par call na lage to apna TURN
server ID/password MyCityGame ke game file me ICE list me daalna padega.

V68 me naya kya hai
- Garage me har chiz ka alag rate: colour, paint type, alloys, stickers, text/photo sticker, spoiler, sheesha colour/tint,
  stance, neon, engine tuning, body kit. Ek baar paise dekar unlock karo, phir hamesha free.
- Lock/Unlock button ab sirf car ke andar aata hai, naye logo ke saath.
- PIYUSH_ADMIN_PANEL.html: bina login ka realtime admin panel (browser me seedha kholo).
  Firebase Realtime Database Rules me ye add karo (baaki rules waise hi rehne do):
      "admin": { ".read": true, ".write": true }
