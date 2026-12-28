# ROMANIA DIGITAL — prototip 0.1.0

Portal civic demonstrativ, responsive și instalabil ca PWA. Proiectul NU este oficial și nu este afiliat Guvernului României, Parlamentului, AUR sau lui George Simion. Utilizarea numelui și integrarea identității unei persoane/instituții într-un produs oficial necesită acord scris.

## Pornire locală
Deschide `index.html` în browser pentru previzualizare. Pentru PWA/service worker, rulează printr-un server local sau publică pe HTTPS.

## Publicare GitHub Pages
1. Creează un repository GitHub nou.
2. Încarcă toate fișierele din acest director în rădăcina repository-ului.
3. Settings → Pages → Deploy from a branch → `main` / `/root`.
4. Așteaptă publicarea și deschide URL-ul afișat de GitHub.

## Android
Această versiune este un PWA: pe Android, deschide URL-ul HTTPS în Chrome și alege Install app / Add to Home screen. Pentru APK/AAB nativ sau Trusted Web Activity, sunt necesare configurarea domeniului, semnarea aplicației și contul de dezvoltator Google Play.

## Arhitectură
- Frontend: HTML/CSS/JavaScript static, fără framework.
- PWA: manifest + service worker pentru instalare și cache de bază.
- Surse: linkuri directe către instituții și profiluri publice.
- Backend: neimplementat în această etapă. Nu colectează date, nu are conturi, formulare sau API-uri.
- AI: neconectat. Orice asistent legislativ viitor trebuie să citeze documentele-sursă și să distingă rezumatul de textul legal.

## Etape următoare
1. Validarea domeniului și a identității vizuale cu titularii drepturilor.
2. Acord scris și roluri clare de administrare.
3. Cerințe funcționale și API-uri oficiale permise.
4. Backend securizat, autentificare, audit și politici GDPR.
5. Testare accesibilitate, securitate și protecția datelor.
6. Build Android și publicare numai după aprobările necesare.

## Surse publice de pornire
- https://www.cdep.ro/
- https://www.senat.ro/
- https://www.gov.ro/
- https://legislatie.just.ro/
- https://www.dataprotection.ro/
- https://georgesimion.ro/
- https://georgesimion.com/

Verifică periodic URL-urile și datele din sursele originale. Nu considera linkurile din prototip drept o aprobare de colaborare.
