v62
 - Hajri table/PDF/Purani hajri me Inactive labour nahi aate (Active + Completed aate hain).

v61
 - Hajri: ek Job card ke saal ke din 125 (pehle 100 tha) — "125 me baaki".

v60
 - Report tab ke neeche naya card "📋 Hajri — Job card ke hisaab se" (🙈 Chhupao / 👁️ Dikhao button).
 - Job card -> naam -> hajri, Kul hajri, 100 me baaki. Saal (April-March) ya Sabhi saal. PDF + WhatsApp.
 - ✏️ Purani hajri bharo: app se pehle ki hajri saal-wise ek saath bharo (Payment/Baaki par asar nahi).

v59 (fix)
 - Login card aur popup laptop par bahut chaude ho gaye the (v58 ki galti) — pehle jaisi sahi chaudai wapas.

v58
 - Do-device safety: ab save "merge" hota hai (naya jodha/edit/delete sirf apna hissa), dusre phone/laptop ka naya data nahi mitta.
 - Credit baaki aur Diya baaki alag: Khata list, Profile ledger, Mahine ka Hisaab (screen + PDF).
 - Phone: page side me slide nahi hota (sirf table apni jagah scroll). Laptop: chaudai limit.

v57: (1) Login screen par "Password bhool gaye?" — Email par naya Password banane ka link. (2) PIN bhool gaye: Email par link (Logout nahi) — link dabate hi owner Email verify, PIN hat jata hai, naya PIN lagate hain; ya Logout karke dobara Login. Firebase me "Email link" chalu hona chahiye (Authentication > Sign-in method > Email/Password > Email link). (3) Lock screen ab toast ke neeche (messages dikhte hain).
v56: (1) 🔒 PIN ताला (header ka 🔒): app khulte hi aur app se bahar jate hi ताला; auto-lock 1/5/15 min; Fingerprint/Face (phone par); 5 galat PIN par 30 sec ruk; PIN bhool gaye = Logout. (2) 📅 Saal/Season (header): April-March; Khata, Report, Kul Kamai par lagta hai; pichhle saal ka Baaki joDne ka tick. Default = Sabhi saal. (3) 📈 Kul Kamai: Labour Khata me; mahine-wise Payment/Mate Share/Diya/Mila/Baaki + poora saal. (4) ⚠️ Chetavni: Aadhaar likhte hi (12 ank / pehle se hai), Mila Baaki se zyada / Baaki nahi hote hue, Diya 10000+, same din same rakam dobara — Save se pehle pooch. (5) 📅 Mahine ka Hisaab (Khata card): har Labour ki ek pankti, PDF + WhatsApp. (6) 📊 Report: Ek date/Sabhi, Se-Tak, Kuch dates chunein; Print/PDF me har date ki hari patti (Kul Demand, Kul Payment, Labour, Mate), upar poore Report ka Kul, Demand Date kolum hata, Aadhaar chauda; 50 line/page.
v55: (1) Labour Khata me 🧮 Calculator: 2400-1400 jaisa hisaab, jawab live, apna keypad (sirf ank + - × ÷ ( ) .). Jawab seedha DIYA/MILA me bhar sakte ho. Diya/Mila/Edit ke Amount khane me bhi seedha hisaab likh sakte ho. (2) Khata popup ke sabse niche aur Profile History ke niche "Kul": Kul Baaki aaya / Kul Diya / Kul Mila / Ab ka Baaki. Labour PDF ke Khata me bhi Kul pankti. (3) Report Print/PDF: har page par 50 entry, khuli pankti, bade kolum (Din / Dar / Credit tareekh hataye), Aadhaar ke saath, kam margin.
v54: (1) Report me Aadhaar (screen, Print, PDF, search) — 12 ank 4-4-4. Print ab alag chhoti saaf table se: kam margin (4mm), ek page me 60+ entry, Mila ke tick/khane nahi chhapte, Comment sab khaali ho to column nahi. PDF me bhi 55 entry/page. (2) Bug: sirf-note Comment ab bhi pura Mila ban jata tha (migration flag load me gir jata tha) — theek. (3) Bug: galat JSON file Restore karne par data saaf ho jata tha — ab sahi backup na ho to roka, aur Labour/Demand ginti dikhti hai. (4) Bug: raat 12 se subah 5:30 tak aaj ki date kal ki aati thi — Bharat ki date. (5) Wapas (Undo): uske baad kuch aur badla ho to pehle poochta hai.
🆕 v40 — AC Credit ab 📒 Khata ke andar (Dashboard)
- Alag 🏦 tab hata; Dashboard ke Labour Khata me "🏦 AC Credit Dikhayein" button. Sare feature wahi: Search, Date filter, All Dates, Credited Date, Select All, Bulk AC Credit, Bulk Undo, ek-ek Credit/Undo, Credited Date badalna, Mate Status.
- Purane "AC Credit kholein" links seedha yahin kholte hain.

🆕 v39 — Khata ekdam simple (sirf Baaki Balance + Len-Den)
- Payment Credit hote hi uski entry Khata me judti hai (Baaki badhta hai). Koi "hissa / aadha / poora" nahi.
- Jis payment ke aage Comment likha hai (ya Bulk Diya se likha) uska Mila (credit) APNE-APNE ban jata hai. Jiske aage kuch nahi, uska sirf entry rehti hai.
- MILA ₹ / ADVANCE DIYA ₹ se seedhi entry. Entry par tap -> badlein/delete.
- Bulk Diya: Labour select + Comment + Save -> sabke Khata me Mila.

🆕 FINAL (v38) — Khata ab Khatabook jaisa, payment-wise
- Payment Credit hote hi uska aapka 50% hissa Labour ke Khata me "Baaki juda" (lal) me chadhta hai.
- "MILA ₹" (hara): Labour ne jo diya wo usi payment par lagta hai (aadha/poora). Zyada diya to agle baaki payment par.
- "ADVANCE DIYA ₹" (lal): pehle diya hua, agle baaki se kat jata hai.
- ⏳ icon: Sarkar ne jo payment Credit nahi kiye (Dashboard par sab Labour ke, Labour ke andar sirf usi ke). Wahin se "Credit hua ✔".
- 👥 Bulk Diya (Dashboard Khata): kai Labour select, Aadha/Poora/Fix, Comment, Save -> sabke Khata me chadh jata hai.
- Khata ki Entry par tap -> badlein / delete.
- Diya AC Credit aur Report me sirf dikhta hai; likhna sirf Khata (ya Bulk Diya) se.
- Payment Pending card hata, Khata ke upar ke Baaki cards hata, Form 6 + Form 10 PDF.

🧹 v37: Diya ab sirf Khata ki 🟢 MILE entry se (AC Credit/Report me sirf dikhta hai); Payment Pending card aur Dashboard ka duplicate Mate Share Baaki card hata diya.

🛠 v36: AC Credit / Undo karte hi Khata list turant update hoti hai (pehle refresh ke baad dikhti thi).

🆕 UPDATE 3 (v34)
- NREGA Form 6 (प्रपत्र-6): Form 10 ke chune hue Labour ke Naam + Jobcard auto-fill (5 naam per page, original jaisa); Khata ke upar ke Baaki cards hata diye (v35). Buttons: Form 10 + Form 6 (dono) / Sirf Form 10 / Sirf Form 6 / WhatsApp.

🆕 UPDATE 2 (v33)
- Khata me sirf Len-Den: "Aapko Milenge / Aap Denge" hata diya; sirf DIYE / MILE aur rakam.
- "Comment khali" wali alag list hata di (duplicate tha) — Khata me hi ⏳ Pending dikhta hai; "Sirf Pending" filter.
- Labour Profile History ab Labour Khata ke andar; har Labour ki alag PDF (Khata len-den ke saath) + sabka Khata PDF.

🆕 IS ROUND KE NAYE FEATURE
===========================
1. Dashboard me "📒 Labour Khata" (Khatabook jaisa): har labour ka balance, tap karo to ledger khulta hai.
   - Mate Share (50%) jab AC Credit hota hai to labour ke khate me "Aapko Milenge" me judta hai.
   - Labour ne jo "Diya" diya wo "Aapko Mile" (hara) me ghatta hai.
   - Neeche 🔴 Aapne Diye / 🟢 Aapko Mile se manual entry (amount, details, date).
2. AC Credit tab: Kul ₹ | Mate Share ₹ | Diya ₹ | Mate Status (✅ Mila / ⏳ Pending). Diya sirf Credited row me.
3. Comment sirf Report tab se edit hota hai (Demand List me ab sirf dikhta hai). Bulk comment pehle jaisa.
4. Payment Pending = khata view + "Khata Baaki PDF/WhatsApp". Comment khali wali list neeche.
5. Report: Diya, Baaki, Mate Status, "Sirf Pending", "Sabse Zyada Baaki Pehle", PDF/Print me bhi.
6. NREGA Form 10: Auto/Manual mode + ⭐ Priority (baaki 10-16 = 1 naam, 16 se zyada = 2 naam, 10 se kam = 1 naam + warning).
7. Cache v30 / app.js?v=32 (naya version lene ke liye hard refresh karo).

═══════════════════════════════════════════════════════════════
  Labour Job Card System — UPDATED VERSION
  Developed by Kurban Ali
═══════════════════════════════════════════════════════════════

🔧 IS ROUND KI FIXES:
──────────────────────
1. ✅ Bulk Import (CSV / Excel / PDF) — ab file me agar Sr.No /
   Serial No. jaisa koi column hai, to woh automatically IGNORE
   ho jaata hai (header ke naam se Jobcard No., Name, Aadhar No.,
   Status column khud dhoondhta hai). App khud apna number
   lagata hai, isliye Sr.No column import me kabhi consider
   nahi hota.

2. ✅ PDF se bhi Bulk Import ab possible hai (pehle sirf CSV/Excel
   tha) — text-based PDF ki table se Name / Jobcard / Aadhar /
   Status nikal leta hai. (Scanned/image PDF is se nahi chalega.)

3. ✅ Report PDF ab PORTRAIT mode me banta hai (pehle Landscape
   tha), aur ek page me jitni entries fit ho sakti hain utni
   aati hain — auto multi-page.

4. ✅ Report tab me "Export CSV" hata kar seedha "⬇️ PDF
   Download" button laga diya gaya — ab CSV nahi, asli PDF
   file download hoti hai.

5. ✅ "Developed by Kurban Ali" — Labour List, Report, aur
   NREGA Form 10 — teeno PDF/Print ke neeche pehle se hai,
   aur app footer me bhi hamesha dikhta hai.

6. ✅ Bottom navigation tabs — sirf icon (🏠 👷 🗂️ 🏦 📊 📄),
   koi naam text nahi — icons thoda bada bhi kar diya.

7. ✅ Comment column me har row ke saamne ek 💾 Save button
   add kiya gaya (Past tab ki Demand List me, aur Report tab
   me bhi) — ab type karke seedha usi button se save kar
   sakte hain.

8. ✅ Print / PDF me agar comment khaali hai, to us jagah
   khaali hi rahega — "comment" placeholder word ab print
   nahi hoga.

📁 FILES:
─────────
• app.js               ← UPDATED (v20)
• index.html            ← UPDATED
• service-worker.js     ← UPDATED (cache v18)
• manifest.json
• icon-192.svg
• icon-512.svg

🚀 INSTALL:
───────────
1. Ye sab files apne hosting/server pe upload karein (purani
   files replace karein)
2. Browser me HARD REFRESH: Ctrl+Shift+R
3. Service Worker clear karein (agar update na dikhe):
   F12 → Application → Service Workers → Unregister
4. App kholein

═══════════════════════════════════════════════════════════════

v42: AC Credit popup (Khata se khulta hai) me ab Comment (har row ka 💾) aur Bulk Comment bhi hai — comment likhte hi Khata me Mila entry ban jaati hai. Demand List se Bulk Comment hata diya. Neeche ka "Labour Profile History" hata diya (sab features Labour Khata me hain). Entry edit/delete Labour Khata ke andar pehle jaisa.

v43: AC popup me 3 tab — AC Credit / Demand List / Demand Dates. "Diya" column hata diya. Demand Dates me har date par goli (🟢 sab Credit, 🟠 kuch baaki, ⚪ koi nahi), baaki ginti, us din ka kul ₹, date dabane par highlight aur "🏦 AC" button (us date ka AC Credit khulta hai). Past tab se Demand List / Demand Dates hata diye (popup me aa gaye).

v44: Naya "➕ Entry" tab (Past ki jagah) — sub-tab: ⚡ Bulk Entry (Ek Paste) / ✍️ Manual Demand / 👷 Labour Jodo (Mustroll Paste + Bulk Import). Labour tab me ab sirf Labour List/Add. Password set/update header ke 🔑 icon ke popup me. Date chunne par custom calendar: jis date par Demand hai wo highlight (🟢 sab Credit, 🟠 kuch baaki, ⚪ Credit nahi); Manual Demand me chune hue Labour ki date mote kinare se. App ka look saaf kiya.

v45: "Kitna Mila" — AC popup, Report aur Bulk Diya me ✅ (poora hissa) ya amount likho; Khata me Mila entry apne-aap. Comment ab sirf note hai (hisaab par asar nahi); purane comment wali entries ek baar apne-aap Mila ban gayi. AC popup me bulk: ✅ Poora Mila / Apply Amount. Zyada amount par roak. Khata card me ➕ Labour Jodo (add, Import/Paste, List), ⬇️ Labour Download (CSV), ➕ Demand (Ek Paste, Manual) popup; har Labour par ✏️/🗑️. Labour aur Entry tab hata diye — ab Khata / Report / Form.

v46: "⏳ Credit baaki" ab seedha AC popup kholta hai (sirf Credit nahi hue; Labour ke Khata ka ⏳ sirf usi Labour ke). Alag "AC Credit" button hata diya. AC popup aur Report dono me Bulk: Comment + Kitna Mila ek saath (jo khana khaali ho use chhua nahi jata), aur ✅ Poora Mila. Report me row-select checkbox. Khata list me naam ke aage ka "Mila/Pending" nishan hata diya; naam ke neeche Jobcard + Aadhaar.

v47: Phone-first (iPhone + Android) + laptop: iPhone par input zoom band (16px), safe-area (notch / home bar), popup phone par neeche se khulta hai (bottom sheet), Report ke filter chips, summary cards 3 ek line me, chhote buttons/khane/table, "Developed by" patti ab fixed nahi (jagah bachi), page aada nahi khisakta. Laptop: tab-patti beech me chhoti, popup 760px, cards chaude.

v53: (1) Khata me "Advance diya" ki jagah "Diya" — Diya baaki me JUDTA hai (pehle ghatta tha). Mila se baaki ghatta hai; labour zyada de to apne-aap minus. Rang: plus 🟢 hara (labour se lena), minus 🔴 laal (labour ko dena). (2) "Credit baaki" ek hi jagah (button). (3) Report me Labour ₹ (labour share) column, print/PDF me bhi.
v52: (1) Popup me text select karke bahar chhodne par popup band hota tha — theek. (2) Report: naam/Jobcard search, Demand Date column (print/PDF me bhi). (3) Report me ☑ Mila tick: tick = poora hissa, phir amount kam kar sakte ho; Mila likha ho to ✅ Mila dikhta hai (Pending nahi) aur baaki Khata me judta rehta hai; Khata me "Demand .. : diya ₹X, baaki ₹Y". (4) Labour list, AC Credit, Demand list me bhi Report jaisi khidki + atka naam + ◀ ▶ + poori row highlight.
v51: Report: chuni row poori highlight (row par dabao = select), laptop par bhi slider moti + ◀ Left / Right ▶ buttons, naam column fix chaudai, table khidki laptop par bhi screen me poori.
v50: Report table ab apni ooncha khidki me hai — upar-neeche aur dayen-bayen wahin chalta hai, slider hamesha dikhta hai; heading + (tik, naam) atke rahte hain; phone par # aur Jobcard column chhupe (Print/PDF me poore). 
v49: (1) Form 10/6 me 💾 Save ki hui list — labour chuno, date + note likho, Save; chip dabao to naam wapas, phir hatao/jodo; Download par apne-aap save. Backup me bhi jati hai. (2) 🔍 Gadbad jaanch — Khata me bataon se hi khulti hai, sirf dikhati hai.
v48: (1) Khata card me "Aaj ka kaam" patti — Credit baaki / Mila baaki ginti (dabao to seedha khule). (2) Har Labour ki pankti par 💰 Mila (popup, sabse purane payment par lagta hai) aur 📲 WhatsApp. (3) Hafte me ek baar "Backup lo" yaad. (4) ↩️ Wapas (Undo) — Bulk Credit/Mila/Comment/Diya aur Quick Mila ke liye (aakhri 5). (5) Khata search me Aadhaar bhi. (6) Report me rows tik karoge to Print/PDF me sirf wahi. (7) Form 10/6 me pichhli chuni hui Labour yaad rehti hain.
