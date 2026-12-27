# Migration till GPT Byggaren 1.7.1 – 0.6.1

Källa: main, commit bbe3c34ac570054f1b96683e9bf4400efa8829ea (tagg v0.6.0).
Motorn 1.7.1 är kanonisk och versionsbunden i repo; originalfilerna installerades utan alternativ paketerare.
En sammanhållen Skill och tre arbetsflöden behålls. Ingen ny start-Skill behövs eftersom Claude Plugin bara har en Skill. ID och filnamn är utan gpt-prefix.
PowerPoint-Engine, domäninstruktioner, ikonregister och exempel är oförändrade.
Claude Plugin läggs till som sjätte runtime. Projektets egna releasevalidatorer behålls och omfattar nu alla sex mål. Projektets releaseversion härleds fortsatt från taggen. Ingen tagg eller release skapas av migrationen.

- [x] Inventering och källverifiering (153 Git-blobbar).
- [x] Projektmodell och bevarat explicit resurskontrakt.
- [x] Originalmotor: självtest, integritet och säker kopieringsmigrering.
- [x] Sex runtime-mål och separat projektspecifik Engine.
- [x] Dokumentation, filhygien och CI/release-grindar uppdaterade.
- [ ] GitHub CI och verklig installation/PowerPoint-acceptans (DEV-014).

## Lokal verifiering

Originalmotorns självtest: PASS (63 originalfiler, SHA-256, installation, sex runtime-mål).
Kanonisk lint: 0 fel, 0 varningar. Projekthygien och aktuell leveransprofil: PASS.
Releasegrindens regressionstester: 12 godkända, inklusive saknat Claude Plugin och ikonparitetsfel.
Bygg och leveransvalidering för CI-versionen 0.0.0-ci och 0.6.1: åtta ZIP, SHA-256, versioner, original-Engine-självtest och byteidentiska obligatoriska arbetsflöden/ikonresurser.
Ingen verklig installation i Claude, ChatGPT eller OpenCode och ingen ny visuell PowerPoint-acceptans har genomförts.
