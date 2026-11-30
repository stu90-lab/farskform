# FarskForm PWA

Mobiltilpasset treningsapp klar for GitHub Pages.

## Publiser på GitHub Pages

1. Opprett et offentlig repository, for eksempel `farskform`.
2. Pakk ut ZIP-filen.
3. Last opp **innholdet** i denne mappen til toppnivået i repositoryet. `index.html` skal ligge i roten, ikke inni en ekstra mappe.
4. Gå til **Settings → Pages**.
5. Under **Build and deployment**, velg **Deploy from a branch**.
6. Velg `main` og `/ (root)`, og trykk **Save**.
7. Vent noen minutter. Adressen blir normalt `https://BRUKERNAVN.github.io/farskform/`.

## Installer på iPhone

1. Åpne den publiserte adressen i Safari.
2. Trykk Del-knappen.
3. Velg **Legg til på Hjem-skjermen** og deretter **Legg til**.

## Lagring og personvern

Treningshistorikk lagres i `localStorage` på enheten. Ingen registrerte trenings- eller helseopplysninger legges i GitHub-repositoryet. Bruk Data-fanen til å eksportere sikkerhetskopi. Sletting av Safari-nettstedsdata kan ellers slette historikken.

## Oppdatering

Last opp endrede filer til samme repository. Ved endringer i appfilene bør cache-navnet i `sw.js` endres, for eksempel fra `farskform-v1.0.0` til `farskform-v1.0.1`, slik at installerte versjoner oppdateres raskere.
