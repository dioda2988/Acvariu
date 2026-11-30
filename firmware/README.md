# Firmware acvariu

- `master_claude.bin` - placa master (ESP32-S3)
- `slave_cloude.bin` - placa slave (ESP32)
- `VERSIUNE` - tag-ul release-ului. Cand se schimba, workflow-ul `Publica firmware` creeaza automat Release-ul,
  iar placile il vad la "Cauta update pe GitHub".

Fisierele publice NU contin parole: Wi-Fi, parolele web si cheile SinricPro raman cele salvate in memoria placilor.

build-2: deblocare automata a protectiei de pH (2 min sub limita), buton de deblocare 30 min,
update din GitHub, reparatie la salvarea datei de calibrare.
