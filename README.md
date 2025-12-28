# salon-pos-releases

Ovaj repozitorij služi samo za **objavljene verzije (instalere)** aplikacije Salon POS.

## Preuzimanje
1. Otvori **Releases** tab:
2. Skini zadnju verziju i pokreni installer.

## Napomena
- Source kod nije javno objavljen.
- Za prijavu problema: kontaktiraj autora.

## v1.0.4

### Dodano
- Automatski backup baze (lokalno) sa rotacijom zadnjih 5 backup-a.
- Opcioni “sync folder” za kopiranje backup-a (npr. cloud folder), sa statusom u aplikaciji.

### Poboljšano
- Stabilnije izvještavanje po danu/mjesecu (prikaz vremena i filtriranje po lokalnom vremenu).
- Bolji admin workflow (upravljanje radnicima/uslugama i pregled računa).

### Ispravljeno
- Ispravljen prikaz/filtriranje “dana” tako da računi oko ponoći više ne završavaju u pogrešnom datumu.
- Popravljen listener za backup status da se može odjaviti (sprječava duple evente nakon reload-a).
