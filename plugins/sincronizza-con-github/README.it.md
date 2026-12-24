# Sincronizza con GitHub

[English](README.md)

Una skill per Claude che tiene sincronizzato un progetto tra più account Claude o computer, passando da GitHub. Può anche far dividere un lavoro tra due account: dici "lavora con l'altro account" e l'altro parte da solo nel cloud, anche se il suo computer è spento.

## Cosa serve

- **Un piano a pagamento su ogni account:** Pro, Max, Ultra, Team o Enterprise (Team ed Enterprise con Claude Code incluso). Con il piano Free non funziona.
- Un repository su github.com per il tuo progetto, meglio privato.
- git sul computer. Su Windows serve anche [Git for Windows](https://git-scm.com/downloads/win). La skill non è ancora stata provata su Windows.

## Installarla

**App o sito di Claude:** apri [Customize](https://claude.ai/customize) > Plugins > Add > Add marketplace > Add from a repository e scrivi:

```
ItsMisus/sincro-2-claude-account
```

Poi aggiungi il plugin dalla scheda Discover.

**Claude Code nel terminale:**

```
claude plugin marketplace add ItsMisus/sincro-2-claude-account
claude plugin install sincronizza-con-github@sincronizza-con-github
```

## Usarla

1. Apri la cartella del tuo progetto in Claude Code (app desktop o terminale) e scrivi: **"Sincronizza questo progetto con GitHub"**.
2. Rispondi ok quando Claude spiega cosa farà.
3. Apri il link che ti dà, unisci la Pull Request e scrivi "fatto". Da lì in poi è automatico.

Per un account che lavora nel cloud: [collega GitHub](https://claude.ai/connect-github), installa l'[app Claude](https://github.com/apps/claude) sul repository del progetto e aggiungi il repository al progetto in Claude.

### Far lavorare due account insieme (facoltativo)

1. Scrivi a Claude: **"Attiva il lavoro in due"**. Ti dà i testi pronti per creare un'attività programmata nell'altro account. Si fa una volta sola.
2. Poi basta aggiungere a una richiesta: **"lavora con l'altro account"**.

## Da sapere

- Claude salva e carica da solo, anche lavori a metà, su rami con il tuo nome. Il ramo principale non viene mai toccato.
- I file che sembrano password o chiavi restano sul computer, ma il riconoscimento non è completo: controlla il tuo `.gitignore`.
- Ogni account consuma i propri limiti di utilizzo.
- Le regole di Anthropic non dicono in modo esplicito se una persona può dividere il lavoro tra due suoi account, e [vietano di aggirare le restrizioni dei prodotti](https://www.anthropic.com/legal/aup). Nel dubbio chiedi all'assistenza.
- Le attività programmate sono in anteprima e possono cambiare.
- La skill risponde nella tua lingua. Gli avvisi automatici sono in italiano o in inglese.
- Per spegnerla scrivi: "Spegni la sincronizzazione".

Progetto indipendente, non fatto né approvato da Anthropic.

## Licenza

[MIT](LICENSE): puoi usarla, modificarla e condividerla liberamente, citando l'autore.
