# Firmware acvariu

- `master_claude.bin` - placa master (ESP32-S3)
- `slave_cloude.bin` - placa slave (ESP32)
- `VERSIUNE` - tag-ul release-ului. Cand se schimba, workflow-ul `Publica firmware` creeaza automat Release-ul,
  iar placile il vad la "Cauta update pe GitHub".

Fisierele publice NU contin parole: Wi-Fi, parolele web si cheile SinricPro raman cele salvate in memoria placilor.

build-2: deblocare automata a protectiei de pH (2 min sub limita), buton de deblocare 30 min,
update din GitHub, reparatie la salvarea datei de calibrare.

build-3: senzor de temperatura defect (incalzitorul lui se opreste + alarma), limita de supraincalzire 30 C pe slave,
ora de pe internet cand ceasul RTC cade (fara ora deloc -> CO2 oprit), notificari pe telefon prin ntfy,
jurnal de evenimente (/jurnal pe master, card pe slave), starea sondei pH dupa calibrare, timp CO2 pe zi,
revenire automata la versiunea veche daca un update da eroare in primele 2 minute, cautare automata de update,
praguri ventilator aer setabile din web.

build-4: pentru fiecare tip de notificare alegi pe pagina masterului cat de zgomotoasa e (urgenta, importanta, normala, discreta, oprita).

build-5: un singur buton Instaleaza pe master actualizeaza tot sistemul (masterul descarca fisierul slave-ului si i-l trimite prin reteaua locala, cu reincercari), canalul ntfy in litere mici, reincercari la update-ul din GitHub, semnal Wi-Fi afisat pe slave.

build-6: slave-ul nu mai cauta singur pe GitHub (update-urile vin prin master), fara buton de revenire pe slave.

build-7: CO2 porneste oprit la repornire, senzorii de temperatura recunoscuti dupa adresa, pragul de siguranta pH al slave-ului vine de la master, parola pe incarcarea animatiilor, ecran nou (bara de stare, grafic pH 6 ore, alarme care se rotesc, lumina redusa noaptea), butoane Inapoi unificate.

build-8: paginile web impartite pe sectiuni (pe prima pagina doar ce se vede dintr-o privire, restul pe butoane), pagina de update se reincarca singura la 2 secunde si cat timp placa reporneste.

build-9: slave-ul are port separat (8080) pentru comenzile masterului, ca pagina web deschisa pe slave sa nu mai blocheze legatura

build-10: buton Opreste CO2 pe ecran (Componente) si pe web: opreste CO2 pana cand pH-ul urca iar la pragul de pornire

build-11: economie baterie pe master: ecran redus toata ziua cu aceeasi ora, fara animatie cat ecranul e redus, hotspot doar cand pica reteaua, procesor 160 MHz (setabil 240 din web), pauza in bucla

build-12: graficul temperaturii aerului de la 18 la 32 C (inainte 23-28, sub 23 aparea linie plata); aerul e rosu doar sub 18 / peste 32

build-13: slave-ul tine singur temperaturile cand pica legatura cu masterul (router cazut); grafic pH 3/6/12/24h pe web si pe ecran

build-14: pornire manuala CO2 (ecran si web): merge pana pH ajunge la pragul de oprire sau pana o opresti manual; protectiile raman active

build-15: becul de test eliminat (banda Bec de sub graficul pH si butoanele lui)

build-16: textul TA de pe ecranul masterului se vede iar intreg (din build-12 iesea in afara ecranului); bulele nu mai trec peste TA si T2
