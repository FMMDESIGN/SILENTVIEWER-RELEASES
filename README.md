# SilentViewer

<p align="center">
  <img src="assets/logo.png" alt="" width="96" height="96">
</p>

<p align="center">
  <strong>I tuoi modelli 3D, chiari da ogni lato.</strong><br>
  Visualizzatore desktop per STL, OBJ, PLY, GLB, glTF, FBX, 3MF, AMF e Collada.
</p>

<p align="center">
  <a href="https://github.com/FMMDESIGN/SILENTVIEWER-RELEASES/releases/latest"><strong>⬇ Scarica l'ultima versione</strong></a>
</p>

<p align="center">
  Windows 10/11 · Zorin OS/Ubuntu/Debian · Fedora/RHEL/openSUSE · AppImage portatile
</p>

<p align="center">
  <img src="assets/studio.png" alt="SilentViewer con un modello 3D aperto" width="100%">
</p>

## Cosa fa

SilentViewer apre un modello 3D in locale e lo mostra con la geometria giusta per
esaminarlo: misure immediate, vista fluida e stili di resa pensati per leggere meglio
forme, spigoli e superfici. Non serve caricare nulla e non serve una connessione.

- **Nove formati 3D**: STL, OBJ, PLY, GLB, glTF, FBX, 3MF, AMF e Collada.
- **Dieci stili di resa**: Studio, Creta, Filamento, Pixel art, Normali, Raggi X,
  Wireframe, Progetto (cianografia), Aurora e Flat.
- **Misure immediate**: ingombro X/Y/Z, numero di triangoli, volume, superficie e peso
  del file.
- **Vista fluida**: orbita, pan, zoom, ruota automatica, griglia adattiva, assi X/Y/Z e
  reinquadro.
- **Un solo gesto**: trascina il file nella finestra oppure aprilo dal file manager.
- **Export PNG** della vista corrente, con lo stile attivo.
- **Tutto in locale**: nessuna telemetria e nessun upload. L'unica connessione è il
  controllo degli aggiornamenti.

## Un modello, dieci sguardi

| Creta | Filamento | Wireframe |
| --- | --- | --- |
| ![Creta](assets/clay.png) | ![Filamento](assets/filament.png) | ![Wireframe](assets/wire.png) |

| Progetto | Aurora | Raggi X |
| --- | --- | --- |
| ![Progetto](assets/blueprint.png) | ![Aurora](assets/aurora.png) | ![Raggi X](assets/xray.png) |

## Formati supportati

SilentViewer legge la geometria; materiali e texture non vengono caricati. Gli stili
dell'app sostituiscono la resa originale del file.

| Formato | Estensioni | Unità e orientamento |
| --- | --- | --- |
| STL | `.stl` | Millimetri, Z-up |
| OBJ | `.obj` | Millimetri, Y-up ruotato in Z-up |
| PLY | `.ply` | Millimetri, Z-up |
| GLB, glTF | `.glb`, `.gltf` | Scala ×1000, Y-up ruotato in Z-up |
| FBX | `.fbx` | `UnitScaleFactor` ×10, Y-up ruotato in Z-up |
| 3MF | `.3mf` | Unità dichiarata: µm, mm, cm, in, ft, m. Z-up |
| AMF | `.amf` | Millimetri, Z-up |
| Collada | `.dae` | Scala ×1000, Y-up ruotato in Z-up |

Limiti da conoscere:

- Un `.gltf` con buffer esterni va convertito in `.glb` o in glTF con dati incorporati;
  Draco e Meshopt non sono supportati.
- STEP, IGES, VRML e 3DS non sono supportati.
- Il volume è indicativo sulle mesh aperte.

## Scarica e installa

Scegli il pacchetto per il tuo sistema dalla pagina
[Ultima release](https://github.com/FMMDESIGN/SILENTVIEWER-RELEASES/releases/latest),
scarica il file e poi esegui il comando corrispondente.

| Sistema | Pacchetto | Installazione |
| --- | --- | --- |
| Windows 10/11 x64 | Installer `.exe` | Esegui il file e conferma il prompt UAC |
| Zorin OS, Ubuntu, Debian, Mint | `.deb` x86_64 | `sudo apt install ./SilentViewer-*-linux-amd64.deb` |
| Fedora, RHEL | `.rpm` x86_64 | `sudo dnf install --nogpgcheck ./SilentViewer-*-linux-x86_64.rpm` |
| openSUSE | `.rpm` x86_64 | `sudo zypper install --allow-unsigned-rpm ./SilentViewer-*-linux-x86_64.rpm` |
| Linux portatile | AppImage x86_64 | `chmod +x SilentViewer-*-linux-x86_64.AppImage` e avvialo |

Esegui i comandi nella cartella in cui hai scaricato il pacchetto. I nomi dei file
contengono la versione; `*` nella tabella indica proprio la parte da adattare al file
scaricato. Su Zorin OS/Ubuntu/Debian in alternativa puoi usare `sudo dpkg -i` e poi
`sudo apt-get install -f` per risolvere le dipendenze.

> [!TIP]
> Zorin OS è basato su Ubuntu: usa il pacchetto `.deb` amd64 con il comando indicato.

> [!IMPORTANT]
> I pacchetti non sono firmati digitalmente. Windows SmartScreen può mostrare un avviso
> e l'editore risulta sconosciuto. Scarica solo da questa pagina.

> [!NOTE]
> `apt install` non scarica il file: scarica prima il `.deb` dalla pagina delle release,
> poi esegui il comando nella cartella in cui si trova.

Se il sistema non ha FUSE 2, l'AppImage si avvia con
`./SilentViewer-*-linux-x86_64.AppImage --appimage-extract-and-run`.

### Requisiti

- **Windows**: Windows 10/11 a 64 bit.
- **Linux**: x86_64 con un desktop GTK 3. I pacchetti `.deb` e `.rpm` installano le
  dipendenze necessarie tramite il gestore di pacchetti.
- **AppImage**: Linux x86_64; FUSE 2 oppure l'opzione `--appimage-extract-and-run`.
- **macOS**: non è al momento supportato.

## Aggiornamenti

Su Windows, nell'AppImage e nelle installazioni `.deb`/`.rpm` l'app controlla GitHub
Releases circa cinque secondi dopo l'avvio, chiede se scaricare la nuova versione e
chiede conferma prima di riavviare e installare. Se si sceglie «Più tardi»,
l'aggiornamento viene applicato alla successiva chiusura. I pacchetti `.deb` e `.rpm`
richiedono l'autorizzazione di amministratore per l'installazione dell'aggiornamento.

Il controllo usa soltanto `github.com` e non invia dati del modello né informazioni
d'uso. Se l'app è offline, il controllo fallisce in silenzio.

## Rete, privacy e licenza

- Il modello viene letto e analizzato sul computer: non viene caricato da nessuna parte.
- Non ci sono telemetria, login o cronologia remota.
- Le preferenze restano in locale nel profilo dell'app.
- L'unica richiesta di rete è il controllo aggiornamenti su GitHub Releases.

SilentViewer è distribuito con [licenza MIT](LICENSE).

---

<p align="center">
  <a href="https://silentcad.com/">SilentCAD</a> ·
  <a href="https://enthcreations.com/">ENTH Creations</a>
</p>
