# Come collaborare a Ilardi Files

Grazie per voler dare una mano! Ecco come fare.

## Aggiungere uno sfondo alla collezione

1. Fai un **Fork** della repo (tasto in alto a destra su GitHub).
2. Nella tua copia, carica la foto nella cartella `images/` con il numero successivo all'ultimo (es. `26.jpg`).
   - Formato **JPG**
   - Meglio se **verticale** (formato telefono, 9:16)
   - Non più di **3 MB**
3. In `index.html` aumenta di 1 il numero in `const COLLECTION_SIZE = ...`.
4. Apri una **Pull Request** spiegando cosa hai aggiunto.

Dal telefono puoi fare tutto anche dal sito di GitHub: *Add file → Upload files*.

## Proporre idee o segnalare problemi

Apri una [Issue](https://github.com/pietroilardi18-dev/ilardi-files/issues/new/choose) e scegli il modello giusto:
- **Problema**: qualcosa non funziona
- **Idea**: una funzione nuova
- **Nuovo sfondo**: proponi una foto senza toccare il codice

## Modificare il codice

1. Fai un Fork e crea un branch: `git checkout -b nome-modifica`
2. Prova l'app in locale: `python3 -m http.server 8000` → http://localhost:8000
3. Controlla che funzioni su schermo da telefono (nel browser: strumenti sviluppatore → vista mobile)
4. Fai commit e apri una Pull Request

Tutta l'app è in `index.html`: niente librerie da installare.

## Regole

- Niente contenuti espliciti o offensivi.
- Carica foto di altre persone solo se sono d'accordo.
- Sii gentile nelle discussioni.
