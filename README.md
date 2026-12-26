# Maktab maslahatçilari KPI tizimi

Maktab maslahatçilarining faoliyatini nazorat qiliş, ularga metodik yordam körsatiş va rağbatlantiriş uçun KPI baholaş tizimi (8 mezon — har oy 100 ball, 12 oy — yillik reyting).

**Namuna (demo) versiya:** https://bahrilloutamurodov.github.io/KPI-tizimi/

Demo versiyadagi barça ma'lumotlar soxta. Ular faqat foydalanuvçining öz brauzerida saqlanadi va boşqalarga körinmaydi. "Qaytadan boşlaş" havolasi namuna ma'lumotlarni tiklaydi.

## Imkoniyatlar

- **Kiriş:** administrator, viloyat va tuman (şahar) mutaxassislari, maslahatçilar va kuzatuvçilar uçun alohida kiriş; mutaxassislar uçun kiriş kodi.
- **Ierarxiya:** Respublika viloyat mutaxassislarini, viloyat mutaxassisi tuman mutaxassislarini biriktiradi, tuman mutaxassisi maslahatçilarni qöşadi. 14 hudud, 208 ta tuman va şahar.
- **Baholaş:** ballni faqat tuman (şahar) mutaxassisi kiritadi; mezonlar böyiça izoh, maslahatçining 5 kun içida e'tiroz bildirişi.
- **Maslahatçi sahifasi:** rasm, bajarilgan işlar (dalil havolasi bilan), yutuq va sertifikatlar, natija körsatkiçlari.
- **Monitoring:** Respublika har oy qöşimça monitoring topşiriqlarini beradi.
- **Bosh sahifa:** yangiliklar kartalari (muqova rasmi, turkum, sana), umumiy statistika paneli (maktablar, arizalar, maslahatçilar, vakant maktablar, zaxira nomzodlar), yoş va gender/ma'lumot taqsimoti, rangli Respublika xaritasi.
- **Maslahatçilar portfoliosi:** til va menejerlik sertifikatlari, malaka sertifikatlari, tanlov ğoliblari; maslahatçi hujjatni öz sahifasidan yuklaydi.
- **Resurslar:** 8 ta Word şablon (böş va töldirilgan namuna), hujjatlar kutubxonasi (yil/turkum filtri, qidiruv, sahifalaş), sahifalar bahosi.
- **Vositalar:** tadbir va karyera sessiyalari jurnali (oldin/keyin natija), hamkorlar reyestri, 5 kunlik vaqt taqsimoti kalkulyatori, kompetensiya böyiça özini baholaş, maslahat xonasi holati, yangi maslahatçining 3 oylik boşlanğiç reja; hududiy mutaxassislar uçun jamlanma.
- **Maslahatçi AI:** maslahatçi, mutaxassis, ota-ona va öquvçi uçun AI yordamçi (faqat claude.ai orqali oçilganda işlaydi).
- **Kadrlar zaxirasi:** tanlov bosqiçlari va lavozim profili.
- **Tahlil:** Özbekiston xaritasi, erkak/ayol nisbati, maslahatçilar darajalari, xavf guruhi, baholaş adolatini tekşiriş, nominatsiyalar, Word/CSV hisobotlar, özgarişlar tarixi.
- **Maslahatçi portfoliosi:** sertifikat, diplom va tanlov yutuqlari alohida bölimda; tuman mutaxassisi tasdiqlaydi.
- **Tanlovlar:** kitobxonlik, loyihalar, metodik işlanma va boşqa tanlovlar: e'lon qiliş, iş topşiriş, ğoliblarni belgilaş.
- **Kun sözi:** boş sahifada har kuni yangi maqol yoki hikmat va bugungi eslatmalar.
- **Murojaat boti:** mavzu tanlab savol yuboriş va mutaxassisdan javob oliş; sahifa pastida aloqa ma'lumotlari (administrator töldiradi).
- **Dizayn:** «Kelajak markazlari» brendbuki ranglari va stikerlari, guruhlangan yon menyu, telefonda pastki tezkor menyu. Ikonkalar: [Phosphor Icons](https://phosphoricons.com) (MIT). Sarlavha şrifti: Sofia Sans Condensed (SIL OFL).

## Fayllar

- `index.html` — joriy versiya (yagona HTML fayl).
- `eski/index_v1.html` — avvalgi versiya.

Haqiqiy foydalaniş uçun umumiy ma'lumotlar bazasi claude.ai artefakti orqali işlaydi. Rasmiy davlat tizimi sifatida joriy etişda ma'lumotlarni Özbekistondagi serverga köçiriş va OneID orqali kiriş talab etiladi.
