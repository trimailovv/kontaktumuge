# Kontaktų mugė – svetainė

VU MF Kontaktų mugės registracijos svetainė: https://kontaktumuge.lt

Organizuoja Vilniaus universiteto Studentų atstovybė Medicinos fakultete (VU SA MF).

## Kaip pažymėti vietos užimtumą

1. Atsidarykite https://kontaktumuge.lt/#redaguoti
2. Įveskite GitHub raktą ir paspauskite „Prisijungti“. Raktą reikia įvesti tik vieną kartą: jis išsaugomas toje naršyklėje.
3. Žemėlapyje paspauskite vietą, pasirinkite būseną (Laisva, Rezervuota, Užimta, Nepardavinėjama), įrašykite įmonę ir paspauskite „Išsaugoti ir paskelbti“.

Lankytojai pakeitimą pamatys per 1–2 minutes. Kiekvienas pakeitimas lieka saugyklos istorijoje (skiltis „Commits“), todėl prireikus jį galima atstatyti.

Ten pat, „Puslapio nustatymuose“, keičiama registracijos formos nuoroda ir kontaktinis el. paštas.

## Kaip susikurti raktą

1. GitHub: profilio nuotrauka → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. **Token name:** Kontaktų mugės svetainė.
3. **Expiration:** pasirinkite datą po mugės, pvz., 2027-03-31.
4. **Repository access:** **Only select repositories** → `kontaktumuge`.
5. **Permissions** → **Repository permissions** → **Contents:** **Read and write**.
6. Paspauskite **Generate token** ir nukopijuokite raktą. Jis rodomas tik vieną kartą.

Raktu nesidalinkite, neįrašykite jo į failus ir nesiųskite el. paštu. Jei jis nutekėtų, ištrinkite jį toje pačioje GitHub skiltyje ir susikurkite naują.

## Kas kur

- `index.html` – svetainė.
- `data/state.json` – vietų užimtumas ir puslapio nustatymai.
- `og.jpg` – paveikslėlis, rodomas pasidalijus nuoroda.
- `fonts/` – pagrindinis šriftas GT Walsheim (Regular, Bold; VU MF prekės ženklo šriftas, naudojamas VU MF leidimu) ir atsarginis Gabarito (SIL Open Font License, žr. `fonts/OFL.txt`).
- `CNAME` – svetainės domenas.

## Svarbu

Ši saugykla vieša: visi failai, taip pat `data/state.json`, matomi bet kam. Rašykite tik tai, ką galima rodyti viešai (įmonės pavadinimą prie užimtos vietos). Vidines pastabas laikykite vietų sekimo lentelėje.
