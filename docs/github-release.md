# GitHub CI och release

Repository: erland/gpt-it-presentation-creator.

## Migrerad kandidat 0.6.1

1. Kontrollera att CI är godkänd för exakt commit. Artefakten `release-candidate-0.6.1` innehåller åtta ZIP, kontrollsummor, leveransmanifest och separat verifieringsrapport; den är **inte** en publicerad release.
2. Granska `docs/migration-1.7.1.md` och `docs/release-tests.md`.
3. Först efter godkänd PR och kandidatverifiering: skapa taggen `v0.6.1` på den verifierade committen.
4. Använd Actions → Build release distributions → Run workflow → den **befintliga taggen**. Om releasen saknas skapar arbetsflödet ett **utkast** och laddar upp kontrollerade filer.
5. Verifiera tagg, commit, samtliga åtta ZIP, SHA256SUMS.txt, DELIVERY-MANIFEST.json och Actions-rapporten `release-candidate-verification`.
6. Utför praktiska värdtester. Behåll utkastet tills acceptansen är godkänd. Publicera stabil 0.6.1 först efter separat användaracceptans. Vid behov av en publicerad prerelease, använd en egen prerelease-tagg.

## Viktiga begränsningar

- En GitHub Actions-artefakt är inte samma sak som en publicerad Release. En versionsspecifik nedladdningslänk får inte beskrivas som tillgänglig innan den fungerar.
- `release: published` startar distributionsbygget, men publicering ersätter inte kvalitetsgrindarna. För en draft-kandidat använd manuell `workflow_dispatch`.
- Vid befintligt assetnamn laddar flödet ned den befintliga filen och kräver byteidentiskt innehåll. Identiska filer återanvänds utan överskrivning; avvikande innehåll stoppar publiceringskörningen. Saknade filer laddas upp. En delvis genomförd uppladdning kan därmed återköras säkert, men testade paket ska aldrig bytas ut under samma versionsnummer.
- Test i Microsoft PowerPoint samt verklig installation i valda värdar sker separat; vid fel dokumentera avvikelsen och skapa nästa kandidat.

Projektet använder GPT Byggaren 1.7.1:s kanoniska mallar för sex runtimepaket och separat Engine. Releaseflödet kör lint, test, projekthygien, Engine-självtest, verklig PPTX/PNG-rendering, distributionsbygge och kandidatverifiering innan uppladdning.

Senast publicerad version är `0.6.0`; `0.6.1` är föreslagen, inte publicerad.
