# Còpies de seguretat amb Duplicati

**Alumne:** Toni Correa
**Data:** 15/12/2026
**Màquina:** Windows 11 a VirtualBox

---

## 1. Què he de fer

He de fer còpies de seguretat de `C:\Users` amb Duplicati, seguint l'esquema 3-2-1:

- **3 còpies:** les dades originals, la còpia al disc `D:` i la còpia a Google Drive.
- **2 llocs diferents:** el disc i el núvol.
- **1 còpia fora de l'ordinador:** la de Google Drive.

| | Còpia local | Còpia a Drive |
|---|---|---|
| **Què copio** | `C:\Users` | `C:\Users` |
| **On** | `D:\DuplicatiLocal` | Carpeta `DuplicatiToni` |
| **Quan** | Cada hora | Cada dia a les 18:00 |

La còpia local és ràpida i la faig sovint. La de Drive em serveix si es trenca l'ordinador.

La primera còpia ho guarda tot. Les següents només guarden els canvis.

---

## 2. Preparació

### Segon disc

![Segon disc](./img/cap1.png)

He afegit un disc de 10 GB a la màquina virtual. Després l'he formatat en NTFS i li he posat `Backups (D:)`.

### Instal·lar Duplicati

![Duplicati instal·lat](./img/cap2.png)

He baixat Duplicati de la web oficial i l'he instal·lat. S'obre al navegador, a `http://127.0.0.1:8200`.

---

## 3. Còpia local

### Nom i contrasenya

![Nom i contrasenya](./img/cap3.png)

Li he posat un nom, el xifratge AES-256 i una contrasenya.

### Què copio

![Carpeta C:\Users](./img/cap4.png)

He triat `C:\Users` i he posat un filtre per no copiar els fitxers temporals.

### On ho guardo

![Carpeta al disc D:](./img/cap5.png)

Ho guardo al disc `D:`, a la carpeta `DuplicatiLocal`.

### Horari

![Cada hora](./img/cap6.png)

Es fa cada hora, tots els dies.

### Opcions

![Opcions](./img/cap7.png)

He triat la retenció intel·ligent, que esborra sola les còpies antigues. Els fitxers es guarden en trossos de 50 MB.

### Resultat

![Còpia feta](./img/cap8.png)

![Fitxers al disc D:](./img/cap9.png)

La còpia s'ha fet bé. Al disc `D:` hi ha els fitxers xifrats (`.aes`).

---

## 4. Còpia a Google Drive

### Nom i contrasenya

![Nom i contrasenya](./img/cap10.png)

He creat una altra còpia, també amb AES-256 i contrasenya.

### Què copio

![Carpeta C:\Users](./img/cap11.png)

Torno a copiar `C:\Users`, sense els fitxers temporals ni la memòria cau.

### On ho guardo

![Google Drive connectat](./img/cap12.png)

He triat Google Drive i he entrat amb un compte que no és el de l'escola. La prova de connexió ha sortit bé.

### Horari

![Cada dia a les 18:00](./img/cap13.png)

Es fa cada dia a les 18:00.

### Opcions

![Opcions](./img/cap14.png)

He posat la mateixa retenció que a la còpia local.

### Resultat

![Fitxers a Drive](./img/cap15.png)

Per provar-la, he fet la primera còpia a mà amb el botó **Start**. Els fitxers xifrats ja són a Drive.

---

## 5. Comprovació

### Fitxers nous

![Fitxers nous a Documents](./img/cap16.png)

Després de la primera còpia local he creat tres fitxers a `Documents`.

### Còpia automàtica

![Fitxers dins de la còpia](./img/cap17.png)

A les 17:00 la còpia local s'ha fet sola i els fitxers nous hi són.

### Les dues còpies

![Les dues còpies fetes](./img/cap19.png)

Les dues còpies estan fetes i programades.

---

## 6. Problemes que he tingut

**El filtre de la còpia local no funcionava**, perquè hi havia un espai de més a la ruta (`C: \Users`). L'he canviat i ara ja no copia els temporals.

![Filtre arreglat](./img/cap18.png)

**Duplicati mostra avisos**, perquè no pot copiar algunes carpetes de Windows. Els que he mirat no són dels meus documents.
