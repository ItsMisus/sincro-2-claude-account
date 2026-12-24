---
name: sincronizza-con-github
description: Sincronizza da solo un progetto con GitHub tra più account Claude o computer, e fa dividere un lavoro tra due account ("lavora con l'altro account"). Usala per attivare, controllare, riparare o spegnere la sincronizzazione. Also for English requests such as "sync this project with GitHub", "set up shared work", "work with the other account", "turn off the sync".
---

# Sincronizzazione automatica con GitHub

Due funzioni. La seconda è facoltativa e richiede la prima.

1. **Sincronizzazione:** prima di ogni richiesta Claude scarica le novità da GitHub, alla fine salva e carica tutto. GitHub è il punto d'incontro: chat e memoria non passano da un account all'altro.
2. **Lavoro in due:** quando l'utente dice "lavora con l'altro account", l'altro account parte da solo nel cloud e fa la sua parte, anche se il suo computer è spento.

Rispondi nella lingua dell'utente, con parole semplici. Scrivi in quella lingua anche il file delle regole e le istruzioni dell'attività programmata, senza cambiare nomi di rami e file (`aiuto-b/`, `docs/AIUTO.md`, `docs/STATO.md`) né le parole FATTO e BLOCCATO; nelle regole metti la frase d'avvio nella sua lingua, per esempio "work with the other account". Fai tu tutto quello che puoi. All'utente chiedi solo ciò che richiede il suo accesso, un passo alla volta, con il link diretto e i testi già compilati. Nei testi qui sotto sostituisci sempre UTENTE, REPOSITORY, PREFISSO e `main` (se il ramo principale ha un altro nome): non consegnare mai segnaposto.

## Cosa serve

| | Free | Pro, Max, Ultra | Team, Enterprise |
|---|---|---|---|
| Sincronizzazione | No | Sì | Sì, se il posto include Claude Code |
| Lavoro in due | No | Sì | Sì, se un amministratore non l'ha disattivato |

- Quindi non serve per forza Pro: va bene qualsiasi piano a pagamento, e **ogni** account coinvolto deve averne uno. La sola sincronizzazione sul computer funziona anche con un account Claude Console (API).
- Ogni account consuma i propri limiti di utilizzo.
- Serve un repository su github.com, meglio privato, e git 2.23 o successivo. Su Windows serve anche Git for Windows.
- Le attività programmate, usate dal lavoro in due, sono in anteprima: Anthropic può cambiarle.

Verificato a dicembre 2026 su https://code.claude.com/docs/en/setup e https://code.claude.com/docs/en/routines. Se qualcosa non torna, ricontrolla lì.

## Attivare la sincronizzazione

Si fa in Claude Code sul computer, nella cartella del progetto. Se sei nel cloud non puoi installare niente sul computer: dillo, e fai solo "File delle regole" e "Altri account".

### 1. Controlla, senza cambiare niente

- `git --version`, `git remote -v`, `git status -sb`, `git config user.email`, regole del repository (`AGENTS.md`, `CLAUDE.md`).
- `git fetch origin` deve funzionare senza chiedere password, e il ramo principale deve essere già su GitHub. Se manca il repository, proponi di crearne uno privato.
- Il repository è pubblico? `curl -s -o /dev/null -w '%{http_code}' https://github.com/UTENTE/REPOSITORY`: 200 vuol dire pubblico. In quel caso avvisa che chiunque vedrà ogni salvataggio, anche a metà.
- Password o chiavi in file non ignorati da git: falli ignorare prima. Lo script ne riconosce alcuni, non tutti.
- PREFISSO: il nome utente GitHub in minuscolo. Non chiederlo. Se esistono già rami di lavoro con un altro prefisso, usa quello. È uguale per tutti gli account che si sincronizzano.
- Modifiche non salvate, commit non caricati o lavoro su un ramo fuori da `PREFISSO/`: annotali. Dopo l'ok, prima di installare, mettili in `PREFISSO/lavoro-in-corso` e caricali, così non finiscono nel ramo delle regole. Se un'altra chat sta lavorando nella stessa cartella, aspetta che finisca.

### 2. Chiedi un solo ok

Spiega in poche righe: da ora Claude salva e carica da solo sui rami `PREFISSO/…`, anche lavori a metà; chi ha accesso al repository li vede; il ramo principale non viene mai toccato; si spegne quando vuole. Se il repository è pubblico o ha altri collaboratori, dillo qui. Aspetta la risposta.

### 3. Installa

1. Estrai lo script da questo file, senza riscriverlo a mano. `SKILL` è il percorso di questo SKILL.md:

   ```
   mkdir -p ~/.claude
   awk '/^#!\/bin\/bash/{p=1} /^```/{if(p)exit} p' "SKILL" > ~/.claude/git-auto-sync.sh
   bash -n ~/.claude/git-auto-sync.sh && tail -1 ~/.claude/git-auto-sync.sh
   ```

   L'ultima riga deve essere `exit 0`. Se SKILL.md non è su disco, copia lo script esattamente. Se lo script esiste già ed è diverso, è una versione precedente: fanne una copia e avvisa.
2. `git config autosync.prefix PREFISSO` e `git remote set-head origin -a`. Se l'utente parla italiano, anche `git config autosync.lang it`: senza, gli avvisi sono in inglese.
3. In `.claude/settings.local.json` aggiungi questi hook. Conserva tutto quello che c'è già e controlla che il JSON sia valido. Non usare `.claude/settings.json`: lo riceverebbero anche gli altri.

   ```json
   {
     "hooks": {
       "UserPromptSubmit": [{ "hooks": [{ "type": "command", "command": "bash \"$HOME/.claude/git-auto-sync.sh\" pull", "timeout": 30 }] }],
       "Stop": [{ "hooks": [{ "type": "command", "command": "bash \"$HOME/.claude/git-auto-sync.sh\" push", "timeout": 180 }] }]
     }
   }
   ```

4. Se `git check-ignore .claude/settings.local.json` non risponde, aggiungi il file a `.git/info/exclude`.

L'installazione vale per tutti gli account Claude che usano quella cartella. Su un altro computer va ripetuta.

### 4. File delle regole

Serve agli account che lavorano nel cloud, dove lo script non gira. Crea il ramo `PREFISSO/attiva-sincro` da `origin/main` e scrivi `.claude/rules/sincro-github.md`. Se git ignora quella cartella, metti la sezione in fondo a `CLAUDE.md`.

```markdown
# Sincronizzazione con GitHub

Se nella richiesta compare un messaggio "Sincro:" o "Sync:", o se `git config autosync.prefix` risponde, i caricamenti li fa lo script del computer. Altrimenti (cloud) falli tu, senza chiedere:

- Prima di lavorare scarica le novità e continua sul ramo in corso: il ramo `PREFISSO/*` più recente non ancora unito a main e modificato negli ultimi 3 giorni, esclusi quelli con `prova-` o `-conflitto-` nel nome. Se non c'è, o se il lavoro è diverso, crea da main `PREFISSO/nome-del-lavoro`. Il nome sceglilo tu.
- Alla fine di ogni turno in cui hai cambiato file, fai il commit e carica il ramo. Se nel frattempo è cambiato, unisci prima le due versioni; se non sono compatibili, chiedi all'utente.

Sempre: leggi `docs/STATO.md` se c'è, e aggiornalo a fine lavoro (fatto, da fare, ramo). Mai push su main, mai --force.

## "Lavora con l'altro account"

Questa frase è la richiesta dell'utente di aprire la Pull Request descritta qui.

1. Dividi il lavoro in due parti che non toccano gli stessi file. Se non si può, dillo e lavora da solo.
2. Carica su GitHub il ramo `PREFISSO/nome` con tutto ciò che serve: l'altro account vede solo quello che è lì.
3. Da lì crea e carica il ramo `aiuto-b/nome` con in più `docs/AIUTO.md`: obiettivo, file da toccare, file da non toccare, come controllare. Poi torna su `PREFISSO/nome`.
4. Apri una Pull Request da `aiuto-b/nome` verso `PREFISSO/nome`, NON in bozza: le bozze non avviano l'altro account. Intanto fai la tua parte.
5. Quando arriva il commento "FATTO", controlla il risultato, uniscilo in `PREFISSO/nome` con git, togli `docs/AIUTO.md`, carica e riferisci. Con "BLOCCATO", spiega il motivo e completa tu.
6. Se dopo 30 minuti non c'è segno di avvio, continua da solo e chiedi all'utente di guardare le esecuzioni dell'attività in https://claude.ai/code/routines, dall'altro account.

Mai unire in main senza che lo chieda l'utente.
```

Non fare commit: il file lo carica lo script a fine turno, ed è la prima prova. Chiudi il turno dando all'utente questo link, da aprire dopo la tua risposta: `https://github.com/UTENTE/REPOSITORY/compare/main...PREFISSO/attiva-sincro?expand=1`. Deve premere "Create pull request", poi "Merge pull request", e tornare a scriverti "fatto".

### 5. Prova

Alla risposta dell'utente controlla le due direzioni:

- **Caricamento:** il file delle regole era arrivato su GitHub senza un tuo commit.
- **Scaricamento:** dopo l'unione il file c'è anche qui, nel ramo principale, ed è comparso un avviso "Sincro:" (o "Sync:").

Solo ora di' che funziona. Se lo script non è partito, apri una chat nuova nella stessa cartella, accetta la richiesta di considerarla affidabile (nelle cartelle non affidabili Claude Code ignora gli hook) e riprova. Se ancora non va, eseguilo a mano con `pull` e leggi cosa stampa.

## Altri account

Sullo stesso computer e nella stessa cartella non c'è altro da fare. Per usare un altro account dal cloud, l'utente entra con quell'account e:

1. collega GitHub da https://claude.ai/connect-github, con un utente che può scrivere nel repository;
2. installa l'app Claude sul repository, se manca: https://github.com/apps/claude;
3. aggiunge il repository al progetto o alla sessione.

Le regole le legge dal repository, senza incollare niente. Nel cloud è Claude a seguirle, quindi la garanzia è minore che con lo script: dillo.

## Attivare il lavoro in due

Prima di' queste due cose, senza addolcirle:

- **Regole di Anthropic.** Due persone, ognuna con il proprio account, è il caso più chiaro. Per una persona sola con due account, a dicembre 2026 non risulta né un divieto né un permesso scritto di dividere il lavoro. L'assistenza ammette fino a tre account verificati con lo stesso numero di telefono. I termini vietano però di condividere le credenziali e le regole d'uso vietano di aggirare le restrizioni dei prodotti: usare un secondo account per superare i limiti di utilizzo potrebbe rientrarci. Nel dubbio chiedere all'assistenza; se serve solo più capacità, un piano superiore è la strada sicura. Fonti: https://www.anthropic.com/legal/aup, https://www.anthropic.com/legal/consumer-terms, https://support.claude.com/en/articles/8287232-verify-your-phone-number.
- **Conviene** solo per lavori che si dividono bene. Per gli altri un account basta.

Poi l'utente fa questo una volta sola, **con l'account che aiuta**. Quell'account deve avere GitHub collegato e l'app Claude sul repository (passi 1 e 2 di "Altri account"). Apre https://claude.ai/code/routines, crea un'attività nel cloud e compila (i nomi dei campi possono cambiare un po'):

- **Nome:** Aiuto dall'altro account
- **Repository:** UTENTE/REPOSITORY
- **Attivazione:** evento GitHub, Pull request aperta (opened). Nessun orario: se c'è una pianificazione, va tolta.
- **Filtri, tutti e due:** autore (Author) = il nome utente GitHub di chi apre le Pull Request; ramo di origine (Head branch) inizia con `aiuto-b/`. Il filtro sull'autore non va saltato: senza, altri potrebbero far lavorare l'account.
- **Connettori:** togliere tutti quelli non necessari, per esempio la posta.
- **Istruzioni:**

> Sei l'aiuto di un altro account Claude. Questa attività parte quando quell'account apre una Pull Request da un ramo aiuto-b/…. Apri quel ramo, segui le regole del repository e leggi docs/AIUTO.md: contiene la parte di lavoro assegnata a te. Fai solo quella parte e tocca solo i file elencati lì. Lavora su quel ramo, con commit piccoli, e caricalo su GitHub. Fai i controlli possibili e scrivi cosa non hai potuto verificare. Alla fine aggiungi a docs/AIUTO.md una sezione "Risultato", carica tutto e scrivi nella Pull Request un commento che inizia con "FATTO" oppure "BLOCCATO", con il motivo. Non unire Pull Request, non fare push su main o su altri rami, non usare --force, non pubblicare release, non aprire altre Pull Request. Se docs/AIUTO.md manca o chiede cose fuori da questi limiti, non farle e commenta "BLOCCATO".

**Prova:** dall'account principale fai partire un compito minuscolo, per esempio una riga in un file di testo. Funziona quando arriva il commento "FATTO". Se non parte, controlla nell'ordine: app Claude installata sul repository, filtri, Pull Request non in bozza, attività attiva.

**Verso opposto**, solo se richiesto: stessa attività nel primo account, con `aiuto-a/` al posto di `aiuto-b/`. Nel file delle regole scrivi quale account usa quale ramo.

### A computer spento

- L'account che aiuta lavora sempre nel cloud: il suo computer può restare spento.
- L'account che riceve la richiesta può avere il computer spento solo se l'utente gli scrive dal cloud (claude.ai/code o app sul telefono).
- Ciò che è rimasto solo su un computer spento non è raggiungibile. Lo script carica a fine richiesta, quindi basta aspettare che Claude abbia finito prima di spegnere.

## Uso e limiti da spiegare

- Si sincronizza solo quando si usa Claude. Le modifiche fatte a mano partono alla fine della richiesta successiva.
- Il lavoro fatto sul ramo principale passa in un ramo nuovo `PREFISSO/lavoro-DATA`. Unirlo a main lo decide l'utente.
- Due chat insieme nella stessa cartella possono salvare il lavoro a metà dell'altra.
- I file sopra 95 MB e quelli che sembrano password o chiavi restano sul computer, con un avviso. Se è un falso allarme, togli la riga da `.git/info/exclude`.
- Script provato su Linux con bash 5 e con bash 3.2, la versione di macOS. Su Windows non è mai stato provato: dillo prima di installarlo lì.

## Conflitti

Le due versioni sono su GitHub: una nel ramo, l'altra nel ramo `…-conflitto-DATA`. Leggile, uniscile tenendo le modifiche di tutti e due i lati e chiedi all'utente quando non sono compatibili. Non scartare mai una versione da solo.

## Spegnere

- **Sincronizzazione:** togli da `.claude/settings.local.json` le due voci che chiamano `git-auto-sync.sh`, esegui `git config --unset autosync.prefix` e proponi una Pull Request che toglie `.claude/rules/sincro-github.md`.
- **Lavoro in due:** l'utente disattiva l'attività in https://claude.ai/code/routines, con l'account che aiuta.

## Script

```bash
#!/bin/bash
# Automatic sync between this folder and GitHub, run by Claude Code hooks.
#   git-auto-sync.sh pull   before each request: bring in what is new on GitHub
#   git-auto-sync.sh push   when Claude finishes: commit everything and upload it
# Branches are handled here, so nobody has to name them:
#   - on main (or on a branch already merged) with a clean folder, it moves to the branch in progress on GitHub;
#   - work done on main is put on a new branch, never on main.
# Only branches under the prefix are uploaded: git config autosync.prefix (for example anna/).
# Never uploads main, never forces, never drops work. Leaves out files that look like passwords or keys.
# Always exits 0, so it cannot block Claude.
# Output (English or Italian) is for Claude and the user. Works with the bash 3.2 of macOS.
mode=$1
cd "${CLAUDE_PROJECT_DIR:-.}" 2>/dev/null || exit 0
top=$(git rev-parse --show-toplevel 2>/dev/null) && cd "$top" || exit 0
gitdir=$(git rev-parse --absolute-git-dir 2>/dev/null) || exit 0
export GIT_TERMINAL_PROMPT=0 GIT_MERGE_AUTOEDIT=no
# SSH must not stop to ask for a passphrase either.
[ -n "$GIT_SSH_COMMAND$GIT_SSH$(git config core.sshCommand)" ] || export GIT_SSH_COMMAND="ssh -o BatchMode=yes -o ConnectTimeout=10"
net() { git -c http.lowSpeedLimit=1000 -c http.lowSpeedTime=15 "$@"; }

# pull: plain text reaches Claude at once. push: the hook may print only one JSON object, so messages are joined at the end.
messages=""; lock=""
# say ITALIAN ENGLISH: English, unless git config autosync.lang is "it".
if [ "$(git config autosync.lang)" = it ]; then label=Sincro; else label=Sync; fi
say() {
  [ "$label" = Sincro ] && text=$1 || text=$2
  if [ "$mode" = push ]; then messages="$messages$text "; else printf '%s: %s\n' "$label" "$text"; fi
}
finish() {
  [ -z "$messages" ] || printf '{"systemMessage":"%s: %s"}\n' "$label" "$(printf '%s' "${messages% }" | tr -d '"\\' | tr '\n\t' '  ')"
  [ -z "$lock" ] || rmdir "$lock" 2>/dev/null
}
trap finish EXIT

# Take a file out of the commit. A new file is also ignored on this computer, so it is reported only once.
leave_out() {
  if ! git diff --cached --quiet --diff-filter=A -- ":(literal)$1"; then
    exclude=$(git rev-parse --git-path info/exclude); mkdir -p "${exclude%/*}"
    printf '\n/%s\n' "$(printf '%s' "$1" | sed 's/[][*?\\]/\\&/g; s/ $/\\ /')" >> "$exclude"
  fi
  git reset -q -- ":(literal)$1"
}

# True when main already has everything in $1, also after "Squash and merge" (that check needs git 2.38).
merged() {
  git merge-base --is-ancestor "$1" "refs/remotes/origin/$main" && return 0
  [ "$(git merge-tree --write-tree "refs/remotes/origin/$main" "$1" 2>/dev/null)" = "$(git rev-parse "refs/remotes/origin/$main^{tree}")" ]
}

branch=$(git symbolic-ref --quiet --short HEAD) || exit 0
prefix=$(git config autosync.prefix); prefix=${prefix%/}
[ -n "$prefix" ] || exit 0
main=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD); main=${main#origin/}
[ -n "$main" ] || for main in master main; do git rev-parse -q --verify "refs/remotes/origin/$main" >/dev/null && break; done
for busy in MERGE_HEAD CHERRY_PICK_HEAD REVERT_HEAD rebase-merge rebase-apply index.lock; do
  [ -e "$gitdir/$busy" ] && { say "in pausa, un'altra operazione git e' in corso." \
        "paused, another git operation is in progress."; exit 0; }
done

# One sync at a time; a lock older than 10 minutes was left by a crash.
find "$gitdir/auto-sync.lock" -maxdepth 0 -mmin +10 -exec rmdir {} \; 2>/dev/null
mkdir "$gitdir/auto-sync.lock" 2>/dev/null || exit 0
lock="$gitdir/auto-sync.lock"

if [ "$mode" = push ]; then
  # Changes or commits made on main that are nowhere on GitHub.
  if [ "$branch" = "$main" ] && [ -n "$(git status --porcelain)$(git rev-list --max-count=1 HEAD --not --remotes)" ]; then
    branch="$prefix/lavoro-$(date +%Y%m%d-%H%M%S)"
    git switch -q -c "$branch" 2>/dev/null || { say "salvataggio non riuscito." "saving failed."; exit 0; }
  fi
  case "$branch" in "$prefix"/*) ;; *) exit 0 ;; esac
  if [ -n "$(git status --porcelain)" ]; then
    git add -A || { say "salvataggio non riuscito." "saving failed."; exit 0; }
    # GitHub refuses files over 100 MB, and passwords or keys must not leave this computer.
    big=""; secret=""
    while IFS= read -r -d '' f; do
      if [ -f "$f" ] && [ "$(wc -c < "$f")" -gt 95000000 ]; then leave_out "$f"; big="$big $f"; fi
    done < <(git diff --cached --name-only --diff-filter=d -z)
    while IFS= read -r -d '' f; do
      case "${f##*/}" in
        .env.example|.env.sample|.env.template) continue ;;
        .env|.env.*|*.p12|*.pfx|*.jks|*.keystore|credentials.json|id_rsa|id_ed25519) ;;
        *) git grep --cached -q -e '^-----BEGIN .*PRIVATE KEY-----' -- ":(literal)$f" || continue ;;
      esac
      leave_out "$f"; secret="$secret $f"
    done < <(git diff --cached --name-only --diff-filter=A -z)
    [ -z "$big" ] || say "file troppo grandi per GitHub, restano solo su questo computer:$big." \
        "files too big for GitHub, they stay only on this computer:$big."
    [ -z "$secret" ] || say "file che sembrano contenere password o chiavi, NON caricati:$secret." \
        "files that look like passwords or keys, NOT uploaded:$secret."
    git diff --cached --quiet || git commit -q -m "Auto-sync: work in progress" >/dev/null 2>&1 \
      || { say "salvataggio non riuscito." "saving failed."; exit 0; }
  fi
fi

net fetch -q --prune origin 2>/dev/null || { say "GitHub non raggiungibile, riprovo la prossima volta. Il lavoro resta su questo computer." \
        "GitHub can't be reached, I'll try again next time. The work stays on this computer."; exit 0; }
remote="refs/remotes/origin/$branch"

if [ "$mode" = pull ] && [ -z "$(git status --porcelain)" ]; then
  # Free to move: on main, or on a branch that was uploaded and is now merged. A branch just created stays.
  free=""
  [ "$branch" = "$main" ] && [ -z "$(git rev-list --max-count=1 HEAD --not --remotes)" ] && free=1
  case "$branch" in "$prefix"/*)
    git rev-parse -q --verify "$remote" >/dev/null || [ -n "$(git config "branch.$branch.autosync")" ] && \
      merged HEAD && free=1 ;;
  esac
  if [ -n "$free" ]; then
    # Branch in progress: the newest one not merged yet, touched in the last 3 days, tests and conflict copies left out.
    since=$(( $(date +%s) - 259200 ))
    target=$(git for-each-ref --sort=-committerdate --no-merged="refs/remotes/origin/$main" \
      --format='%(committerdate:unix) %(refname:lstrip=3)' "refs/remotes/origin/$prefix" |
      while read -r when name; do
        case "$name" in ("$prefix"/prova-*|*-conflitto-*) continue ;; esac
        merged "refs/remotes/origin/$name" && continue
        [ "$when" -ge "$since" ] && echo "$name"
        break
      done)
    [ -n "$target" ] || target=$main
    if [ "$target" != "$branch" ] && git switch -q "$target" 2>/dev/null; then
      branch=$target; remote="refs/remotes/origin/$branch"
      if [ "$branch" = "$main" ]; then say "il lavoro precedente e' gia' unito, ora e' aperto $main." \
        "the previous work is already merged, $main is now open."
      else say "aperto il ramo $branch, il lavoro in corso (forse dall'altro account). Leggi docs/STATO.md, se c'e', e continua li'. Per un lavoro diverso crea un ramo $prefix/... da $main." \
        "opened branch $branch, the work in progress (maybe from the other account). Read docs/STATO.md, if it exists, and continue there. For different work create a $prefix/... branch from $main."; fi
    fi
  fi
fi

if git rev-parse -q --verify "$remote" >/dev/null && ! git merge-base --is-ancestor "$remote" HEAD; then
  if git merge-base --is-ancestor HEAD "$remote"; then
    if git merge -q --ff-only "$remote" >/dev/null 2>&1; then
      [ "$mode" = pull ] && say "arrivate modifiche nuove da GitHub sul ramo $branch. Rileggi i file prima di cambiarli." \
        "new changes arrived from GitHub on branch $branch. Read the files again before changing them."
    else
      say "ci sono modifiche nuove su GitHub agli stessi file aperti qui: verranno unite a fine lavoro." \
        "GitHub has new changes to the same files changed here: they will be merged when the work ends."
    fi
  elif [ "$mode" = push ]; then
    if ! git merge -q -m "Auto-sync: merge $branch from GitHub" "$remote" >/dev/null 2>&1; then
      git merge --abort 2>/dev/null
      # Already saved in an earlier copy: do not make a new one at every turn.
      if [ -n "$(git for-each-ref --contains HEAD "refs/remotes/origin/$branch-conflitto-*")" ]; then
        say "CONFLITTO ancora aperto sul ramo $branch. Le due versioni sono al sicuro su GitHub. Chiedi a Claude di unirle." \
        "CONFLICT still open on branch $branch. Both versions are safe on GitHub. Ask Claude to merge them."; exit 0
      fi
      copy="$branch-conflitto-$(date +%Y%m%d-%H%M%S)"
      if net push -q origin "HEAD:refs/heads/$copy" >/dev/null 2>&1; then
        say "CONFLITTO sul ramo $branch. Nessuna versione e' persa: quella di questo computer e' su GitHub in $copy. Chiedi a Claude di unirle." \
        "CONFLICT on branch $branch. Nothing is lost: this computer's version is on GitHub in $copy. Ask Claude to merge them."
      else
        say "CONFLITTO sul ramo $branch. La versione di questo computer e' salva qui ma non su GitHub. Chiedi a Claude di unirle." \
        "CONFLICT on branch $branch. This computer's version is saved here but not on GitHub. Ask Claude to merge them."
      fi
      exit 0
    fi
  else
    say "il ramo $branch e' cambiato sia qui sia su GitHub. Prima di lavorare unisci origin/$branch, tenendo entrambe le modifiche; se non sono compatibili chiedi all'utente." \
        "branch $branch changed both here and on GitHub. Before working, merge origin/$branch and keep both sets of changes; if they are not compatible, ask the user."
  fi
fi

if [ "$mode" = push ]; then
  if [ "$(git rev-parse HEAD)" != "$(git rev-parse -q --verify "$remote")" ]; then
    net push -q origin "HEAD:refs/heads/$branch" >/dev/null 2>&1 \
      && git config "branch.$branch.autosync" uploaded || say "caricamento non riuscito, riprovo la prossima volta. Il lavoro resta su questo computer." \
        "upload failed, I'll try again next time. The work stays on this computer."
  fi
fi
exit 0
```
