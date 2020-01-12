Nel primo evento abbiamo introdotto il mondo dei containers e Docker.
Il secondo evento sarà invece una sessione pratica nella quale lavoreremo con i container, costruiremo le nostre prime immagini e i nostri ambienti costituiti da più containers in relazione tra loro.
Infine, utilizzeremo quanto imparato per configurare ambienti di sviluppo basati su container.

Il materiale della sessione è pubblicato su GitHub e lo trovate al seguente indirizzo [https://github.com/francescoilario/MasteringDocker](https://github.com/francescoilario/MasteringDocker).
Chiunque volesse fare richieste o contribuire prima dell'evento può utilizzare rispettivamente i meccanismi delle Issues e delle Pull Request.

Lo stesso materiale è anche pubblicato attraverso il servizio GitHub Pages all'indirizzo [https://francescoilario.github.io/MasteringDocker](https://francescoilario.github.io/MasteringDocker).

Essendo una sessione pratica si consiglia di venire muniti di computer e di installare i tools descritti di seguito:

- [Docker Engine](https://docs.docker.com/install/)/[Docker Desktop](https://www.docker.com/products/docker-desktop).
- Git/[Git for Windows](https://gitforwindows.org/)
- [Visual Studio Code](https://code.visualstudio.com/) e l'estensione [Remote - Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).


Si consiglia inoltre, dopo aver installato Docker, di utilizzare i comandi seguenti per scaricare le immagini che verranno utilizzate durante la sessione

```
docker pull golang:1.13
docker pull mcr.microsoft.com/dotnet/core/aspnet:3.1
docker pull mcr.microsoft.com/dotnet/core/sdk:3.1
docker pull mongo
docker pull mongo-express
docker pull bash
```

