# AnyDrive

**Sincronizza le cartelle del tuo computer con più account Google Drive insieme, e decidi cartella per cartella su quale drive vanno.**

AnyDrive è un'app desktop per macOS, Windows e Linux. Colleghi tutti gli account Google Drive che usi (personale, lavoro, associazione…) e abbini ogni cartella del computer al drive giusto, con le tue regole di sincronizzazione.

> Software di proprietà di Matteo Tibiletti.

<!-- APP_VERSION_BLOCK_START -->
## Ultima versione: v0.1.0

Scarica l'ultima versione per il tuo sistema operativo:

[![macOS Apple Silicon e Intel — Scarica DMG](https://img.shields.io/badge/macOS%20Apple%20Silicon%20e%20Intel-Scarica%20DMG-111111?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/teotibi/Anydrive-Downloads/releases/download/macos-latest/AnyDrive-mac.dmg)

[![Windows 64 bit — Scarica installer](https://img.shields.io/badge/Windows%2064%20bit-Scarica%20installer-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/teotibi/Anydrive-Downloads/releases/download/windows-latest/AnyDrive-Setup-windows.exe)

[![Linux 64 bit — Scarica AppImage](https://img.shields.io/badge/Linux%2064%20bit-Scarica%20AppImage-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/teotibi/Anydrive-Downloads/releases/download/linux-latest/AnyDrive-linux.AppImage)

[Altre versioni e release precedenti](https://github.com/teotibi/Anydrive-Downloads/releases)
<!-- APP_VERSION_BLOCK_END -->

## Presentazione

- Più account Google Drive collegati insieme, ognuno con il suo colore e lo spazio usato.
- Ogni cartella del computer va sul drive che scegli tu: solo caricamento, solo scarico o in entrambe le direzioni.
- Eliminazioni prudenti: per impostazione predefinita i file finiscono nel cestino di Drive, mai cancellati per sempre, e c'è un blocco di sicurezza se una sincronizzazione vorrebbe eliminare troppi file.
- Conflitti gestiti: tieni entrambe le versioni (con la data nel nome) oppure vince la più recente.
- Sincronizzazione all'avvio, ogni 15 minuti o quasi in tempo reale; pausa e ripresa in un clic.
- Esclusioni in stile `.gitignore`, limiti di velocità e trasferimenti in parallelo.
- Funziona anche con i Drive condivisi.
- Su macOS: voce **Sincronizza con AnyDrive…** nel tasto destro del Finder.
- Parte con il sistema e resta nella barra dei menu / area di notifica.

## Installazione

### macOS — Apple Silicon e Intel

1. Scarica il DMG.
2. Aprilo e trascina AnyDrive nella cartella Applicazioni.
3. Al primo avvio, se macOS mostra un avviso, fai clic destro sull'app e scegli **Apri**.

L'app non è ancora firmata con un certificato Apple a pagamento.

### Windows — 64 bit

1. Scarica l'installer.
2. Avvialo e segui la procedura guidata.
3. Se Windows mostra “Windows ha protetto il PC”, scegli **Ulteriori informazioni** e poi **Esegui comunque**.

Il programma non è ancora firmato con un certificato a pagamento.

### Linux — 64 bit

1. Scarica l'AppImage.
2. Rendila eseguibile: `chmod +x AnyDrive-linux.AppImage` (oppure clic destro > Proprietà > Permessi > “Consenti l'esecuzione come programma”).
3. Avviala con un doppio clic. Se il sistema chiede FUSE: `sudo apt install libfuse2`.

Nella pagina delle release c'è anche il pacchetto `.deb` per Ubuntu e Debian.

## Collegare Google Drive

Google non permette ai programmi di entrare in Drive con email e password: al primo collegamento AnyDrive apre la pagina di accesso di Google, scegli l'account e accetti. Una volta sola per account; poi AnyDrive rinnova l'accesso da solo e custodisce le chiavi nel portachiavi del sistema.

Per ora serve un progetto Google Cloud personale, gratuito, da preparare una volta sola:

1. Vai su <https://console.cloud.google.com/> e crea un progetto (es. «AnyDrive»).
2. **API e servizi → Libreria** → cerca **Google Drive API** → *Abilita*.
3. **API e servizi → Schermata consenso OAuth** → tipo *Esterno* → compila nome e email → aggiungi il tuo indirizzo (e gli altri account che userai) tra gli *utenti di test*.
4. Sempre lì, **Pubblica l'app** («In produzione»): se resta in «Test», Google fa scadere l'accesso dopo 7 giorni. Per uso personale non serve la verifica; comparirà l'avviso «app non verificata»: *Avanzate → Vai a AnyDrive*.
5. **Credenziali → Crea credenziali → ID client OAuth** → tipo **App desktop** → copia **Client ID** e **Client secret**.
6. In AnyDrive: **Aggiungi account Google Drive** → apri «Google Cloud», incolla Client ID e Client secret (restano nel portachiavi del sistema) → inserisci l'email → *Salva e accedi con Google*.

Il Client secret è tuo: non condividerlo e non pubblicarlo.

<!-- CHANGELOG_START -->
## Cosa c'è di nuovo in v0.1.0

### macOS

AnyDrive 0.1.0 per Mac (Apple Silicon e Intel)
Software di proprietà di Matteo Tibiletti

Installazione
1. Apri AnyDrive-0.1.0-mac.dmg
2. Trascina AnyDrive nella cartella Applicazioni
3. Al primo avvio fai clic destro su AnyDrive > Apri > Apri
   (l'app non è ancora firmata con un certificato Apple a pagamento)

Al primo avvio AnyDrive aggiunge nel Finder la voce
«Sincronizza con AnyDrive…» (clic destro su una cartella > Azioni rapide).
Se non compare: Impostazioni di Sistema > Estensioni > Finder > Azioni rapide.

Per collegare Google Drive serve un Client ID Google Cloud di tipo «App desktop»:
la guida passo passo è nella pagina di download:
https://github.com/teotibi/Anydrive-Downloads#collegare-google-drive

Requisiti: macOS 10.13 o successivo (provato finora solo su un Mac Apple Silicon recente).


### Windows

AnyDrive 0.1.0 per Windows (64 bit)
Software di proprietà di Matteo Tibiletti

Installazione
1. Fai doppio clic su AnyDrive-Setup-0.1.0-windows.exe
2. Se Windows mostra "Windows ha protetto il PC", scegli "Ulteriori informazioni" > "Esegui comunque"
   (il programma non è ancora firmato con un certificato a pagamento)
3. Segui la procedura guidata; troverai AnyDrive nel menu Start.
   Se sul PC manca Microsoft Edge WebView2, l'installer lo scarica da solo
   (su Windows 10 e 11 aggiornati è già presente).

Su Windows non c'è la voce nel tasto destro: le cartelle si aggiungono dalla
finestra principale. Da riga di comando: anydrive --link "C:\percorso\cartella"

Per collegare Google Drive serve un Client ID Google Cloud di tipo «App desktop»:
la guida passo passo è nella pagina di download:
https://github.com/teotibi/Anydrive-Downloads#collegare-google-drive

Requisiti: Windows 10 o 11, 64 bit.
Prima versione: su Windows è stata compilata ma non ancora provata a fondo.


### Linux

AnyDrive 0.1.0 per Linux (64 bit)
Software di proprietà di Matteo Tibiletti

Uso con AppImage (non serve installare nulla)
1. Rendi eseguibile il file:   chmod +x AnyDrive-0.1.0-linux.AppImage
   (oppure: clic destro > Proprietà > Permessi > "Consenti l'esecuzione come programma")
2. Avvialo con doppio clic o dal terminale:   ./AnyDrive-0.1.0-linux.AppImage
   Se il sistema chiede FUSE:   sudo apt install libfuse2    (Ubuntu/Debian)
   oppure:   ./AnyDrive-0.1.0-linux.AppImage --appimage-extract  e poi  ./squashfs-root/AppRun

In alternativa, su Ubuntu e Debian, il pacchetto AnyDrive-0.1.0-linux.deb:
   sudo apt install ./AnyDrive-0.1.0-linux.deb

Su Linux non c'è la voce nel tasto destro: le cartelle si aggiungono dalla
finestra principale. Da riga di comando: anydrive --link /percorso/cartella
Le chiavi di accesso vanno nel portachiavi del sistema (GNOME Keyring / KWallet).

Per collegare Google Drive serve un Client ID Google Cloud di tipo «App desktop»:
la guida passo passo è nella pagina di download:
https://github.com/teotibi/Anydrive-Downloads#collegare-google-drive

Requisiti: Linux 64 bit (x86_64), compilato su Ubuntu 22.04.
Prima versione: su Linux è stata provata solo in un ambiente di prova, non su un PC vero.


<!-- CHANGELOG_END -->

## Limitazioni

AnyDrive è alla prima versione, in prova: le versioni Windows e Linux sono state provate meno di quella macOS. I file Google Docs, Fogli e Presentazioni non vengono ancora esportati (restano solo su Drive). La voce nel tasto destro esiste solo su macOS; su Windows e Linux si usa la finestra principale.

AnyDrive è un programma indipendente: non è un prodotto Google né è approvato da Google. Google Drive è un marchio di Google LLC.

Per segnalare un problema o proporre un miglioramento, apri una [segnalazione](https://github.com/teotibi/Anydrive-Downloads/issues).
