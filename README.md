# Zeszyt treningowy

Prosta aplikacja-zeszyt na siłownię: zapisujesz plan (listę ćwiczeń), a na treningu dopisujesz serie z ciężarem i powtórzeniami. Bez kont, rankingów i grywalizacji.

- Działa w przeglądarce telefonu, można ją dodać do ekranu głównego i używać offline.
- Dane są tylko w telefonie (localStorage). W aplikacji jest przycisk „Zapisz kopię” / „Wczytaj kopię”.
- Cała aplikacja to statyczne pliki: `index.html`, `manifest.webmanifest`, `sw.js` i ikony. Hostowana na GitHub Pages.

Po zmianie plików podbij wersję `V` w `sw.js`, żeby telefony pobrały nową wersję.
