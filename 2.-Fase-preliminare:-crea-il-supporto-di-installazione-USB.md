### Siamo pronti per iniziare: prima di tutto per seguire questa fase sarà necessario possedere un suppporto USB (USB Drive) con i seguenti requisiti:
* Almeno `4GB` di memoria
* Drive formattato in `FAT32` con **[Rufus](https://rufus.ie/it/)**

In questa guida seguiremo il suddetto metodo "Online", effettuabile da macOS/Linux o Windows. Qui approfondiremo la versione per Windows.

## Pre-requisiti
* Connessione ad internet (cablata o wireless)
* Python eseguibile da CMD (Da scaricare da qui: https://apps.microsoft.com/store/detail/python-310/9PJPW5LDXLZ5?hl=it-it&gl=it)

## EFI
Per prima cosa scarica la seguente release di OpenCore https://github.com/acidanthera/OpenCorePkg/releases, ed estrai il contenuto dell'archivio all'interno di una directory che chiameremo convenzionalmente `OpenCore Pkg`.

Dopodiché naviga nella path `...\OpenCore Pkg\X64` e copia la cartella `EFI`.

Ora recati nel `Desktop` (o nella directory che più ti fa comodo) e crea una nuova cartella che chiameremo `Hackintosh`, successivamente accedi all'interno di quest'ultima e incolla la cartella `EFI` precedentemente copiata.

## Ottimizzazione
Una volta fatto ciò sarà necessario rimuovere alcuni file al momento superflui.
* Per prima cosa recati in `...\Hackintosh\EFI\OC\Drivers`, e rimuovi tutti i file `.efi` tranne `OpenRuntime.efi`.
* Successivamente recati in `...\Hackintosh\EFI\OC\Tools`, e ripeti il medesimo procedimento rimuovendo ogni file a discapito di `OpenShell.efi`.