---
title: Hvordan bidra
summary: De to viktigste arbeidsflytene - legg til en side og oppdater en side.
stage: reviewed
tags: ["contributing"]
nav: true
aliases: ["Hvordan bidra"]
---

**Legg til en side**

1. I Obsidian, opprett et notat ved hjelp av en mal (se `vault/ub-knowledge-base/_templates/`).
2. Fyll ut frontmatter-informasjonen øverst (tittel, sammendrag, tagger).
3. Lenk til den fra en eksisterende side (f.eks. `[[Welcome]]` eller `index.md`).
4. Commit & push med GitHub Desktop.

**Oppdater en side**

- Rediger i Obsidian → Commit → Push.

**Filplasseringer**

- Notater: `vault/ub-knowledge-base/…`
- Bilder/vedlegg: `vault/assets/…`

**Frontmatter**

```yaml
---
title: "Tittel på én linje"
tags: ["emne"]
stage: "idea|draft|reviewed|done"
summary: "2–3 setninger—hva dette er og hvorfor det er viktig."
---
```
