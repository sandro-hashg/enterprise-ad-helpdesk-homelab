# enterprise-ad-helpdesk-homelab
Enterprise Windows Server 2022 Active Directory, GPO &amp; Hybrid Windows/Linux Helpdesk Lab (VMware)
# Enterprise Active Directory & Hybrid IT Helpdesk Home Lab

Progetto pratico di amministrazione di sistema e supporto tecnico IT (Tier 1 / Tier 2) realizzato in ambiente virtualizzato **VMware Workstation Pro**. L'infrastruttura simula una rete aziendale ibrida basata su **Windows Server 2022**, **Windows 11 Pro** e **Linux (Lubuntu 24.04 LTS)**, progettata per implementare sicurezza centralizzata, controllo degli accessi basato sul *Principio del Privilegio Minimo* e risoluzione di incidenti operativi reali.

---

## 1. Architettura di Rete e Virtual Machines

L'ambiente opera su una rete virtuale isolata (`VMnet2` — subnet `192.168.10.0/24`) con servizi DNS e DHCP erogati centralmente dal Domain Controller (`DC01`), evitando conflitti con la rete host.

```text
                       [ Rete Aziendale Isolata: VMnet2 ]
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
│ • AD DS (corp.local)          │ • Domain Joined   │           │ • realmd / SSSD   │
│ • DNS & DHCP      │           │ • GPO Enforcement │           │ • Kerberos / PAM  │
│ • File Server SMB │           │ • Mapped Drive Z: │           │ • OpenSSH & Sudo  │
└───────────────────┘           └───────────────────┘           └───────────────────┘
```

| Hostname | Sistema Operativo | Indirizzo IP | Ruolo e Servizi Principali |
| :--- | :--- | :--- | :--- |
| **`DC01`** | Windows Server 2022 Standard | `192.168.10.10` (Statico) | Active Directory Domain Services (`corp.local`), DNS Server, DHCP Server (`Scope 192.168.10.0`), File Server SMB |
| **`WIN-CL01`** | Windows 11 Pro | `192.168.10.100` (DHCP) | Workstation client Windows integrata nel dominio, test Group Policy, mappatura unità condivise |
| **`LNX-CL01`** | Lubuntu 24.04.4 LTS | `192.168.10.101` (DHCP) | Workstation client Linux integrata in Active Directory (`realmd`, `sssd`, `adcli`), accesso remoto SSH |

---

## 2. Progettazione Active Directory, GPO e Sicurezza

### Struttura Organizational Units (OU) e Deleghe (*Least Privilege*)
Per separare le policy per reparto e delegare le operazioni di supporto senza esporre l'account `Domain Admin`, è stata creata la gerarchia **`Corp_Italia`**:
* **`OU=Vendite`**: utenze commerciali (es. `m.rossi`) e gruppo di sicurezza `GG_Vendite`.
* **`OU=Amministrazione`**: utenze amministrative e gruppo di sicurezza `GG_Amministrazione`.
* **`OU=IT_Helpdesk`**: tecnici di supporto (`s.khan`) con **controllo delegato** limitato al reset delle password e allo sblocco degli account utente all'interno di `Corp_Italia`.
* **`OU=Workstations`**: oggetti computer di dominio (`WIN-CL01` e `LNX-CL01`).

![Struttura Organizational Units Active Directory](screenshots/01_ad_struttura_ou.png)

### Group Policy Objects (GPO) Implementate
* **`GPO_Sicurezza_Password`** *(Collegata a `corp.local`, Link Order `1`)*: impone lunghezza minima password di 10 caratteri, requisiti di complessità e blocco automatico dell'account dopo **5 tentativi di logon errati**.
* **`GPO_Drive_Vendite`** *(Collegata a `OU=Vendite`)*: monta automaticamente la cartella di rete `\\DC01\Vendite` sull'unità **`Z:`** al logon degli utenti del reparto.
* **`GPO_Blocco_PannelloControllo`** *(Collegata a `OU=Vendite`)*: inibisce l'accesso al Pannello di Controllo e alle Impostazioni di sistema agli utenti standard.

![Precedenza GPO e Link Order](screenshots/02_gpo_precedenza.png)

![Scope DHCP e Address Leases](screenshots/03_dhcp_scope_leases.png)

---

## 3. Simulazione e Risoluzione Ticket Helpdesk

### Ticket `INC-2026-001` — Account Lockout & Reset Password Delegato
* **Segnalazione:** L'utente `m.rossi@corp.local` segnala il blocco della propria postazione `WIN-CL01` dopo ripetuti tentativi di accesso errati.
* **Diagnosi & Root Cause:**
  1. Superamento della soglia di 5 tentativi errati definita dalla `GPO_Sicurezza_Password`.
  2. Durante il collaudo iniziale della policy, è emerso che la `Default Domain Policy` (`Link Order 1`) manteneva la soglia di blocco disabilitata (`0`), sovrascrivendo la nuova GPO (`Link Order 2`).
* **Risoluzione Tecnica:**
  * Riordinata la precedenza GPO portando `GPO_Sicurezza_Password` al **`Link Order 1`** e aggiornato il Domain Controller tramite `gpupdate /force`.
  * Avviata la console `dsa.msc` con le credenziali delegate del tecnico Helpdesk (`CORP\s.khan` tramite `runas` con contesto `RunAsInvoker`), verificato lo stato lockout (`Get-ADUser m.rossi -Properties LockedOut,BadPwdCount`), sbloccato l'account e reimpostata una password temporanea conforme con flag *User must change password at next logon*.
* **Verifica:** Primo accesso eseguito con successo su `WIN-CL01`, aggiornamento della password personale da parte dell'utente e ripristino automatico dell'unità condivisa `Z:`.

![Account Lockout verificato](screenshots/04_t1_account_bloccato.png)

![Sblocco e reset password tramite utenza delegata](screenshots/05_t1_delega_reset_ok.png)

---

### Ticket `INC-2026-002` — Guasto di Rete e Indirizzamento APIPA (`169.254.x.x`)
* **Segnalazione:** Impossibilità di accedere alle risorse condivise (`Z:`) e assenza di connettività di rete su `WIN-CL01`.
* **Diagnosi & Root Cause:**
  * Eseguito audit TCP/IP tramite `ipconfig /all`: la scheda Ethernet mostrava un indirizzo autoconfigurato **APIPA (`169.254.x.x`)**, assenza di Default Gateway e DNS non configurato.
  * I test `ping 192.168.10.10` e `nslookup corp.local` confermavano il mancato raggiungimento del server DHCP/DNS dovuto all'attestazione della workstation su una VLAN errata/isolata (`VMnet3`).
* **Risoluzione Tecnica:**
  * Ricollegata l'interfaccia di rete di `WIN-CL01` alla VLAN aziendale corretta (`VMnet2`).
  * Forzato il rilascio di un nuovo lease DHCP e la pulizia della cache DNS locale:
    ```cmd
    ipconfig /renew
    ipconfig /flushdns
    ```
* **Verifica:** Riassegnazione dell'indirizzo `192.168.10.100`, risoluzione DNS di `corp.local` su `192.168.10.10` confermata e ripristino dell'accesso a `\\DC01\Vendite`.

![Diagnosi APIPA e timeout DHCP](screenshots/06_t2_apipa_errore.png)

![Ripristino connettività DHCP e DNS](screenshots/07_t2_dhcp_ripristinato.png)

---

### Ticket `INC-2026-003` — Conflitto Permessi Share/NTFS e Token Kerberos
* **Segnalazione:** L'utente `m.rossi`, pur essendo stato inserito nel gruppo `GG_Amministrazione`, riceve *"Accesso negato"* tentando di aprire e salvare file nella cartella condivisa `\\DC01\Amministrazione`.
* **Diagnosi & Root Cause:**
  1. **Token Kerberos obsoleto:** l'output di `whoami /groups` su `WIN-CL01` mostrava che la sessione attiva non conteneva ancora il nuovo gruppo `GG_Amministrazione`.
  2. **Disallineamento Share vs NTFS:** l'audit su `DC01` tramite `Get-SmbShareAccess` e `icacls` ha evidenziato che i permessi NTFS concedevano `Modify (M)` a `GG_Amministrazione`, mentre i permessi di condivisione SMB erano limitati a `Read` (prevalenza del criterio più restrittivo).
* **Risoluzione Tecnica:**
  * Rinnovati i ticket Kerberos sul client tramite `klist purge` e nuovo logon dell'utente.
  * Allineati i permessi di condivisione SMB su `DC01` tramite PowerShell:
    ```powershell
    Grant-SmbShareAccess -Name "Amministrazione" -AccountName "CORP\GG_Amministrazione" -AccessRight Change -Force
    ```
* **Verifica:** Creazione, modifica e salvataggio del file di test `Consuntivo_Vendite.txt` dentro `\\DC01\Amministrazione` da `WIN-CL01` completati senza errori.

![Audit conflitto permessi Share e NTFS](screenshots/08_t3_conflitto_share_ntfs.png)

![Accesso in scrittura verificato su share](screenshots/09_t3_accesso_scrittura_ok.png)

---

### Ticket `INC-2026-004` — Integrazione Linux Active Directory, SSH e Privilegi `sudo`
* **Segnalazione:** Impossibilità di amministrare da remoto via SSH la workstation Linux `LNX-CL01` da `WIN-CL01` (`Connection refused`) e assenza di privilegi `sudo` per l'utenza tecnica Active Directory (`s.khan@corp.local`).
* **Diagnosi & Root Cause:**
  * Analisi socket e servizi su `LNX-CL01` (`ss -tulpn`, `systemctl status ssh`): pacchetto `openssh-server` non installato.
  * Assenza del record DNS Host (A) per `LNX-CL01` nella zona `corp.local` e mancanza di mappatura dei privilegi amministrativi per gli utenti di dominio in `/etc/sudoers.d/`.
* **Risoluzione Tecnica:**
  * Risolto il conflitto mDNS `.local` su `systemd-resolved` / `/etc/nsswitch.conf` e completato il domain join tramite `realm join -U Administrator corp.local` con creazione automatica delle home directory (`pam-auth-update --enable mkhomedir`).
  * Installato e abilitato il demone SSH (`sudo apt install -y openssh-server && sudo systemctl enable --now ssh`) e registrato il record DNS A `LNX-CL01.corp.local` (`192.168.10.101`) su `DC01`.
  * Configurati i permessi amministrativi in `/etc/sudoers.d/ad-helpdesk` validati con `sudo visudo -c`.
* **Verifica:** Connessione SSH stabilita da `WIN-CL01` (`ssh s.khan@corp.local@LNX-CL01.corp.local`), creazione automatica di `/home/s.khan@corp.local` ed esecuzione verificata di `sudo systemctl status sssd`.

![Integrazione Linux AD e validazione visudo](screenshots/10_t4_linux_ad_sudoers.png)

![Sessione SSH remota da Windows a Linux con privilegi sudo](screenshots/11_t4_ssh_remoto_win_to_linux.png)

---

## 4. Competenze Tecniche Dimostrate

* **Windows Server & Active Directory:** Installazione e promozione Domain Controller (AD DS), progettazione OU, delega amministrativa (*Least Privilege*), gestione utenti/gruppi, Group Policy Management (GPMC) e risoluzione conflitti di precedenza GPO.
* **Networking & Infrastruttura:** Configurazione DNS (Forward Lookup Zones, record A), DHCP (Scope, Lease), segmentazione VLAN virtuale (`VMnet2`/`VMnet3`), troubleshooting TCP/IP, APIPA, `ipconfig`, `nslookup`, `ss`.
* **Storage & Access Control:** Gestione File Server SMB, permessi NTFS (`icacls`), risoluzione conflitti Share/NTFS e diagnostica token Kerberos (`whoami /groups`, `klist`).
* **Linux System Administration:** Integrazione client Linux in Active Directory (`realmd`, `sssd`, `adcli`, Kerberos), configurazione `systemd-resolved` / `nsswitch.conf`, amministrazione remota OpenSSH e gestione granulare `sudoers`.
