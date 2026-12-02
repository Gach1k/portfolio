---
layout: default
---

# Portofoliu de Laborator – Dezvoltarea Aplicațiilor Mobile

- **Student:** [Gurduza Ion]
- **Grupa:** [IT-2401]
- **Instituția:** [UTM Centrul Universitar "B.P.Hasdeu" din Cahul]

Bine ați venit în portofoliul meu! Aici găsiți lucrările de laborator la disciplina Dezvoltarea Aplicațiilor Mobile: pentru fiecare, o scurtă descriere, arhiva cu codul sursă, un link către Snack și o demonstrație video.

---

## Laboratorul 4: Catalog de produse din API public cu detalii și căutare

- **Descriere:** Aplicație React Native care încarcă produsele de la API-ul public DummyJSON și le afișează într-o listă sortată alfabetic. Utilizatorul poate căuta produse pe măsură ce scrie și poate filtra lista după categorie (butoanele de categorie, inclusiv „Toate”). Fiecare produs poate fi marcat ca favorit cu o inimioară. La atingerea unui produs se deschide un ecran separat (Stack Navigator), care primește ID-ul produsului și își încarcă detaliile de la server.
- **Arhivă cu codul:** [Descarcă lab4.zip](lab4/lab4.zip)
- **Link util:** [Deschide în Snack](https://snack.expo.dev/@vane0k/fe9156)
- **Demonstrație video:**

  ![Demo Lab 4](videos/lab4.gif)

---

## Laboratorul 5.1: Încărcare pe pagini, refresh și mesaje de eroare

- **Descriere:** Lista de produse nu este încărcată integral, ci în pagini de câte 20 de elemente, folosind parametrii `limit` și `skip` ai DummyJSON. Următoarea pagină se cere automat când utilizatorul ajunge aproape de finalul listei (`onEndReached` în FlatList), iar tragerea listei în jos o reîmprospătează (RefreshControl). Erorile sunt tratate separat, în trei situații: la prima încărcare, la refresh și la încărcarea paginii următoare, fiecare cu propriul mesaj.
- **Arhivă cu codul:** [Descarcă lab5_s1.zip](lab5_s1/lab5_s1.zip)
- **Link util:** [Deschide în Snack](https://snack.expo.dev/@vane0k/b4621e?platform=web)
- **Demonstrație video:**

  ![Demo Lab 5.1](videos/lab5_s1.gif)

---

## Laboratorul 5.2: Bară de progres și cronometru cu hook-uri React

- **Descriere:** Două componente independente, construite cu `useState`, `useEffect` și `setInterval`. Prima este o bară de progres care simulează o încărcare: la apăsarea butonului Start crește cu 10% la fiecare 400 ms, afișează valoarea în procente și se oprește singură la 100%. A doua este un cronometru în format minute:secunde, cu butoanele Start, Stop și Reset. În ambele componente intervalul este oprit corect (`clearInterval`) când nu mai este necesar.
- **Arhivă cu codul:** [Descarcă lab5_s2.zip](lab5_s2/lab5_s2.zip)
- **Link util:** [Deschide în Snack](https://snack.expo.dev/@vane0k/33857e)
- **Demonstrație video:**

  ![Demo Lab 5.2](videos/lab5_s2.gif)

---

## Laboratorul 6: Autentificare și notițe salvate local

- **Descriere:** Aplicația permite autentificarea (login) și deconectarea (logout) prin API-ul DummyJSON. După login, tokenul primit este salvat pe dispozitiv: în SecureStore pe Android și iOS, iar pe Web în AsyncStorage, care nu este securizat. La repornirea aplicației sesiunea este restaurată automat: tokenul salvat este verificat pe server, iar dacă este valid, utilizatorul rămâne conectat. Fiecare utilizator are propriile notițe, salvate în AsyncStorage sub o cheie care conține ID-ul lui, așa că notițele unui cont nu apar la alt cont.
- **Arhivă cu codul:** [Descarcă lab6.zip](lab6/lab6.zip)
- **Link util:** [Deschide în Snack](https://snack.expo.dev/@vane0k/606001)
- **Demonstrație video:**

  ![Demo Lab 6](videos/lab6.gif)

---

## Laboratorul 7: Jurnal foto cu cameră și galerie, plus scanner QR

- **Descriere:** Jurnal foto în care utilizatorul poate face o poză cu camera (`launchCameraAsync`) sau poate alege una din galerie (`expo-image-picker`), poate adăuga o descriere și poate șterge intrarea după confirmare. Dacă utilizatorul renunță, aplicația nu face nimic. Fotografia este copiată într-un folder permanent al aplicației (`expo-file-system`), iar în AsyncStorage se păstrează doar numele fișierului și descrierea, ca intrările să rămână și după repornire. A doua parte este un scanner de coduri QR (`expo-camera`): dacă permisiunea a fost refuzată definitiv, utilizatorul este trimis în setări, iar un link găsit în cod se deschide doar după confirmare.
- **Arhivă cu codul:** [Descarcă lab7.zip](lab7/lab7.zip)
- **Link util:** [Deschide în Snack](https://snack.expo.dev/@vane0k/a0cc9c?platform=web)
- **Demonstrație video:**

  ![Demo Lab 7](videos/lab7.gif)

---

## Laboratorul 8: Hartă și geolocație – „Găsește cea mai apropiată cafenea”

- **Descriere:** Aplicația află poziția utilizatorului (`expo-location`) și caută cafenele pe o rază de 1,5 km, folosind date din OpenStreetMap (Overpass API). Rezultatele apar pe o hartă (`react-native-maps`) și într-o listă. Distanța până la fiecare cafenea este calculată cu formula Haversine, iar lista este ordonată de la cea mai apropiată. Dacă interogarea eșuează sau nu există rezultate, aplicația afișează un mesaj și trece la date demonstrative. Poziția este urmărită în timp real (`watchPositionAsync`, la fiecare ~25 m), cu oprirea urmăririi când ecranul se închide. Din aplicație se poate deschide traseul către cafeneaua aleasă în Google Maps.
- **Arhivă cu codul:** [Descarcă lab8.zip](lab8/lab8.zip)
- **Link util:** [Deschide în Snack](https://snack.expo.dev/@vane0k/8f060d?platform=android)
- **Demonstrație video:**

  ![Demo Lab 8](videos/lab8.gif)

---

## Laboratorul 9: Aplicație de remindere cu notificări locale

- **Descriere:** Aplicație de remindere realizată cu `expo-notifications`. Utilizatorul poate programa o notificare după un interval de timp, la un moment exact (peste un număr de minute) sau în fiecare zi la o oră aleasă, cu validarea valorilor introduse. Pentru Android este creat un canal de notificări, înaintea cererii permisiunii. Lista de remindere este salvată în AsyncStorage și comparată cu notificările programate în sistem, ca cele două să rămână sincronizate. Aplicația reacționează și atunci când utilizatorul apasă pe o notificare, iar reminderele pot fi anulate pe rând sau toate odată.
- **Arhivă cu codul:** [Descarcă lab9.zip](lab9/lab9.zip)
- **Link util:** [Deschide în Snack](https://snack.expo.dev/@vane0k/f9d2af?platform=android)
- **Demonstrație video:**

  ![Demo Lab 9](videos/lab9.gif)

---

## Laboratorul 10: Stare globală cu Context API și temă luminoasă/întunecată

- **Descriere:** Aplicația din laboratorul 6 (login și notițe) a fost reorganizată cu Context API, pentru a nu mai transmite datele prin props între ecrane. `AuthContext` gestionează sesiunea utilizatorului, iar `NotesContext` gestionează notițele, cu un reducer (`useReducer`) și cu două contexte separate: unul pentru stare, care se schimbă des, și unul pentru acțiuni, care rămâne stabil. Funcțiile și valorile contextelor sunt memorate cu `useCallback` și `useMemo`, pentru a evita redesenări inutile. Un al treilea context, `ThemeContext`, comută între tema luminoasă și cea întunecată, iar alegerea este salvată în AsyncStorage și păstrată la următoarea deschidere.
- **Arhivă cu codul:** [Descarcă lab10.zip](lab10/lab10.zip)
- **Link util:** [Deschide în Snack](https://snack.expo.dev/@vane0k/5c02cc?platform=web)
- **Demonstrație video:**

  ![Demo Lab 10](videos/lab10.gif)

---

## Laboratorul 11: Build Android (APK) cu EAS Build

- **Descriere:** Aplicația „Build Info” afișează informații despre build-ul în care rulează: numele din `app.json`, platforma, mediul de execuție (Expo Go sau build de release), ID-ul aplicației, versiunea cu codul de build, mediul (`EXPO_PUBLIC_APP_ENV`) și gazda serverului API. Cu ea am comparat comportamentul în Expo Go și în APK, inclusiv diferența dintre citirea statică a variabilelor `process.env.EXPO_PUBLIC_*`, care sunt înlocuite la compilare, și citirea dinamică, care nu este. APK-ul este generat cu EAS Build, folosind în `eas.json` profilul `preview` (tip APK, versiune incrementată automat, variabile de mediu pentru build). Funcțiile de formatare sunt separate în `buildInfo.js` și verificate cu un mic test.
- **Arhivă cu codul:** [Descarcă lab11.zip](lab11/lab11.zip)
- **Link util:** [Descarcă APK-ul]((https://github.com/Gach1k/portfolio/releases/download/v1.0.0/build-info.apk))
- **Demonstrație video:**

  ![Demo Lab 11](videos/lab11.gif)

---

## Tehnologii utilizate

- **Framework-uri și limbaje:** React Native, Expo, JavaScript
- **Instrumente:** Git, GitHub Pages, VS Code, EAS Build

---

© 2026 – [Gurduza Ion] | Grupa [IT-2401]
