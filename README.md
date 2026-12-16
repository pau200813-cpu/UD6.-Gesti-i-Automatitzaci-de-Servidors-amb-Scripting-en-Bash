# Automatització i Administració de Sistemes en Linux (Bash Scripting)

🔗 **Enllaç a l'activitat:** [Accedir a l'enunciat de l'activitat](./README.md)

Aquest repositori conté un conjunt d'scripts en **Bash** desenvolupats per automatitzar tasques habituals d'administració d'un servidor **Ubuntu Server**: control de permisos, anàlisi d'emmagatzematge, gestió d'usuaris, còpies de seguretat i manteniment programat.

---

## Requisits i Instal·lació

* **Sistema Operatiu:** Ubuntu Server (o qualsevol distribució Linux amb intèrpret `/bin/bash`).
* **Permisos:** La majoria d'scripts requereixen privilegis de superusuari (`root` o `sudo`).

### Preparació

1. Accedeix al directori on has desat els fitxers:
   cd ~/scripts_practica

2. Assegura't que tots els scripts tinguin permisos d'execució:
   chmod +x *.sh

---

## Estructura i Instruccions d'Ús

### Bloc 1: Scripts Bàsics i Control de Flux

#### 1. `check_root.sh`
Verifica si l'script s'executa amb privilegis de superusuari (`UID = 0`).
* **Ús:** `sudo ./check_root.sh`
* **Codis de retorn:**
  * `0`: Executat com a `root` (mostra usuari i directori de treball).
  * `1`: Error per manca de privilegis.

#### 2. `check_space.sh`
Calcula l'espai total ocupat per un directori passat per paràmetre.
* **Ús:** `sudo ./check_space.sh <ruta_directori>`
* **Exemple:** `sudo ./check_space.sh /var/log`
* **Codis de retorn:**
  * `0`: Càlcul realitzat correctament.
  * `1`: No s'ha especificat cap argument.
  * `2`: El directori indicat no existeix.

---

### Bloc 2: Gestió d'Usuaris i Grups

#### 3. `crea_usuari.sh`
Crea un usuari individual amb el seu directori `/home`, intèrpret `/bin/bash` i contrasenya assignada.
* **Ús:** `sudo ./crea_usuari.sh <nom_usuari> <contrasenya>`
* **Exemple:** `sudo ./crea_usuari.sh alumne1 Secret1234`
* **Codis de retorn:**
  * `0`: Usuari creat correctament.
  * `1`: Manca de privilegis de `root`.
  * `2`: Nombre d'arguments incorrecte.
  * `3`: L'usuari ja existeix al sistema.

#### 4. `alta_massiva.sh`
Automatitza la creació de múltiples usuaris a partir d'un fitxer de text pla amb el format `usuari:contrasenya` a cada línia.
* **Ús:** `sudo ./alta_massiva.sh <fitxer_usuaris>`
* **Exemple:** `sudo ./alta_massiva.sh usuaris.txt`

---

### Bloc 3: Automatització d'Accions i Manteniment

#### 5. `backup_servidor.sh`
Genera una còpia de seguretat comprimida (`.tar.gz`) d'un directori origen dins un directori destí, afegint la data i hora actuals al nom del fitxer.
* **Ús:** `sudo ./backup_servidor.sh <directori_origen> <directori_desti>`
* **Exemple:** `sudo ./backup_servidor.sh /etc /var/backups`

#### 6. `manteniment_sistema.sh`
Realitza tasques de manteniment periòdic (esborra fitxers de `/tmp` amb més de 7 dies d'antiguitat i verifica que l'ús de disc a `/` no superi el 80%) registrant tota l'activitat a `/var/log/manteniment_sox.log`.
* **Ús manual:** `sudo ./manteniment_sistema.sh`
* **Programació automàtica (`cron`):** Per executar l'script cada diumenge a les 02:00 h, edita el `crontab` de `root` (`sudo crontab -e`) i afegeix la línia:
  `0 2 * * 0 /ruta/absoluta/manteniment_sistema.sh`

---

## Bones Pràctiques Aplicades
* Ús del *shebang* `#!/bin/bash` i capçalera descriptiva a tots els fitxers.
* Nomenclatura de variables en minúscules i format `snake_case`.
* Control estricte d'errors mitjançant codis de sortida estàndard (`exit`).