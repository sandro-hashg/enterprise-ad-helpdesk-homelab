# enterprise-ad-helpdesk-homelab
Enterprise Windows Server 2022 Active Directory, GPO &amp; Hybrid Windows/Linux Helpdesk Lab (VMware)
# Home Lab IT Helpdesk & Active Directory (Windows Server + Linux)

Ho realizzato questo laboratorio virtuale su **VMware Workstation Pro** per fare pratica con le attività quotidiane di un tecnico **IT Helpdesk** e **Junior System Administrator**. 

L'obiettivo del lab è simulare una rete aziendale con **Windows Server 2022**, **Windows 11** e **Linux (Lubuntu 24.04)**, configurare i servizi di base (Active Directory, DNS, DHCP, cartelle condivise) e risolvere 4 ticket di assistenza realistici documentando i passaggi.

---

## 1. Struttura della Rete e Macchine Virtuali

Le tre macchine virtuali comunicano su una rete interna isolata su VMware (`VMnet2`, subnet `192.168.10.0/24`). Il server `DC01` gestisce sia il DNS sia l'assegnazione automatica degli indirizzi IP tramite DHCP.

```text
                       [ Rete Interna Isolata: VMnet2 ]
                                 192.168.10.0/24
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        │                               │                               │
        ▼                               ▼                               ▼
┌───────────────────┐           ┌───────────────────┐           ┌───────────────────┐
│       DC01        │           │     WIN-CL01      │           │     LNX-CL01      │
│  192.168.10.10    │           │ 192.168.10.100    │           │ 192.168.10.101    │
├───────────────────┤           ├───────────────────┤           ├───────────────────┤
│ Win Server 2022   │           │ Windows 11 Pro    │           │ Lubuntu 24.04 LTS │
│ • AD DS (corp.local)          │ • Unito al dominio│           │ • Unito al dominio│
│ • DNS & DHCP      │           │ • GPO attive      │           │ • realmd / SSSD   │
│ • Cartelle SMB    │           │ • Disco di rete Z:│           │ • SSH & Sudo      │
└───────────────────┘           └───────────────────┘           └───────────────────┘
```

| Nome PC | Sistema Operativo | Indirizzo IP | Cosa fa nel lab |
| :--- | :--- | :--- | :--- |
| **`DC01`** | Windows Server 2022 | `192.168.10.10` (Fisso) | Domain Controller (`corp.local`), server DNS, server DHCP (`192.168.10.0`) e cartelle condivise |
| **`WIN-CL01`** | Windows 11 Pro | `192.168.10.100` (DHCP) | Postazione utente Windows collegata al dominio per testare policy, login e unità di rete |
| **`LNX-CL01`** | Lubuntu 24.04.4 LTS | `192.168.10.101` (DHCP) | Postazione utente Linux integrata in Active Directory (`realmd`, `sssd`) e gestita via SSH |

---

## 2. Configurazione Active Directory e Group Policy

### Organizational Units (OU) e Delega Helpdesk
Per organizzare utenti e computer aziendali ho creato l'unità organizzativa principale **`Corp_Italia`**, divisa in quattro sottocartelle:
* **`Vendite`**: utenti del reparto commerciale (es. `m.rossi`) e gruppo `GG_Vendite`.
* **`Amministrazione`**: utenti amministrativi e gruppo `GG_Amministrazione`.
* **`IT_Helpdesk`**: account del tecnico di supporto (`s.khan`). Per evitare di usare sempre `Administrator`, ho configurato una **delega** che permette al tecnico solo di resettare password e sbloccare account dentro `Corp_Italia`.
* **`Workstations`**: i due computer client `WIN-CL01` e `LNX-CL01`.

![Struttura Organizational Units Active Directory](screenshots/01_ad_struttura_ou.png)

### Group Policy (GPO) configurate
* **`GPO_Sicurezza_Password`** *(collegata a `corp.local`, ordine `1`)*: impone password di almeno 10 caratteri e blocca l'account dopo **5 tentativi sbagliati**.
* **`GPO_Drive_Vendite`** *(collegata a `Vendite`)*: collega in automatico la cartella condivisa `\\DC01\Vendite` come disco **`Z:`** quando un utente delle vendite fa login.
* **`GPO_Blocco_PannelloControllo`** *(collegata a `Vendite`)*: blocca l'accesso al Pannello di Controllo e alle Impostazioni di Windows agli utenti standard.

![Precedenza GPO e Link Order](screenshots/02_gpo_precedenza.png)

![Scope DHCP e Address Leases](screenshots/03_dhcp_scope_leases.png)

---

## 3. I 4 Ticket simulati e risolti

### Ticket #001 — Account bloccato e reset password con utente delegato
* **Problema:** L'utente `m.rossi@corp.local` non riesce più ad accedere al suo PC `WIN-CL01` perché ha sbagliato la password più volte e l'account risulta bloccato.
* **Cosa ho controllato:** 
  1. Verificando l'utente su `DC01` con `Get-ADUser m.rossi -Properties LockedOut,BadPwdCount`, ho confermato il superamento della soglia di 5 errori.
  2. Durante i test iniziali avevo notato che il blocco non scattava perché la `Default Domain Policy` (`Link Order 1`) aveva la soglia impostata su `0` e prevaleva sulla mia `GPO_Sicurezza_Password` (`Link Order 2`).
* **Come ho risolto:**
  * Ho spostato `GPO_Sicurezza_Password` al **`Link Order 1`** in *Group Policy Management* e aggiornato i criteri sul server con `gpupdate /force`.
  * Ho aperto Active Directory (`dsa.msc`) usando l'account delegato del tecnico Helpdesk (`CORP\s.khan` tramite `runas`), sbloccato l'account di Mario Rossi e impostato una nuova password temporanea con obbligo di cambio al primo accesso.
* **Verifica:** Mario Rossi ha effettuato il login su `WIN-CL01`, impostato la sua nuova password personale e ritrovato il disco di rete `Z:` attivo.

![Account Lockout verificato](screenshots/04_t1_account_bloccato.png)

![Sblocco e reset password tramite utenza delegata](screenshots/05_t1_delega_reset_ok.png)

---

### Ticket #002 — Nessuna connessione di rete e indirizzo APIPA (`169.254.x.x`)
* **Problema:** Su `WIN-CL01` non si apre più la cartella condivisa `Z:` e l'icona di rete segnala assenza di connessione.
* **Cosa ho controllato:**
  * Con `ipconfig /all` ho visto che il PC aveva un indirizzo **`169.254.x.x` (APIPA)** senza Gateway né server DNS: questo indica che il client non riesce a contattare il server DHCP.
  * Provando `ping 192.168.10.10` e `nslookup corp.local` non arrivava risposta dal server perché la scheda di rete della VM era collegata alla rete isolata sbagliata (`VMnet3`).
* **Come ho risolto:**
  * Ho ricollegato la scheda di rete di `WIN-CL01` alla rete aziendale corretta (`VMnet2`).
  * Dal Prompt dei comandi ho richiesto un nuovo indirizzo IP e pulito la cache DNS:
    ```cmd
    ipconfig /renew
    ipconfig /flushdns
    ```
* **Verifica:** Il PC ha ripreso l'IP `192.168.10.100`, `nslookup corp.local` ha risolto correttamente `192.168.10.10` e la cartella `\\DC01\Vendite` è tornata accessibile.

![Diagnosi APIPA e timeout DHCP](screenshots/06_t2_apipa_errore.png)

![Ripristino connettività DHCP e DNS](screenshots/07_t2_dhcp_ripristinato.png)

---

### Ticket #003 — "Accesso negato" su cartella condivisa (Token Kerberos e Permessi)
* **Problema:** L'utente `m.rossi`, appena aggiunto al gruppo `GG_Amministrazione`, riceve *"Accesso negato"* provando ad aprire e creare file in `\\DC01\Amministrazione`.
* **Cosa ho controllato:**
  1. Su `WIN-CL01`, il comando `whoami /groups` mostrava che la sessione già aperta di Mario non aveva ancora aggiornato i nuovi gruppi Active Directory.
  2. Su `DC01`, confrontando `Get-SmbShareAccess -Name "Amministrazione"` e `icacls`, ho scoperto che i permessi NTFS davano diritto di modifica (`M`), ma i permessi di condivisione SMB erano rimasti su sola lettura (`Read`). In Windows vince sempre il permesso più restrittivo.
* **Come ho risolto:**
  * Ho aggiornato i ticket Kerberos sul client con `klist purge` (e nuovo logon dell'utente).
  * Su `DC01` ho aggiornato il permesso di condivisione SMB in `Change` tramite PowerShell:
    ```powershell
    Grant-SmbShareAccess -Name "Amministrazione" -AccountName "CORP\GG_Amministrazione" -AccessRight Change -Force
    ```
* **Verifica:** Da `WIN-CL01` ho aperto `\\DC01\Amministrazione` e creato/modificato il file di prova `Consuntivo_Vendite.txt` senza errori.

![Audit conflitto permessi Share e NTFS](screenshots/08_t3_conflitto_share_ntfs.png)

![Accesso in scrittura verificato su share](screenshots/09_t3_accesso_scrittura_ok.png)

---

### Ticket #004 — Accesso SSH rifiutato e permessi `sudo` su client Linux (`LNX-CL01`)
* **Problema:** Da `WIN-CL01` il collegamento SSH verso `LNX-CL01` dà `Connection refused` e l'account di dominio del tecnico (`s.khan@corp.local`) non ha i permessi `sudo` sulla macchina Linux.
* **Cosa ho controllato:**
  * Su `LNX-CL01` ho controllato porte e servizi (`ss -tulpn`, `systemctl status ssh`) verificando che `openssh-server` non era installato.
  * Su `DC01` mancava il record DNS Host (A) per `LNX-CL01` e su Linux non era stata configurata alcuna regola in `/etc/sudoers.d/` per gli utenti Active Directory.
* **Come ho risolto:**
  * Dopo aver risolto la risoluzione del dominio `.local` su Linux (`systemd-resolved` e `/etc/nsswitch.conf`) e unito la macchina al dominio (`realm join`), ho installato e avviato il server SSH (`sudo apt install -y openssh-server && sudo systemctl enable --now ssh`).
  * Ho aggiunto il record DNS A `LNX-CL01` (`192.168.10.101`) su `DC01`.
  * Ho creato il file `/etc/sudoers.d/ad-helpdesk` per abilitare `s.khan@corp.local` all'uso di `sudo`, controllando la sintassi con `sudo visudo -c`.
* **Verifica:** Da `WIN-CL01` mi sono collegato via SSH con `ssh s.khan@corp.local@LNX-CL01.corp.local`, verificando la creazione automatica della cartella `/home/s.khan@corp.local`

![Integrazione Linux AD e validazione visudo](screenshots/10_t4_linux_ad_sudoers.png)

![Sessione SSH remota da Windows a Linux con privilegi sudo](screenshots/11_t4_ssh_remoto_win_to_linux.png)

---

## 4. Cosa ho praticato in questo lab

* **Windows Server & Active Directory:** installazione Domain Controller, gestione utenti/gruppi, creazione OU, delega permessi per l'Helpdesk e risoluzione conflitti di precedenza tra GPO.
* **Rete e Troubleshooting:** configurazione DNS (record A) e DHCP, analisi problemi di connessione con `ipconfig`, `ping`, `nslookup`, risoluzione indirizzi APIPA.
* **Cartelle condivise e permessi:** gestione permessi NTFS (`icacls`) e Share SMB, aggiornamento token Kerberos (`whoami /groups`, `klist purge`).
* **Linux in rete aziendale:** join al dominio Active Directory con `realmd` e `SSSD`, risoluzione DNS `.local`, configurazione accesso remoto SSH e gestione `sudoers`.
