
# isa-legacy-tjenestespesifikasjoner
SOAP-grensesnittpakker for Team Intern Samhandling. Repoet inneholder WSDL- og XSD-filer for eldre SOAP-tjenester, og genererer Java-klasser fra dem med `cxf-codegen-plugin` (Jakarta). Hver modul publiseres som egen Maven-pakke til GitHub Packages under `no.nav.isa.tjenestespesififkasjoner`.

Moduler:
- `arbeidogaktivitet-tjenestespesifikasjon`
- `arena-oppgave-tjenestespesifikasjon`
- `arena-organisasjon-tjenestespesifikasjon`
- `arenasakvedtakservice`
- `behandlearbeidogaktivitetoppgave-v1-tjenestespesifikasjon`
- `nav-behandlesakogaktivitet-v1-tjenestespesifikasjon`
- `cons-sak-gosys-tjenestespesifikasjon`
- `ereg-organisasjon-v1`
- `nav-journalbehandling-tjenestespesifikasjon`
- `udi-personstatus-v2`

## Nyttige lenker
- [Repo](https://github.com/navikt/isa-legacy-tjenestespesifikasjoner)
- [Pakker i GitHub Packages](https://github.com/orgs/navikt/packages?repo_name=isa-legacy-tjenestespesifikasjoner)

## Lokalt oppsett

### Bygg
Krever Java 21 og Maven. Bygg alle moduler og generer klasser:

  ```
  mvn package
  ```

### Publisering
Workflowen `build-main-and-feature.yml` bygger ved push til alle brancher. Ny versjon publiseres ved å opprette en GitHub Release. `publish-artifact.yml` setter da versjonen til release-taggen og deployer pakkene.

### Bruk i en løsning
Legg til modulen som avhengighet. Versjonen er release-taggen:

  ```
  <dependency>
      <groupId>no.nav.isa.tjenestespesififkasjoner</groupId>
      <artifactId>arena-oppgave-tjenestespesifikasjon</artifactId>
      <version>RELEASE-TAG</version>
  </dependency>
  ```

## Kontakt oss
Ta kontakt med oss på Slack på [#team-intern-samhand](https://nav-it.slack.com/archives/CCVJP6666) eller les mer på [Team Intern Samhandling](https://confluence.adeo.no/spaces/TIS/pages/285652452/Team+Intern+Samhandling) på Confluence.
