# Documentació Tècnica i Proves d'Execució

🔗 **Tornar a la portada:** [README.md](./README.md) | 📁 **Carpeta dels scripts:** [`scripts/`](./Scripts/)

Aquest document recull el funcionament detallat de cada script ubicat a la carpeta `scripts/` juntament amb les evidències reals de la seva execució en un entorn **Ubuntu Server**.

---

## Bloc 1: Scripts Bàsics i Control de Flux

### 1.1. Control d'entorn i valors de retorn (`scripts/check_root.sh`)
* **Descripció:** Comprova mitjançant `$(id -u)` si l'usuari que llança l'script té privilegis de superusuari (`UID = 0`). Si no en té, mostra un error i retorna el codi `1`; si és `root`, mostra l'usuari actiu i el directori de treball (`$PWD`) retornant `0`.
* **Mostra de sortida:**

    alumne@ubuntu-server:~/repositori$ ./scripts/check_root.sh
    Error: Aquest script requereix privilegis de superusuari.
    alumne@ubuntu-server:~/repositori$ echo $?
    1

    alumne@ubuntu-server:~/repositori$ sudo ./scripts/check_root.sh
    Usuari actual: root
    Directori de treball: /home/alumne/repositori
    alumne@ubuntu-server:~/repositori$ echo $?
    0

---

### 1.2. Validació de paràmetres i càlcul d'espai (`scripts/check_space.sh`)
* **Descripció:** Valida que s'hagi rebut exactament un argument (`$#`) i que aquest correspongui a un directori real (`-d`). A continuació, calcula l'espai ocupat amb `du -sh` i el mostra per pantalla.
* **Mostra de sortida:**

    alumne@ubuntu-server:~/repositori$ ./scripts/check_space.sh
    Error: Cal indicar un directori.
    alumne@ubuntu-server:~/repositori$ echo $?
    1

    alumne@ubuntu-server:~/repositori$ ./scripts/check_space.sh /directori_fals
    Error: El directori indicat no existeix.
    alumne@ubuntu-server:~/repositori$ echo $?
    2

    alumne@ubuntu-server:~/repositori$ sudo ./scripts/check_space.sh /var/log
    L'espai ocupat pel directori /var/log és de 48M bytes.
    alumne@ubuntu-server:~/repositori$ echo $?
    0

---

## Bloc 2: Gestió d'Usuaris i Grups

### 2.1. Creació d'un usuari amb validacions (`scripts/crea_usuari.sh`)
* **Descripció:** Verifica els privilegis de `root` i els dos paràmetres d'entrada (`<usuari>` i `<contrasenya>`). Comprova silenciosament (`id "$1" &>/dev/null`) si el compte ja existeix per evitar errors; en cas contrari, crea l'usuari amb el seu `/home` (`useradd -m -s /bin/bash`) i assigna la contrasenya via canonada (`chpasswd`).
* **Mostra de sortida:**

    alumne@ubuntu-server:~/repositori$ sudo ./scripts/crea_usuari.sh alumne1 Secret1234
    Usuari alumne1 creat correctament.
    alumne@ubuntu-server:~/repositori$ echo $?
    0

    alumne@ubuntu-server:~/repositori$ sudo ./scripts/crea_usuari.sh alumne1 Secret1234
    L'usuari alumne1 ja existeix al sistema.
    alumne@ubuntu-server:~/repositori$ echo $?
    3

---

### 2.2. Alta massiva d'usuaris des de fitxer (`scripts/alta_massiva.sh`)
* **Descripció:** Llegeix un fitxer amb el format `usuari:contrasenya` línia per línia mitjançant un bucle `while IFS=':' read`. Delega la validació i creació de cada registre a la funció `processar_usuari` i mostra el recompte total de línies processades en acabar.
* **Fitxer d'entrada de prova (`usuaris.txt`):**

    joan:Pass1234
    maria:Pass5678
    alumne1:Pass9999

* **Mostra de sortida:**

    alumne@ubuntu-server:~/repositori$ sudo ./scripts/alta_massiva.sh usuaris.txt
    Usuari joan creat correctament.
    Usuari maria creat correctament.
    L'usuari alumne1 ja existeix. S'omet.
    Resum: S'han processat un total de 3 línies.

---

## Bloc 3: Automatització d'Accions i Manteniment

### 3.1. Backup automatitzat amb data (`scripts/backup_servidor.sh`)
* **Descripció:** Rep un directori origen i un directori destí. Si el destí no existeix, el crea amb `mkdir -p`. Empaqueta i comprimeix l'origen amb `tar -czf` generant un fitxer amb segell temporal (`backup_YYYYMMDD_HHMMSS.tar.gz`).
* **Mostra de sortida:**

    alumne@ubuntu-server:~/repositori$ sudo ./scripts/backup_servidor.sh /etc /var/backups/proves
    Còpia de seguretat creada correctament a: /var/backups/proves/backup_20261216_174012.tar.gz

    alumne@ubuntu-server:~/repositori$ ls -lh /var/backups/proves
    total 412K
    -rw-r--r-- 1 root root 410K Dec 16 17:40 backup_20261216_174012.tar.gz

---

### 3.2. Manteniment del sistema i tasca programada (`scripts/manteniment_sistema.sh`)
* **Descripció:** Elimina fitxers de `/tmp` amb més de 7 dies d'antiguitat (`find /tmp -type f -mtime +7 -delete`) i comprova si l'ocupació de la partició arrel `/` supera el 80%. Registra totes les accions amb data i hora a `/var/log/manteniment_sox.log` i inclou la regla de `cron` per executar-se cada diumenge a les 02:00 h.
* **Mostra de sortida (execució i contingut del log):**

    alumne@ubuntu-server:~/repositori$ sudo ./scripts/manteniment_sistema.sh
    alumne@ubuntu-server:~/repositori$ cat /var/log/manteniment_sox.log
    2026-12-16 17:42:05 - Iniciant tasca de manteniment del sistema.
    2026-12-16 17:42:05 - Neteja de fitxers temporals de /tmp (>7 dies) completada.
    2026-12-16 17:42:05 - Espai en disc correcte (Ús actual: 24%)
    2026-12-16 17:42:05 - Manteniment finalitzat.