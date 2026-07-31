
Mode IA : https://www.google.com/search?q=linux+intel+threads+tasks+running

<!--
&client=firefox-b-d&hs=ZxLq&sca_esv=2c719d755bc25006&sxsrf=APpeQnt8zPiA6_Hz5_V4yROQe8_4mn3NaQ%3A1785413567340&ei=vz9rat-uFLbU7M8Py8m-gQo&biw=1623&bih=969&uact=5&sclient=gws-wiz-serp&udm=50&fbs=ABfTbFUDadgeu2mn4mYJ8iEZ1GUDvHiAxmyz5V69dg7G5qXzqygYT_WwI9XwbuHMyUSQmFUv6umd6K5C4bzE3YekoHAtlJuZTprGIgrenc72kTehUX5lhK6YjPT83XIdho8BqNmGA4iG9K7ZzQm-peTP9SmxCp0UTwQ8DkAKCx811IPtLB95A4Os9Dg8_yUfxG0TdfbMI1Dc&aep=10&ntc=1&mstk=AUtExfDCfGMWCUJgdrj83cZsAfoZ-HIQJeU12eeqVWdJ99Ch4lgaKypag67TamBZ-pWicXISW1_liToZs4lEyYLRvNoLoKBIjFrfzY5LevgnCsmz0WRTzmjJhTfLfbslxyyWQwfiQhw-CNeGK5lx_GEir1SxKvsQpXPVzo5vFAIgbH5-yeccqdiEjKqLC1eklclQB5ROZEEzVPa4bov3wAM3o523RLSXtCYYnJCV3xKyBRBxI-BMWsDOrSdBHeWrlvpEtWthJVJmaL_Lx_Ijl58mS4F4iHnH76PvOv9RggNr0LRmdbUHXCsxUiZxY0MkAT7Rs1foh-EGgQ_xZg&aioh=3&csuir=1&mtid=qUBrapfxFtWtkdUP24iDmAI
//-->

In Linux, the kernel treats every thread as an individual task (task_struct), scheduling execution units dynamically across physical and logical Intel CPU cores.
> 🇫🇷 Sous Linux, le noyau traite chaque thread comme une tâche individuelle (task_struct) et planifie dynamiquement les unités d'exécution sur les cœurs physiques et logiques des processeurs Intel.

### Monitoring Tasks and Threads (Surveillance des tâches et des threads)

- View Threads: Use `top -H` or `htop` (press F2 to enable the processor column) to see live thread activity.
> 🇫🇷 - Afficher les threads : utilisez `top -H` ou `htop` (appuyez sur F2 pour activer la colonne du processeur) pour visualiser l'activité des threads en temps réel.
- Count Threads: Check a process's thread count via the Stack Overflow recommended command `ps -o nlwp <PID>`.
> 🇫🇷 - Compter les threads : vérifiez le nombre de threads d'un processus à l'aide de la commande recommandée par Stack Overflow : `ps -o nlwp <PID>`.
- Check Core Assignment: Run `ps -eo pid,tid,psr,comm` to see which specific CPU (PSR) a thread is running on.
> 🇫🇷 - Vérification de l'affectation au cœur : exécutez `ps -eo pid,tid,psr,comm` pour voir sur quel processeur (PSR) spécifique s'exécute un thread.
- View all threads for a process: Use `ps -o pid,nlwp,args -p <PID>`.
> 🇫🇷 - Afficher tous les threads d'un processus : utilisez `ps -o pid,nlwp,args -p <PID>`.
- Monitor thread counts: Use watch `ps -o thcount <PID>` for real-time tracking of a specific application's thread footprint.
> 🇫🇷 - Surveillez le nombre de threads : utilisez la commande `watch ps -o thcount <PID>` pour suivre en temps réel l'empreinte en threads d'une application spécifique.

### Intel Hybrid Scheduling on Linux (Planification hybride Intel sous Linux)

- P-cores & E-cores: Modern Intel hybrid processors use Intel Thread Director to classify tasks and guide the Linux scheduler on whether to place a thread on a Performance-core or an Efficient-core.
> 🇫🇷 - P-cores & E-cores: les processeurs hybrides modernes d'Intel utilisent Intel Thread Director pour classer les tâches et guider l'ordonnanceur Linux quant au choix d'affecter un thread à un cœur de performance (Performance-core) ou à un cœur d'efficacité (Efficient-core).
- Task-based vs Thread-based: Frameworks like Intel oneTBB map light software tasks onto logical hardware threads to minimize time-slice overhead.
> 🇫🇷 - Approche par tâches ou par threads: des frameworks tels qu'Intel oneTBB mappent des tâches logicielles légères sur des threads matériels logiques afin de minimiser la surcharge liée au découpage temporel.

If you want to optimize or check a specific application, tell me:
> 🇫🇷 Si vous souhaitez optimiser ou vérifier une application spécifique, dites-moi :

Are you trying to monitor thread performance or pin threads to specific CPU cores?
> 🇫🇷 Cherchez-vous à surveiller les performances des threads ou à les assigner à des cœurs de processeur spécifiques ?

What is the Intel CPU model you are running on?
> 🇫🇷 Quel est le modèle de processeur Intel que vous utilisez ?

---

## Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz

The Intel Core i9-9900K processor features 8 physical cores and 16 logical cores (threads) thanks to Hyper-Threading. Unlike recent chips, all its cores are identical (there is no hybrid P-core/E-core architecture).
> 🇫🇷 Le processeur Intel Core i9-9900K possède 8 cœurs physiques et 16 cœurs logiques (threads) grâce à l'Hyper-Threading. Contrairement aux puces récentes, tous ses cœurs sont identiques (pas d'architecture hybride P-core/E-core).

Here is how to monitor, distribute, and optimize your Linux tasks on this specific processor.
> 🇫🇷 Voici comment surveiller, répartir et optimiser vos tâches Linux sur ce processeur spécifique.

#### Identify the order of the hearts (0 to 15) (Identifier l'ordre des cœurs (0 à 15))

- List cores: Run `lscpu -e` to see the mapping between physical and logical cores.
>🇫🇷 - Lister les cœurs : Exécutez `lscpu -e` pour voir la correspondance entre cœurs physiques et logiques.
- Identifying Hyper-Threading: Physical core 0 generally handles logical processors (CPUs) 0 and 8. Core 1 handles 1 and 9, and so on.
>🇫🇷 - Repérer l'Hyper-Threading : Le cœur physique 0 gère généralement les processeurs logiques (CPU) 0 et 8. Le cœur 1 gère 1 et 9, et ainsi de suite.

#### Pin a task to a core (CPU affinity) (Épingler une tâche sur un cœur (Affinité CPU))

To maximize performance on the i9-9900K, you need to prevent the Linux scheduler from moving your threads from one core to another.
> Pour maximiser les performances sur le i9-9900K, vous devez éviter que le planificateur Linux déplace vos threads d'un cœur à un autre.

- Launch a process on a dedicated physical core (e.g., CPU 2): `taskset -c 2 your_application_command`
>🇫🇷 - Lancer un processus sur un cœur physique dédié (ex: CPU 2) : `taskset -c 2 commande_de_votre_application`
- Launch a resource-intensive process on two full physical cores (without sharing threads): `taskset -c 0,1,2,3 your_application_command`
>🇫🇷 - Lancer un processus lourd sur deux cœurs physiques complets (sans partager de thread) : `taskset -c 0,1,2,3 commande_de_votre_application`
- Modify the affinity of a process that is already running: `taskset -cp 0-7 <PID>` (restricts the process to the first 8 threads).
>🇫🇷 - Modifier l'affinité d'un processus déjà en cours d'exécution : `taskset -cp 0-7 <PID>` (restreint le processus aux 8 premiers threads).

#### Optimizing i9-9900K performance (Optimiser les performances du i9-9900K)

- Avoid Hyper-Threading saturation: For scientific computing or 3D rendering, limit your application to a maximum of 8 threads and pin them to individual physical cores (e.g., `0,1,2,3,4,5,6,7`). This prevents two resource-intensive threads from competing for the resources of the same physical core.
>🇫🇷 - Éviter la saturation Hyper-Threading : Pour les calculs scientifiques ou le rendu 3D, limitez votre application à 8 threads maximum et épinglez-les sur les cœurs physiques uniques (ex: `0,1,2,3,4,5,6,7`). Cela évite que deux threads gourmands se disputent les ressources d'un même cœur physique.
- Performance Mode: Force Linux to use the i9-9900K's maximum frequency of 5.0 GHz with the command: `echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`
>🇫🇷 - Mode Performance : Forcez Linux à utiliser la fréquence maximale de 5.0 GHz du i9-9900K avec la commande : `echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`

---

#### CPU Affinity

To properly automate CPU pinning for MariaDB on your Intel Core i9-9900K, using manual `taskset` scripts after the fact is not recommended, as MariaDB’s PID changes with every restart. 
>🇫🇷  Pour automatiser proprement l'épinglage de MariaDB sur votre Intel Core i9-9900K, l'utilisation de scripts `taskset` manuels après coup n'est pas recommandée car MariaDB change de PID à chaque redémarrage.

The modern, robust approach is to configure affinity directly within Systemd, the Linux service manager. This ensures that pinning is applied automatically as soon as the server starts, without the need for additional scripts.
>🇫🇷  La méthode moderne et robuste consiste à intégrer l'affinité directement dans Systemd, le gestionnaire de services Linux. De cette manière, l'épinglage est appliqué automatiquement dès le démarrage du serveur, sans aucun script additionnel.

##### Here is how to configure MariaDB using two scenarios optimized for your i9-9900K. (Voici comment configurer MariaDB selon deux scénarios optimisés pour votre i9-9900K.)

Professional Method: Systemd Override (`CPUAffinity`)
>🇫🇷  Méthode Professionnelle : Surcharge Systemd (`CPUAffinity`)

Systemd features a native directive called `CPUAffinity` that effectively replaces `taskset`.
>🇫🇷  Systemd possède une directive native appelée `CPUAffinity` qui remplace avantageusement `taskset`.

1. Open the MariaDB override configuration file: 
>🇫🇷  1.Ouvrez le fichier de configuration de surcharge de MariaDB :
```bash
sudo systemctl edit mariadb.service
```

2. An empty file opens. Add the following lines between the two comment lines (make sure to respect the [Service] section):
>🇫🇷  2. Un fichier vide s'ouvre. Ajoutez les lignes suivantes entre les deux lignes de commentaires (respectez bien la section [Service]) :
```ini
[Service]
CPUAffinity=0 2 4 6 8 10 12 14
```
(This setting targets 8 unique threads, distributed across the 8 distinct physical cores, to maximize raw compute performance without suffering from Hyper-Threading contention.)
>🇫🇷  (Ce réglage cible 8 threads uniques, répartis sur les 8 cœurs physiques distincts pour maximiser les performances de calcul pur sans souffrir de la contention de l'Hyper-Threading).

3. Save and exit (if using Nano: Ctrl+O, Enter, then Ctrl+X).
>🇫🇷  3. Enregistrez et quittez (si vous utilisez Nano : Ctrl+O, Entrée, puis Ctrl+X).

4. Rechargez Systemd et redémarrez MariaDB pour appliquer :bashsudo systemctl daemon-reload
>🇫🇷  4. Rechargez Systemd et redémarrez MariaDB pour appliquer :bashsudo systemctl daemon-reload
```bash
sudo systemctl daemon-reload
```

5. Restart the MariaDB service to apply the change:
>🇫🇷  5. Redémarrez le service MariaDB pour appliquer la modification :
```bash
sudo systemctl restart mariadb.service
```

6. Verification
>🇫🇷  6. Vérification

To verify that MariaDB is indeed restricted to the correct cores, run:
>🇫🇷  Pour valider que MariaDB est bien restreint aux bons cœurs, exécutez :

```bash
taskset -p $(pgrep mariadbd)
```

The system must return the corresponding affinity mask (such as 0x5555).
>🇫🇷  Le système doit vous retourner le masque d'affinité correspondant (comme 0x5555).

#### Alternative Method: Via an automation script (if required) (Méthode Alternative : Via un script d'automatisation (si requis))

If your infrastructure requires the use of a Bash script or a Cron job (for example, if you re-pin on the fly based on the time of day), you must dynamically retrieve the main MariaDB PID.
>🇫🇷  Si votre infrastructure impose l'utilisation d'un script Bash ou d'une tâche Cron (par exemple si vous ré-épinglez à la volée selon les heures de la journée), vous devez récupérer dynamiquement le PID principal de MariaDB.

Here is the automation script to save (e.g., /usr/local/bin/pin_mariadb.sh):
>🇫🇷  Voici le script d'automatisation à enregistrer (ex: /usr/local/bin/pin_mariadb.sh) :

```bash
#!/bin/bash
# 1. Retrieve the main MariaDB PID
# 1. Récupérer le PID principal de MariaDB
MARIADB_PID=$(systemctl show --property=MainPID mariadb.service | cut -d= -f2)

# 2. Check if MariaDB is running correctly.
# 2. Vérifier si MariaDB tourne bien
if [ "$MARIADB_PID" -eq 0 ] || [ -z "$MARIADB_PID" ]; then
    echo "MariaDB n'est pas en cours d'exécution."
    exit 1
fi

# 3. Apply taskset to the main PID and all its threads (-p)
# Here, it is pinned to logical cores 0 through 7.
# 3. Appliquer taskset sur le PID principal et tous ses threads (-p)
# Ici on l'épingle sur les cœurs logiques 0 à 7

sudo taskset -cp 0-7 $MARIADB_PID
echo "MariaDB (PID $MARIADB_PID) a été épinglé sur les CPU 0-7."
```

Make the script executable:
>🇫🇷  Rendez le script exécutable :

```bash
sudo chmod +x /usr/local/bin/pin_mariadb.sh
```

##### Pinning verification (Vérification de l'épinglage)

To ensure that all MariaDB sub-threads have inherited the change, run:
>🇫🇷  Pour vous assurer que tous les sous-threads de MariaDB ont bien hérité de la modification, exécutez :

```bash
ps -mo pid,tid,psr,comm -p $(pgrep mariadbd)
```

The PSR column must now display only the core indices you have defined (e.g., 0 to 7).
>🇫🇷  La colonne PSR doit désormais afficher uniquement les index de cœurs que vous avez définis (ex: 0 à 7).

Would you like to pair this configuration with full isolation at kernel boot (isolcpus) to prevent the rest of the OS from using these cores?
>🇫🇷  Souhaitez-vous coupler cette configuration avec une isolation complète au démarrage du noyau (isolcpus) pour empêcher le reste de l'OS d'utiliser ces cœurs ?


---

#### To isolate cores at system startup

To isolate cores 0, 2, 4, 6, 8, 10, 12, and 14 at system startup so that they are reserved exclusively for MariaDB, you must modify the bootloader (GRUB) configuration.
>🇫🇷  Pour isoler les cœurs 0, 2, 4, 6, 8, 10, 12, 14 au démarrage du système afin qu'ils soient exclusivement réservés à MariaDB, vous devez modifier la configuration du chargeur de démarrage (GRUB).

1. Modify the GRUB configuration
>🇫🇷  1. Modifier la configuration de GRUB

1. Open the GRUB configuration file with administrative privileges:
>🇫🇷  1. Ouvrez le fichier de configuration de GRUB avec les droits d'administration :


```bash
sudo nano /etc/default/grub
```

2. Locate the line that starts with GRUB_CMDLINE_LINUX_DEFAULT 
>🇫🇷  2. Repérez la ligne qui commence par GRUB_CMDLINE_LINUX_DEFAULT)

3. Add the argument isolcpus=0,2,4,6,8,10,12,14 to the end of the existing options (inside the quotation marks). 
>🇫🇷  3. Ajoutez l'argument isolcpus=0,2,4,6,8,10,12,14 à la fin des options existantes (à l'intérieur des guillemets).

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash isolcpus=0,2,4,6,8,10,12,14"
```

4. Save the file (Ctrl+O, then Enter) and exit (Ctrl+X) 
>🇫🇷  4. Enregistrez le fichier (Ctrl+O, puis Entrée) et quittez (Ctrl+X)

2. Update GRUB and reboot 
>🇫🇷  2. Mettre à jour GRUB et redémarrer

For the system to take this change into account, you must regenerate the boot configuration file:
>🇫🇷  Pour que le système prenne en compte ce changement, vous devez régénérer le fichier de configuration de démarrage :

Ubuntu / Debian / Mint :

```bash
sudo update-grub
```

Then, restart your server to apply core isolation:
>🇫🇷  Redémarrez ensuite votre serveur pour appliquer l'isolement des cœurs :

3. Vérification 

Once the server has restarted, verify that isolation is active using this command:
>🇫🇷  Une fois le serveur redémarré, vérifiez que l'isolement est actif avec cette commande :

```bash
cat /sys/devices/system/cpu/isolated
```

The command must display: 0, 2, 4, 6, 8, 10, 12, 14.
>🇫🇷  La commande doit afficher : 0,2,4,6,8,10,12,14.

From now on, the Linux kernel will no longer assign any general tasks to these even-numbered cores. Only MariaDB (via the `CPUAffinity` directive previously configured in its `systemd` service) will utilize this dedicated processing power.
>🇫🇷  Désormais, le noyau Linux n'assignera plus aucune tâche générale sur ces cœurs pairs. Seul MariaDB (via la directive `CPUAffinity` configurée précédemment dans son service `Systemd`) exploitera cette puissance dédiée.

Do you also want to adjust the CPU performance governor to force these cores to run continuously at their maximum frequency?
>🇫🇷  Voulez-vous également ajuster le gouverneur de performance des CPU (CPU Governor) pour forcer ces cœurs à tourner en permanence à leur fréquence maximale ?

---

#### Changing the Governor : 
>🇫🇷 Changement du régulateur :

Set to performance (single core): `echo performance | sudo tee /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor`
>🇫🇷 Passer en mode « performance » (cœur unique) : `echo performance | sudo tee /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor`

Set to powersave (all cores): `echo powersave | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`
>🇫🇷 Passer en mode « powersave » (tous les cœurs) : `echo powersave | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor`

To make the CPU governor change persistent across reboots, the most reliable and modern method on Linux is to use a `systemd-tmpfiles` rule.
>🇫🇷 Pour rendre le changement de gouverneur CPU permanent après le redémarrage, la méthode la plus fiable et moderne sous Linux consiste à utiliser une règle `systemd-tmpfiles`. 

This method works on the majority of current distributions (Ubuntu, Debian, Arch Linux, Fedora, RHEL).
>🇫🇷 Cette méthode fonctionne sur la majorité des distributions actuelles (Ubuntu, Debian, Arch Linux, Fedora, RHEL).

Step 1: Create the configuration file
>🇫🇷 Étape 1 : Créer le fichier de configuration

Create a new dedicated configuration file using your text editor (e.g., `nano`) with `sudo` privileges:
>🇫🇷 Créez un nouveau fichier de configuration dédié avec votre éditeur de texte (par exemple, `nano`) en utilisant les privilèges `sudo` :

```bash
sudo nano /etc/tmpfiles.d/cpu-governor.conf
```

Step 2: Add the configuration rule
>🇫🇷 Étape 2 : Ajouter la règle de configuration

Add the following line to the file to apply the desired governor (replace `performance` with `powersave` or another governor if necessary):
>🇫🇷 Ajoutez la ligne suivante dans le fichier pour appliquer le gouverneur souhaité (remplacez performance par powersave ou un autre gouverneur si nécessaire) :

```text
w /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor - - - - performance
```

w : Instructs systemd to write a value to a file at startup. 
>🇫🇷 w Indique à systemd d'écrire une valeur dans un fichier au démarrage.

cpu* : The * symbol allows the rule to be applied automatically to all processor cores.
>🇫🇷 cpu* : Le symbole * permet d'appliquer la règle automatiquement à tous les cœurs du processeur.

Save and close the file (with nano: press Ctrl+O, Enter, then Ctrl+X).
>🇫🇷 Enregistrez et fermez le fichier (avec nano : faites Ctrl+O, Entrée, puis Ctrl+X).

Step 3: Test without restarting (Optional)
>🇫🇷 Étape 3 : Tester sans redémarrer (Optionnel)

You can force systemd to apply the configuration immediately, without waiting for the next reboot, using the following command:
>🇫🇷 Vous pouvez forcer systemd à appliquer immédiatement la configuration sans attendre le prochain redémarrage avec la commande suivante :

```bash
sudo systemd-tmpfiles --create /etc/tmpfiles.d/cpu-governor.conf
```

Step 4: Check the result
>🇫🇷 Étape 4 : Vérifier le résultat

Ensure that the change has been successfully applied to your processor cores:
>🇫🇷 Assurez-vous que le changement a bien été pris en compte sur vos cœurs de processeur :


```bash
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

🤩

---


### TEST ?

On physical Machine :

```
⛔🔜 root@srv-fr:~ # lscpu -e
CPU NODE SOCKET CORE L1d:L1i:L2:L3 ONLINE    MAXMHZ   MINMHZ       MHZ
  0    0      0    0 0:0:0:0          oui 5000,0000 800,0000 4099,9751
  1    0      0    1 1:1:1:0          oui 5000,0000 800,0000 4100,0171
  2    0      0    2 2:2:2:0          oui 5000,0000 800,0000 4099,9961
  3    0      0    3 3:3:3:0          oui 5000,0000 800,0000 4100,0000
  4    0      0    4 4:4:4:0          oui 5000,0000 800,0000 4100,0308
  5    0      0    5 5:5:5:0          oui 5000,0000 800,0000 4100,0098
  6    0      0    6 6:6:6:0          oui 5000,0000 800,0000 4099,9961
  7    0      0    7 7:7:7:0          oui 5000,0000 800,0000 4099,9932
  8    0      0    0 0:0:0:0          oui 5000,0000 800,0000 4099,9731
  9    0      0    1 1:1:1:0          oui 5000,0000 800,0000 4099,9980
 10    0      0    2 2:2:2:0          oui 5000,0000 800,0000 4099,9951
 11    0      0    3 3:3:3:0          oui 5000,0000 800,0000 4099,9849
 12    0      0    4 4:4:4:0          oui 5000,0000 800,0000 4100,0200
 13    0      0    5 5:5:5:0          oui 5000,0000 800,0000 4099,9858
 14    0      0    6 6:6:6:0          oui 5000,0000 800,0000 4099,9902
 15    0      0    7 7:7:7:0          oui 5000,0000 800,0000 4100,0171
```

On Virtual Machine : 

```
⛔🔜 root@srv-fr.h1:~ # lscpu -e
CPU NODE SOCKET CORE L1d:L1i:L2:L3 ONLINE
  0    0      0    0 0:0:0:0          oui
  1    0      0    1 1:1:1:0          oui
  2    0      0    2 2:2:2:0          oui
  3    0      0    3 3:3:3:0          oui
  4    0      0    4 4:4:4:0          oui
  5    0      0    5 5:5:5:0          oui
  6    0      0    6 6:6:6:0          oui
  7    0      0    7 7:7:7:0          oui
  8    0      0    8 8:8:8:0          oui
  9    0      0    9 9:9:9:0          oui
 10    0      0   10 10:10:10:0       oui
 11    0      0   11 11:11:11:0       oui
 12    0      0   12 12:12:12:0       oui
 13    0      0   13 13:13:13:0       oui
 14    0      0   14 14:14:14:0       oui
 15    0      0   15 15:15:15:0       oui
```

On containers : 

```bash
⛔🔜 root@srv-fr.h1.db1:~ # cat /usr/local/bin/pin_mariadb.sh

#!/bin/bash
# 1. Retrieve the main MariaDB PID
# 1. Récupérer le PID principal de MariaDB
MARIADB_PID=$(systemctl show --property=MainPID mariadb.service | cut -d= -f2)

# 2. Check if MariaDB is running correctly.
# 2. Vérifier si MariaDB tourne bien
if [ "$MARIADB_PID" -eq 0 ] || [ -z "$MARIADB_PID" ]; then
    echo "MariaDB n'est pas en cours d'exécution."
    exit 1
fi

# 3. Apply taskset to the main PID and all its threads (-p)
# Here, it is pinned to logical cores 0 through 7.
# 3. Appliquer taskset sur le PID principal et tous ses threads (-p)
# Ici on l'épingle sur les cœurs logiques 0 à 7

#taskset -cp 0-7 $MARIADB_PID
#echo "MariaDB (PID $MARIADB_PID) a été épinglé sur les CPU 0-7."

#taskset -cp 0,2,4,6,8,10,12,14 $MARIADB_PID
#echo "MariaDB (PID $MARIADB_PID) a été épinglé sur les CPU 0,2,4,6,8,10,12,14."

#taskset -cp 1,3,5,7,9,11,13,15 $MARIADB_PID
#echo "MariaDB (PID $MARIADB_PID) a été épinglé sur les CPU 1,3,5,7,9,11,13,15."

# TEST PHYSICAL CORE (i9-9900K CPU)
#taskset -p -c 0,1,2,3,4,5,6,7 $MARIADB_PID
#echo "MariaDB (PID $MARIADB_PID) a été épinglé sur les CPU 0,1,2,3,4,5,6,7."

# TEST LOGICAL CORE (THREADS)
taskset -p -c 8,9,10,11,12,13,14,15 $MARIADB_PID
echo "MariaDB (PID $MARIADB_PID) a été épinglé sur les CPU 8,9,10,11,12,13,14,15."

```

###### TEST LOGICAL CORE (THREADS)

```bash
⛔🔜 root@srv-fr.h1.db1:~ # /usr/local/bin/pin_mariadb.sh
pid 16472's current affinity list: 1,3,5,7,9,11,13,15
pid 16472's new affinity list: 8-15
MariaDB (PID 16472) a été épinglé sur les CPU 8,9,10,11,12,13,14,15.
```

CPU Affinity Bitmask :
```bash
⛔🔜 root@srv-fr.h1.db1:~ # taskset -p $(pgrep mariadbd)
pid 16472's current affinity mask: ff00
```

```bash
⛔🔜 root@srv-fr.h1.db1:~ # ps -mo pid,tid,psr,comm -p $(pgrep mariadbd)
    PID     TID PSR COMMAND
  16472       -   - mariadbd
      -   15982   0 -
      -   15983   0 -
      -   15984   0 -
```

```bash
⛔🔜 root@srv-fr.h1.db1:~ # ps -o pid,nlwp,args -p 16472
    PID NLWP COMMAND
  16472   19 /usr/sbin/mariadbd
```

```bash
⛔🔜 root@srv-fr.h1.db1:~ # ps -o pid,nlwp,args -p 16472
    PID NLWP COMMAND
  16472  139 /usr/sbin/mariadbd
```

---

###### TEST PHYSICAL CORE (i9-9900K CPU)

```bash
⛔🔜 root@srv-fr.h2.db2:~ # /usr/local/bin/pin_mariadb.sh
pid 29275's current affinity list: 0,2,4,6,8,10,12,14
pid 29275's new affinity list: 0-7
MariaDB (PID 29275) a été épinglé sur les CPU 0,1,2,3,4,5,6,7.
```

CPU Affinity Bitmask :

```bash
⛔🔜 root@srv-fr.h2.db2:~ # taskset -p $(pgrep mariadbd)
pid 28520's current affinity mask: ff
```


```bash
⛔🔜 root@srv-fr.h2.db2:~ # ps -mo pid,tid,psr,comm -p $(pgrep mariadbd)
    PID     TID PSR COMMAND
  28520       -   - mariadbd
      -   28520   0 -
      -   28521   0 -
      -   28522   0 -
```

```bash
⛔🔜 root@srv-fr.h2.db2:~ # ps -o pid,nlwp,args -p 28520
    PID NLWP COMMAND
  28520   73 /usr/sbin/mariadbd
```

```bash
⛔🔜 root@srv-fr.h2.db2:~ # ps -o pid,nlwp,args -p 28520
    PID NLWP COMMAND
  28520  365 /usr/sbin/mariadbd
```

----

Test with CPU_Affinity 

Intel(R)-Core(TM)-i9‐9900K-CPU_Affinity_list_0,2,4,6,8,10,12,14_and_1,3,5,7,9,11,13,15 :

[<img width="50%" height="50%" alt="Capture d&#39;écran 2026-07-30 172117 - Intel(R)-Core(TM)-i9‐9900K-CPU_Affinity_list_0,2,4,6,8,10,12,14_and_1,3,5,7,9,11,13,15" src="https://github.com/user-attachments/assets/6f642db7-e538-4ecb-adf5-1b4cf806e329" />](https://www.zw3b.net/pub/screens/proxmox/Capture%20d'%c3%a9cran%202026-07-30%20172117%20-%20Intel(R)-Core(TM)-i9%e2%80%909900K-CPU_Affinity_list_0,2,4,6,8,10,12,14_and_1,3,5,7,9,11,13,15.png)

Intel(R)-Core(TM)-i9‐9900K-CPU_Affinity_list_ 8-15_and_0-7 : 

[<img width="50%" height="50%" alt="Capture d&#39;écran 2026-07-30 223225 - Intel(R)-Core(TM)-i9‐9900K-CPU_Affinity_list_ 8-15_and_0-7" src="https://github.com/user-attachments/assets/8480d2fa-e81f-4ec0-a40c-0e4d080b2199" />](https://www.zw3b.net/pub/screens/proxmox/Capture%20d'%c3%a9cran%202026-07-30%20223225%20-%20Intel(R)-Core(TM)-i9%e2%80%909900K-CPU_Affinity_list_%208-15_and_0-7.png)





