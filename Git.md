Git er desentralisert, og det er meningen at alle har sin egen kopi av repo-et. Selv om det er desentralisert så er det best å ha én sentral server som alle andre "bidrar" til ved å lage pull-requests mot serveren. Tenk på det som at det er ett sentralt sandslott som vi alle bygger sammen, men isteden for at alle "klasser" på slottet helt ukontrollert så lager alle små lokale "sand-tårn" som blir review-et av de andre før det blir plassert på slottet.

## Terminologi

- Git: Et versjonskontroll-system/program.
- Repo(sitory): En samling kode (som regel et prosjekt) under versjonskontroll.
- GitHub: En nettside som hoster repos.
- Remote: Et eksternt repo. Det motsatte av lokal.
- Pull: Dra kode "ned" fra remote.
- Push: Dytte kode "opp" til remote.
- Clone: Lage en lokal kopi fra et (som regel remote) repo.
- Origin: Det vanligste navnet på en ekstern hoved/sentral remote, f.eks. GitHub. Det er der alle henter koden fra, og dit alle pusher koden til.
- Branch: En kopi av kodebasen med isolerte endringer, med utgangspunkt i master. Utvikling med branches kan visualiseres som en elv som splittes og slås sammen igjen.
- Master: Hoved-branchen. origin/master er "fasiten", mens lokale kopier av master er ganske overflødig i vårt tilfelle.
- Merge: Flette sammen to branches til én.

"Pull the code from origin" -> Hent ned de siste endringene fra GitHub, f.eks.

## Clone the repo

### GitHub Desktop

1. "Clone a repository from the internet..." -> Login
1. Select -> Set destination -> Clone

GitHub krever app access her, og har ikke automatisk tilgang til inf112-v20, som er merkelig. Jeg har ikke prøve å trykke "request" access.

### IntelliJ IDEA

#### In the splash-screen

1. Configure -> Plugins, enable the following:
   - Maven
   - GitHub
1. "Get from Version Control" -> GitHub -> Login
1. Select `inf112-v20/weirdsixters`, set directory and click "Clone"

### Terminal

I hovedsak bare `git clone <url>`, men man må først sette opp autentisering. Let me know if u want to. -zargot

## Create an issue

Når man oppretter et issue i GitHub får det automatisk et unikt nummer som identifiserer den.

## Create branch

Når man har et konkret issue å skrive kode for kan man lage en branch ut ifra det.
Det er en fordel å opprette branches direkte fra GitHub-nettsiden for å forsikre seg om at den brancher ut ifra de siste endringene i kodebasen.

[Slik oppretter man en branch i GitHub](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-and-deleting-branches-within-your-repository#creating-a-branch)

### Branch naming

Navnet til branchen burde ha dette formatet:

`<author>/<issue_id>-<description>` => `zargot/123-fix-the-sink`
   
Mange git-klienter lager automatisk en mappe-struktur ut av slashes, slik:
```
zargot
|- 123-fix-the-sink
|- 124-what

tom
|- 125-uhm
|- 126-right
```

Issue id-en er bra å ha med fordi det gjør det lettere å identifisere hvilken issue branchen hører til.

## Commit code

## Push and create pull request