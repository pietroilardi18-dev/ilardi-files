# PIETRO ILARDI DIO

# Ilardi Files

Web app per telefono per scegliere e salvare sfondi dalla collezione Ilardi.

👉 **Apri l'app:** https://pietroilardi18-dev.github.io/ilardi-files

## Cosa fa

- Galleria con la **Collezione Ilardi** (cartella `images/`)
- **Aggiungi dal telefono**: carica le tue foto, che restano salvate sul tuo telefono
- Anteprima a schermo intero con simulazione del **blocco schermo**
- **Salva sfondo**: apre il menu di condivisione del telefono per salvare l'immagine

## Come impostare lo sfondo

- **iPhone**: Salva sfondo → Salva immagine → apri Foto → condividi → Usa come sfondo
- **Android**: Salva sfondo → apri la Galleria → ⋮ → Imposta come sfondo

## Installarla come app

Apri il link dal telefono:
- **iPhone (Safari)**: tasto condividi → *Aggiungi alla schermata Home*
- **Android (Chrome)**: ⋮ → *Aggiungi a schermata Home*

## Struttura del progetto

```
index.html      → tutta l'app (HTML, CSS e JavaScript in un unico file)
images/         → le foto della collezione (01.jpg, 02.jpg, …)
manifest.json   → nome e icone per installarla sul telefono
icon-*.png      → icone dell'app
```

Non serve installare niente: è una pagina statica.

## Provarla sul computer

```bash
git clone https://github.com/pietroilardi18-dev/ilardi-files.git
cd ilardi-files
python3 -m http.server 8000
```

Poi apri http://localhost:8000 nel browser.

## Collaborare

Chiunque può contribuire: nuove foto, idee o correzioni. Leggi **[CONTRIBUTING.md](CONTRIBUTING.md)** per sapere come fare.

- 💡 Hai un'idea o hai trovato un problema? Apri una [Issue](https://github.com/pietroilardi18-dev/ilardi-files/issues/new/choose)
- 🖼️ Vuoi aggiungere uno sfondo? Segui la guida in CONTRIBUTING.md e apri una Pull Request
