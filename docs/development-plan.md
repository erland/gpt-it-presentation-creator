# Utvecklingsplan

1. **Projektgrund** – Kanonisk profil, tre Skills, status och fem validerade paket.
2. **Designsystem** – Tre stilar med färgroller, typografi, avstånd och exempelbilder.
3. **Figurbibliotek** – 20–30 generiska IT-figurer, presentationskomponenter och metaforer med licensinformation.
4. **Visualiseringsbibliotek** – Fem flexibla layouter; före–efter, lager, generationer, förmågekarta, informationsflöde.
5. **PowerPoint-motor** – Redigerbara former, text och samband; separat Engine ZIP och verkligt självtest.
6. **Visuell kvalitetskontroll** – Rendera, inspektera och korrigera; kontrollera klippning, kontrast och överlapp.
7. **Befintliga presentationer** – Bevara original; granska och skapa reviderad PPTX.
8. **Acceptanstester** – Testa fyra IT-generationer, AI-förflyttning och plattformsarkitektur; bedöm visuell kvalitet och redigerbarhet.
9. **Release** – Lint, tester, runtimekontroller, hygiene och kompletta ZIP-paket.
10. **DEV-010** – Obligatorisk Engine-preflight, versionslänk, invänta uppladdning och uttryckligt godkänd fallback. Verifiera alla fem distributioner och värdbeteende.
11. **DEV-011** – Konsolidera till en Skill med progressiv inläsning, bevara beteende och verifiera fem runtimepaket.

**DEV-008B (komplettering till steg 8):** avancerad grafisk rekonstruktion, genomförd lokalt i 0.8.1.

DEV-008C: lokalt regressionstest för komplexa kompositioner.

DEV-008D – grafisk förädling, lokalt verifierad; värdtester återstår.

DEV-008F: grafisk komposition och obligatorisk visuell acceptansgrind; värdtester och oberoende användaracceptans återstår.

DEV-008E: professionella originalikoner och native SVG. DEV-009: releasekandidat; stabil release först efter värdacceptans.

DEV-009B: GitHub CI och manuell taggbaserad release, lokalt verifierade.

12. **DEV-012A** – Tekniskt ikonbibliotek och semantiskt register; verifiera native-konvertering och distributionsparitet. DEV-012B–D följer med avveckling av egna figurer, grafiska byggblock och visuell acceptans.

**DEV-012A2** – Visuell konsolidering av 195 definitioner; dokumentera urval och ersättningar före DEV-012B.

**DEV-012B** – Avveckla de 30 egna figurerna och migrera exempel och tester till fria kompositioner. Behåll 127 professionella ikoner.

**DEV-012C** – Ingen ny katalog med sammansatta figurer: komplettera Engine med redigerbara zoner, transparenta paneler och heldragna/streckade flöden. Verifiera ny exempelarkitektur och regressionstester. **DEV-012D** – Visuell renderingsgranskning av typiska arkitekturillustrationer samt oberoende värdacceptans.

**DEV-012D – genomfört under separat granskningssteg:** fyra leverantörsneutrala referensarkitekturer i fri JSON-baserad kompositionsmodell; deterministisk PPTX-generering, tekniska regressionstester, faktiska LibreOffice/PNG-renderingar och tre dokumenterade visuella granskningsomgångar. Se `docs/visual-review-012d.md`. Full CI, oberoende visuell kontroll av CI-artefakterna och funktionell värdacceptans krävs för slutligt godkännande.

**DEV-012E – avancerad kompositionsacceptans:** tre fördjupade prov (fyra IT-generationer, verksamhetsintegrerad AI, DW → Lakehouse) med redigerbara PPTX, faktisk PNG-rendering, tre visuella granskningsomgångar, regressionskontroller och specificerade begränsningar. Se `docs/visual-review-012e.md`. **DEV-012F** avgränsas till verkliga fel i bakgrundsmedveten kontrastanalys, textpassning, förankrade samband och kompositionskvalitet. GitHub CI och värdacceptans ska verifieras separat.

**DEV-012F – riktade förbättringar:** bakgrundsmedveten kontrastgranskning med transparens och `contrast_unknown` för okända färgytor, ordmedveten uppskattning av textpassning samt `suggest_text_size` med minst 14 pt, förankrade relationslinjer med komponent-ID och automatiskt beräknade kantpunkter. Regressionstester mot DEV-012E och separat visuell/värdbaserad acceptans.

**DEV-013 – Ny releasekandidat:** bygg och integritetsverifiera `0.5.3-rc.1` i CI; kontrollera fem runtimepaket, projekt och separat Engine, gemensam versionssträng, SHA256, distributionsparitet samt faktiska referensrenderingar. Dokumentera hur en taggad draft-prerelease skapas utan att automatiskt publicera en stabil release.

**DEV-014 – Praktisk värdacceptans (planerat):** genomför installations-, Engine-preflight- och PowerPoint-tester enligt `docs/release-tests.md`; dokumentera testresultat och åtgärda identifierade fel i en ny kandidat.

**DEV-015 – Stabil release (villkorad):** först efter oberoende dokumenterad användaracceptans och godkända tekniska grindar. Ingen implicit publicering av 1.0.0.

**Migration till GPT Byggaren 1.7.1 (0.6.1):** bevara en Skill, domänbeteende och PowerPoint-Engine; lägg till Claude Plugin, uppdatera CI och releasegrindarna från fem till sex runtimes och verifiera åtta ZIP. Se `docs/migration-1.7.1.md`. DEV-014/015 kvarstår som faktisk värd- och användaracceptans.
