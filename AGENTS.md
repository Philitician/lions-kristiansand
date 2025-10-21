# AGENTS.md

Denne filen gir veiledning til AI-agenter som jobber med innhold i dette repositoryet.

> [!important] Dette er et EKSEMPEL-repo
> Dette er **ikke** en aktiv ungdomsbedrift, men et fullstendig utfylt eksempel for å vise beste praksis. "Lions Kristiansand Kreativt" er fiktivt.

## Prosjektoversikt

Dette er en kunnskapsbase for den fiktive ungdomsbedriften "Lions Kristiansand Kreativt." Den fungerer som et omfattende eksempel på hvordan elevbedrifter kan strukturere dokumentasjon, læring og prosjektledelse ved hjelp av Obsidian og Markdown.

**Formål:** Demonstrere beste praksis for UB-dokumentasjon.
**Målgruppe:** Lærere, veiledere og studenter som skal starte sin egen UB.

## Repositorystruktur og arkitektur

Repositoryet følger en nummerert mappestruktur for logisk organisering:

- `00-handbok/` - Permanent referansemateriale (håndbok, roller, beslutninger)
- `01-bedrift/` - Bedriftsinformasjon og profil
- `02-marked/` - Salg, leads og prissetting
- `03-prosjekter/` - Kundeprosjekter og leveranser
- `04-okonomi/` - Budsjett og økonomisk oppfølging
- `05-laering/` - Læringslogger og retrospektiver
- `06-moter/` - Teammøter og statusoppdateringer
- `07-research/` - Markedsanalyse og innsikter
- `08-ressurser/` - Verktøy og ressurser
- `_templates/` - Obsidian-maler for konsistent dokumentasjon

## Dokumentasjonsmønstre

### Frontmatter-standarder
Alle Markdown-filer bruker YAML frontmatter med disse vanlige feltene:
- `title:` - Sidetittel
- `summary:` - 2-3 setninger med beskrivelse
- `tags:` - Kategorietagger
- `stage:` - "idea|draft|reviewed|done"
- `owner:` - Ansvarlig teammedlem
- `date:` - Opprettelses-/oppdateringsdato

### Malsystem
Prosjektet bruker 9 Obsidian-maler i `_templates/`:
- `motenotat.md` - Teammøter
- `laeringslogg.md` - Personlige refleksjonslogger
- `prosjekt-oversikt.md` - Nye kundeprosjekter
- `kunde-intervju.md` - Kartlegging av kundebehov
- `leveranseplan.md` - Detaljert leveranseplanlegging
- `ukerapport.md` - Ukentlige statusrapporter
- `beslutning.md` - Viktige beslutninger
- `kreativ-brief.md` - Designoppdrag
- `retrospektiv.md` - Teamretrospektiver

### Lenkingkonvensjon
Bruker Obsidians `[[wikilink]]`-syntaks for interne forbindelser mellom dokumenter, som skaper en nettverket kunnskapsstruktur.

## Teamstruktur

Prosjektet følger en rollebasert organisering:
- **Daglig leder**: Ingrid - Koordinering og prioritering
- **Teknisk ansvarlig**: Ole - Kodekvalitet og deployment
- **Salg/marked**: Nora - Leads og kundeforhold
- **Designer**: Emma - Merkevare og visuell identitet
- **Økonomi**: Lars - Budsjett og fakturering

## Vanlige arbeidsflyter

### Legge til nytt innhold
1. Bruk passende mal fra `_templates/`
2. Fyll ut frontmatter-metadata
3. Opprett interne lenker med `[[side-navn]]`-syntaks
4. Link fra relevante indekssider

### Prosjektdokumentasjon
- Nye prosjekter starter med `_templates/prosjekt-oversikt.md`
- Kundemøter bruker `_templates/kunde-intervju.md`
- Spor fremgang gjennom nummererte mapper (02-marked → 03-prosjekter → 04-okonomi)

### Læringsdokumentasjon
- Ukentlig refleksjon med `_templates/laeringslogg.md`
- Teamretrospektiver med `_templates/retrospektiv.md`
- Beslutningssporing i `00-handbok/beslutningslogg.md`

## Terminologi og kontekst

Dette er et norsk prosjekt med spesifikk ungdomsbedrift-terminologi:
- **UB** = Ungdomsbedrift
- **UE** = Ungt Entreprenørskap (organisasjonen som driver UB-programmet)
- **DL** = Daglig leder
- **Lead** = Potensiell kunde
- **Depositum** = Forskuddsbetaling (vanligvis 50%)
- **SoMe** = Sosiale medier
- Se `ordliste.md` for fullstendig terminologioversikt

## Git og versjonskontroll

Repositoryet er et standard Git-repo med rent arbeidsområde. Endringer bør committes med beskrivende meldinger som indikerer hvilken seksjon/prosjekt som ble oppdatert.

## Obsidian-integrasjon

Dette prosjektet er optimalisert for Obsidian med:
- `.obsidian/`-konfigurasjon for konsistent lenkeatferd
- Malsystem for rask dokumentopprettelse
- Grafvisning for å visualisere kunnskapssammenhenger
- Asset-håndtering i `assets/`-mappe

## AI-integrasjonsnotater

Kunnskapsbasen er spesielt designet for AI-assistentintegrasjon:
- Velstrukturert metadata for kontekstforståelse
- Konsistente maler for forutsigbare dokumentformater
- Klare rolledefinisjoner og ansvarsfordeling
- Omfattende ordliste i `ordliste.md`
- Eksempler på fullførte prosjekter og prosesser

### 🤖 Agent-oppgaver når du bruker dette EKSEMPEL-repoet

✅ **Gjør:**
- Bruk dette som **referanse** når du hjelper faktiske UB-er
- Vis eksempler fra dette repoet (læringslogger, møtenotater, osv.)
- Forklar hvorfor ting er strukturert som de er
- Hjelp brukere forstå beste praksis
- Referér til lignende eksempler herfra

❌ **Ikke gjør:**
- Endre innhold i dette repoet (det er et låst eksempel)
- Behandle dette som en aktiv bedrift
- Foreslå å legge til nye prosjekter her
- Foreslå å endre bedriftsnavn eller teammedlemmer

### For faktiske UB-er

Hvis noen vil **starte sin egen** kunnskapsbase:
1. Pek dem til [ub-knowledge-base-template](https://github.com/[org]/ub-knowledge-base-template)
2. Hjelp dem **forke** template-repoet
3. Bruk **dette repoet** som referanse/inspirasjon

---

Ved arbeid med dette repositoryet:
- Forstå at dette er et **eksempel** for å vise struktur og innhold
- Bruk det som **referanse** når du hjelper faktiske ungdomsbedrifter
- Prioriter å forklare **hvorfor** ting er gjort på denne måten
- Oppretthold norsk språkkontekst og UB-terminologi i forklaringer