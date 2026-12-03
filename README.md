# Arendal-Moske

Offisiell nettside for Arendal Moské — https://saladahmed.github.io/Arendal-Moske/

## Sida bogga u shaqeeyo

| Qayb | Meesha ay ku jirto |
|---|---|
| Code-ka bogga oo dhan (design, 4 luqadood, waqtiyada salaadda, admin) | `index.html` (repo-gan) |
| Xogta bogga (Hayada, munaasabadaha, wararka, muxaadarooyinka, telefoonka, Jimcaha…) | Firebase Firestore → `site_content` |
| Admin-ada (owner + admin) | Firebase Firestore → `admins` |
| Email-yada Subscribe | Firebase Firestore → `subscribers` (admin kaliya ayaa arki kara) |
| Login | Firebase Authentication (Email/Password) |
| Rules-ka amniga | Firebase console → Firestore → Rules (nuqul: `firestore.rules`) |

Mashruuca Firebase: **arendal-moske** (Spark – bilaash).

## Waqtiyada salaadda

- Habka caadiga ah: **jadwalka IKSA 2026** (iksa.no/arendal-bonnetider-aar), waa la mid prayers.iksa.no.
- Sannadaha kale: jadwalka 2026 isla taariikhda + saxid DST (farqi 1–2 daqiiqo) — cusboonaysii marka IKSA soo saarto jadwalka cusub.
- Admin: Bønnetider → ⚙️ Habka waqtiyada salaadda (IKSA / gacan / xisaab toos ah) iyo daqiiqadaha Iqaamah.
- Jimcaha: Bønnetider → ✏️ Endre → Jumu'ah (hadda 12:30).

## Admin

- Gal: **Admin Login** (kor) → email + password. "Ilowday password-ka?" ayaa jira.
- **Owner** (👑) kaliya ayaa ku dari kara / ka saari kara admin: ✓ magacaaga → 👥 Maamul admin-ada.
- Admin (🛡️) wuu beddeli karaa xogta bogga, laakiin admin kale ma abuuri karo.

## Kayd (backup)

- `firestore.rules` — nuqul Rules-ka Firestore.
- `backup.json` — nuqul xogta `site_content` (2026-12-03). Telefoonka/email-ka xubnaha Hayada, subscribers iyo admin-ada **kuma jiraan** (repo-gu waa public).
- `website-kode/` — koodkii hore ee Lovable (lama isticmaalo).

## Weli la sugayo

- Link-ga WhatsApp group-ka (Kontakt → ✏️ Beddel WhatsApp)
- Stripe Payment Link (Donasjon → ✏️ Beddel link-yada deeqda) — ilaa intaas kaadh bangi waa qarsoon yahay
- Cloudinary (soo gelinta sawirrada Galleri-ga)
