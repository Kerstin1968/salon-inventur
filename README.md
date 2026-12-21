# Salon-Inventur

Web-App für die jährliche Inventur zum 31.12. in zwei Salons.

- Artikelgruppen mit gemeinsamem Einkaufspreis (z. B. eine Farbserie), beliebig viele Strichcodes pro Gruppe
- Scannen mit der Handykamera (live), mit Bluetooth-Handscanner oder per Eintippen
- Getrennte Inventurlisten pro Salon, Export als Excel, PDF und CSV
- Daten bleiben nur auf dem Gerät (localStorage), kein Server, kein Konto
- Mehrere Geräte: Artikelliste weitergeben, Zähldateien zurückschicken und addieren
- Funktioniert nach dem ersten Aufruf auch offline (Service Worker)

Mitgelieferte Bibliotheken in `vendor/`: barcode-detector 3.2.5 mit zxing-wasm 3.1.8 (Strichcodes), SheetJS 0.18.5 (Excel), jsPDF 2.5.2 und jspdf-autotable 3.8.4 (PDF), Tesseract.js 7.0.0 mit eng-Daten (Texterkennung der EAN-Ziffern, offline).
