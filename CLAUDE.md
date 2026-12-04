# Landing ABCONSULEX · consulenza.abconsulex.it

Pagina di presentazione dello studio ABCONSULEX (Avv. Luigi Ghigo Ammirati). Sito statico:
HTML e CSS puri, nessun framework, nessun passaggio di build. Pubblicata su Vercel, che la
ripubblica da sola a ogni modifica salvata nel ramo `main` di questo repository.

Ci lavorano in due: Ghigo, proprietario, ed Elisa Giuli, che l'ha costruita. Chiunque dei due apra
questa cartella con Claude segue le regole qui sotto.

## Com'è fatta

- `index.html` è la landing, con stili e testi dentro il file.
- `privacy.html`, `cookie.html`, `note-legali.html`, `condizioni.html` sono le pagine legali.
- `fonts/` contiene i due font (Big Shoulders Display, Inter), caricati da `fonts.css`.
- `ghigo-ritratto.webp` e `ghigo-ritratto-640.webp` sono il ritratto (grande e per telefono);
  `ghigo-avatar.webp` è la foto della versione precedente, oggi non usata.
- `vercel.json` toglie `.html` dagli indirizzi (`/privacy` e non `/privacy.html`) e impedisce
  che questo file diventi una pagina pubblica.

La landing vende una cosa sola, la **Consulenza Legale** a pagamento: ogni bottone porta a
`https://calendly.com/abconsulex-info/30min`, dove si sceglie data e ora e si paga nella conferma.
La call conoscitiva gratuita non è più sulla pagina (decisione di Ghigo, novembre 2026): il
questionario `https://tally.so/r/VLBL0l` resta attivo, ma Ghigo lo manda a mano a chi vuole lui.
Non va rimesso sulla pagina se non lo chiede.

La sezione "Per fortuna è arrivato prima" (`<section id="caso" hidden>`) è **nascosta**: contiene
ancora un testo segnaposto (classe `da-fare`). Quando Ghigo racconta il caso vero dello studio
(anonimizzato, nomi di fantasia: la situazione, cosa è stato fatto, cosa sarebbe successo se fosse
arrivato dopo), si sostituisce il paragrafo `da-fare` con il testo, si toglie `hidden` e si
controlla l'anteprima. Mai togliere `hidden` lasciando dentro il segnaposto.

## Regole

1. **Le pagine legali sono testi dell'avvocato.** Si cambiano solo se Ghigo lo chiede in modo
   esplicito, e parola per parola: niente riscritture, niente "migliorie".
2. **Niente risorse esterne che ricevono l'indirizzo IP del visitatore**: niente Google Fonts da
   `fonts.googleapis.com`, niente script di analisi, pixel (Meta, TikTok), mappe o video
   incorporati. Oggi la pagina non usa cookie e la Cookie Policy lo dichiara. Se un giorno serve
   uno di questi strumenti, prima si aggiorna la Cookie Policy e si valuta il banner di consenso,
   e lo si dice a Ghigo prima di pubblicare.
3. **Nomi e prezzi coerenti ovunque.** Il nome di un servizio sulla landing deve essere identico
   a quello dell'evento su Calendly, e lo stesso vale per il prezzo. Se cambia in un posto,
   si controllano gli altri.
4. **Prima di pubblicare si guarda la pagina**, anche da telefono (larghezza 390 px): un testo
   più lungo può rompere una card.
5. **Il dominio `abconsulex.it` senza `consulenza.` è il sito dello studio**, ospitato su Aruba.
   Non si tocca: questa landing vive solo sul sottodominio.
6. Ogni modifica si salva con un messaggio chiaro su cosa è cambiato, così si può sempre tornare
   indietro.
