# UD6. Activitat Scripts

## Descripció

Aquest projecte recull la pràctica de scripts Bash realitzada a la unitat 6. Les activitats treballen el control de flux, la validació de permisos i paràmetres, la gestió d'usuaris i grups i les tasques de manteniment i còpies de seguretat.

## Bloc 1: Scripts Bàsics i Control de Flux

### Exercici 1.1: Control d'entorn i valors de retorn

He creat `check_root.sh` per comprovar si l'execució es fa com a usuari `root` mitjançant `$(id -u)`.

- Si l'UID no és `0`, mostra un error i acaba amb el codi `1`.
- Si l'UID és `0`, mostra l'usuari i el directori actual i acaba amb el codi `0`.

```bash
#!/bin/bash

if [[ $(id -u) -ne 0 ]]; then
    echo "Error: Aquest script requereix privilegis de superusuari."
    exit 1
else
    echo "$(whoami)"
    echo "$PWD"
fi
```

![Comprovació sense permisos de root](img/Captura%20de%20pantalla%202026-12-16%20183316.png)

![Codi de check_root.sh](img/Captura%20de%20pantalla%202026-12-16%20183305.png)

La prova amb l'usuari normal mostra el missatge d'error i acaba amb el codi de retorn `1`.

### Exercici 1.2: Validació de paràmetres i càlcul d'espai

He creat `check_space.sh` per comprovar si l'usuari indica un directori existent i calcular-ne l'espai ocupat.

- Sense arguments: mostra l'error corresponent i acaba amb el codi `1`.
- Amb un argument que no és un directori: acaba amb el codi `2`.
- Amb un directori existent: mostra l'espai ocupat i acaba amb el codi `0`.

```bash
#!/bin/bash

if [[ $# -ne 1 ]]; then
    echo "Error: Cal indicar un directori."
    exit 1
fi

directori="$1"

if [[ ! -d "$directori" ]]; then
    echo "Error: El directori indicat no existeix."
    exit 2
fi

espai=$(du -sh "$directori" | awk '{print $1}')
echo "L'espai ocupat pel directori $directori és de $espai bytes."
exit 0
```

![Validació i càlcul de l'espai de check_space.sh](img/Captura%20de%20pantalla%202026-12-16%20191225.png)

![Execució de check_space.sh amb un directori existent](img/Captura%20de%20pantalla%202026-12-16%20191213.png)

## Bloc 2: Gestió d'usuaris i grups

### Exercici 2.1: Creació d'un usuari amb validacions

He creat `crea_usuari.sh` per crear un nou usuari amb les comprovacions següents:

1. Comprova que l'usuari que executa l'script té privilegis de `root`.
2. Comprova que rep exactament dos arguments: nom d'usuari i contrasenya.
3. Comprova amb `id "$1" &>/dev/null` si l'usuari ja existeix.
4. Crea l'usuari amb `useradd -m -s /bin/bash "$1"` i assigna la contrasenya amb `chpasswd`.

```bash
#!/bin/bash

if [[ $(id -u) -ne 0 ]]; then
    echo "Aquest script ha de ser executat com a root"
    exit 1
fi

if [[ $# -ne 2 ]]; then
    echo "Ús: ./crea_usuari.sh <usuari> <contrasenya>"
    exit 2
fi

if id "$1" &>/dev/null; then
    echo "L'usuari $1 ja existeix al sistema."
    exit 3
fi

useradd -m -s /bin/bash "$1"
echo "$1:$2" | chpasswd
echo "Usuari $1 creat correctament."
exit 0
```

![Script crea_usuari.sh](img/Captura%20de%20pantalla%202026-12-16%20192751.png)

![Creació de l'usuari Carles](img/Captura%20de%20pantalla%202026-12-16%20192800.png)

### Exercici 2.2: Alta massiva d'usuaris des de fitxer

He creat `alta_massiva.sh` per llegir un fitxer amb el format `nom_usuari:contrasenya` i crear els comptes definits.

- Comprova els privilegis de `root`.
- Comprova que existeix el fitxer indicat.
- Defineix la funció `processar_usuari`.
- Utilitza un bucle `while read` separant el nom i la contrasenya pel caràcter `:`.
- Mostra un resum amb el nombre total de línies processades.

![Comprovacions i funció de l'alta massiva](img/Captura%20de%20pantalla%202026-12-18%20194103.png)

![Processament i resum de l'alta massiva](img/Captura%20de%20pantalla%202026-12-18%20194040.png)

![Execució amb un fitxer de tres usuaris](img/Captura%20de%20pantalla%202026-12-18%20194117.png)

A la prova, el fitxer contenia tres usuaris i els comptes `anna`, `marc` i `laura` es van crear correctament.

## Bloc 3: Automatització d'Accions i Manteniment

### Exercici 3.1: Backup automatitzat amb data

L'script `backup_servidor.sh` ha de rebre un directori d'origen i un directori de destinació.

```bash
#!/bin/bash

if [[ $# -ne 2 || ! -d "$1" ]]; then
    echo "Ús: ./backup_servidor.sh <directori_origen> <directori_desti>"
    exit 1
fi

directori_origen="$1"
directori_desti="$2"

if [[ ! -d "$directori_desti" ]]; then
    mkdir -p "$directori_desti"
fi

data=$(date +%Y%m%d_%H%M%S)
nom_backup="backup_${data}.tar.gz"

tar -czf "$directori_desti/$nom_backup" "$directori_origen"
```

Aquest script crea el directori de destinació si no existeix i genera un fitxer comprimit amb la data i l'hora d'execució.

### Exercici 3.2: Manteniment del sistema i tasca programada

L'script `manteniment_sistema.sh` realitza les tasques de manteniment següents:

1. Escriu les accions en `/var/log/manteniment_sox.log`.
2. Inclou la data i hora al principi de cada línia.
3. Elimina fitxers de `/tmp` anteriors a 7 dies amb `find /tmp -type f -mtime +7 -delete`.
4. Comprova l'espai del disc de la partició arrel.
5. Registra una alerta si l'ocupació supera el 80%.
6. Inclou al final una línia de configuració de `cron` cada diumenge a les 02:00.

```bash
#!/bin/bash

log="/var/log/manteniment_sox.log"

echo "$(date '+%Y-%m-%d %H:%M:%S') Inici del manteniment" >> "$log"
find /tmp -type f -mtime +7 -delete

us=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')
if [[ $us -gt 80 ]]; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') [ALERTA] Espai en disc ocupat per sobre del 80% (Ús actual: ${us}%)" >> "$log"
fi

echo "$(date '+%Y-%m-%d %H:%M:%S') Final del manteniment" >> "$log"

# 0 2 * * 0 /root/manteniment_sistema.sh
```