# Latentti Copilots - Käyttöohje

**Versio:** 1.0
**Päivitetty:** Joulukuu 2025
**Tekijä:** Ari Hietamäki / Latentti.fi

---

## ⚠️ TÄRKEÄ RAJOITUS - Lue ensin!

**Nämä Copilot-agentit ovat TIIVISTETTYJÄ VERSIOITA johtuen Microsoft Copilotin rajoituksista (9.12.2025).**

| Alusta | Instructions-raja | Agenttien koko |
|--------|------------------:|---------------:|
| **Gemini Gems** | Ei käytännön rajaa | 9 000 - 13 500 merkkiä |
| **ChatGPT GPTs** | 256 000 merkkiä | 9 000 - 14 000 merkkiä |
| **Microsoft Copilot** | **8 000 merkkiä** | **4 100 - 4 700 merkkiä** |

### Mitä tämä tarkoittaa käytännössä?

**Copilot-agentit ovat "vajaampia"** verrattuna Gems/GPT-versioihin:

- **~55-66% vähemmän ohjeistusta** - Viitekehykset ja metodologiat on tiivistetty
- **Vähemmän kontekstia** - Agentti ei tunne kaikkia viitekehyksiä yhtä syvällisesti
- **Suppeammat esimerkit** - Vähemmän ohjaavia esimerkkejä

### Suositus

Jos mahdollista, käytä **Gemini Gems** tai **ChatGPT GPTs** -versioita täyden toiminnallisuuden saamiseksi. Copilot-versiot soveltuvat parhaiten, kun:

- Microsoft 365 -integraatio (SharePoint, Teams) on välttämätön
- Organisaatiossa on jo Copilot-lisenssi käytössä
- Hyväksyt rajoitetumman ohjeistuksen

---

## Mikä on Copilot Agent?

Copilot Agent on Microsoft 365 Copilotin räätälöity AI-assistentti, jolla on:
- Oma rooli ja asiantuntemus (esim. strategiakonsultti, talousanalyytikko)
- Valmiit viitekehykset ja metodit
- Johdonmukainen tyyli kaikissa keskusteluissa
- **Erikoisominaisuudet:** M365-integraatio, 1400+ connectoria, Code Interpreter

**Hyöty:** Saat asiantuntija-avun, joka integroituu suoraan Microsoft 365 -ympäristöösi (SharePoint, Teams, OneDrive, Outlook).

---

## Copilotin erikoisominaisuudet

### 1. Microsoft 365 -integraatio (Natiiivi)

Copilot Agentit integroituvat saumattomasti M365-ympäristöön:

| Palvelu | Käyttötarkoitus |
|---------|-----------------|
| **SharePoint** | Dokumenttien ja sivustojen käyttö tietolähteenä |
| **OneDrive** | Henkilökohtaiset tiedostot |
| **Teams** | Chat-historiat, kokousmuistiot |
| **Outlook** | Sähköpostit ja kalenterit |
| **Word/Excel/PowerPoint** | Suora integraatio Office-sovelluksiin |

### 2. Knowledge Sources (Tietolähteet)

Voit määrittää agentille seuraavat tietolähteet:
- **SharePoint-sivustot** - Max 20 sivustoa/kansiota/tiedostoa
- **OneDrive-tiedostot** - Henkilökohtaiset dokumentit
- **Teams-chatit** - Max 5 chat-URL:ää
- **Web-sivut** - Max 4 julkista URL-osoitetta
- **Ladatut tiedostot** - Suoraan laitteelta

### 3. Code Interpreter

Copilot voi suorittaa Python-koodia:
- Monimutkaiset laskutoimitukset
- Data-analyysi
- Kaavioiden ja visualisointien luonti
- Excel-tiedostojen käsittely

### 4. Image Generator

Sisäänrakennettu DALL-E kuvanluonti:
- Kampanjakuvat
- Visualisoinnit
- Esityskuvat

### 5. Connectorit (1400+)

Copilot Studio tarjoaa yli 1400 valmista connectoria:
- **CRM:** Salesforce, Dynamics 365, HubSpot
- **ERP:** SAP, Oracle, NetSuite
- **Projektinhallinta:** Jira, Asana, Monday.com
- **Talous:** QuickBooks, Xero
- **Ja paljon muuta**

### 6. Mallit

Käytettävissä olevat AI-mallit:
- **GPT-4.1** - Oletus (lokakuu 2025+)
- **GPT-5 / GPT-5.1** - Uusimmat
- **Anthropic Claude** - Vaihtoehtoinen
- **Azure AI Foundry** - 11,000+ mallia

---

## Copilot Agents vs. GPTs vs. Gems - Vertailu

| Ominaisuus | Copilot Agent | ChatGPT GPT | Gemini Gem |
|------------|:-------------:|:-----------:|:----------:|
| **Code Execution** | ✅ Python | ✅ Python | ✅ Python |
| **Image Generation** | ✅ DALL-E | ✅ DALL-E | ❌ |
| **Web Search** | ✅ Bing | ✅ | ✅ |
| **Deep Research** | ❌ | ❌ | ✅ |
| **M365 Integraatio** | ✅✅✅ Natiivi | ⚠️ Actions | ❌ |
| **SharePoint** | ✅ Natiivi | ⚠️ | ❌ |
| **Teams** | ✅ Natiivi | ❌ | ❌ |
| **YouTube** | ❌ | ⚠️ | ✅ |
| **Google Workspace** | ❌ | ⚠️ Actions | ✅ Natiivi |
| **Connektorit** | 1400+ | Actions | Extensions |
| **Multi-agent** | ✅ | ❌ | ❌ |
| **Enterprise governance** | ✅ | ⚠️ | ❌ |

### Milloin valita Copilot Agent?

**Valitse Copilot Agent kun:**
- Organisaatiosi käyttää Microsoft 365:tä
- Tarvitset SharePoint/Teams/OneDrive-integraatiota
- Haluat enterprise-tason hallintaa ja tietoturvaa
- Tarvitset integraatioita muihin yrityssovelluksiin (1400+ connectoria)
- Käytätte jo Microsoft 365 Copilot -lisenssiä

---

## Suositellut ominaisuudet per Agent

| Agent | SharePoint | Teams | Code Interpreter | Image Gen | Web Search |
|-------|:----------:|:-----:|:----------------:|:---------:|:----------:|
| **Business Strategy** | **KRIITTINEN** | Suositeltu | Suositeltu | - | **KRIITTINEN** |
| **Financial Analyst** | **KRIITTINEN** | - | **KRIITTINEN** | - | Suositeltu |
| **Marketing Strategist** | Suositeltu | Suositeltu | Suositeltu | **KRIITTINEN** | **KRIITTINEN** |

### Miksi nämä valinnat?

**Business Strategy Consultant:**
- SharePoint KRIITTINEN → Strategiadokumentit, raportit, analyysit
- Web Search KRIITTINEN → Kilpailija- ja markkinatutkimus
- Code Interpreter → TAM/SAM/SOM-laskelmat, visualisoinnit

**Financial Analyst:**
- SharePoint KRIITTINEN → Tilinpäätökset, budjetit, Excel-tiedostot
- Code Interpreter KRIITTINEN → Talousmallit, DCF, laskelmat
- Web Search → Markkinadata, benchmarkit

**Marketing Strategist:**
- Image Generator KRIITTINEN → Kampanjakuvat, some-materiaalit
- Web Search KRIITTINEN → Trendit, kilpailijat
- Teams → Kampanjakeskustelut, asiakaspalautteet

---

## Agentin luominen (Agent Builder)

### Vaihtoehto A: Microsoft 365 Copilot (Yksinkertainen)

#### Vaihe 1: Avaa Microsoft 365 Copilot
1. Avaa **Microsoft 365 Copilot** -sovellus (copilot.microsoft.com tai M365-sovellus)
2. Kirjaudu organisaatiosi tunnuksilla

#### Vaihe 2: Luo Agent
1. Klikkaa vasemmasta sivupalkista **Agents**
2. Klikkaa **Create Agent** tai **+ Luo agentti**
3. Valitse **Start from scratch** tai käytä pohjaa

#### Vaihe 3: Määritä Agent (Describe-välilehti)
1. **Name:** Anna agentille nimi (esim. "Business Strategy Consultant")
2. **Description:** Kirjoita lyhyt kuvaus
3. **Instructions:** Kopioi ohjeet (max 8000 merkkiä)
   - Etsi tiedostosta osio **"Agent Instructions"**
   - Kopioi kaikki ``` merkkien välissä oleva teksti

#### Vaihe 4: Lisää Knowledge Sources
1. Siirry **Knowledge**-osioon
2. Klikkaa **+ Add knowledge**
3. Valitse lähteet:
   - **SharePoint sites** - Valitse relevantit sivustot
   - **Files** - Lataa tai valitse tiedostoja
   - **Web pages** - Lisää max 4 URL:ää

#### Vaihe 5: Aktivoi Capabilities
1. Siirry **Capabilities**-osioon
2. Aktivoi tarvittavat:
   - ✅ **Code interpreter** - Laskelmat ja visualisoinnit
   - ✅ **Image generator** - Kuvien luonti (jos tarvitaan)
   - ✅ **Web search** - Bing-haku

#### Vaihe 6: Testaa ja Julkaise
1. Testaa agentia **Test**-paneelissa
2. Kun toimii, klikkaa **Publish**
3. Valitse jakamisasetus:
   - **Just me** - Vain sinulle
   - **Specific people** - Valituille henkilöille
   - **Everyone in org** - Koko organisaatiolle

---

### Vaihtoehto B: Copilot Studio (Edistynyt)

#### Vaihe 1: Avaa Copilot Studio
1. Mene osoitteeseen **copilotstudio.microsoft.com**
2. Kirjaudu organisaatiosi tunnuksilla

#### Vaihe 2: Luo uusi Agent
1. Klikkaa **+ Create**
2. Valitse **New agent**
3. Anna nimi ja kuvaus

#### Vaihe 3: Määritä Instructions
1. Siirry **Overview** → **Instructions**
2. Kopioi ohjeet tiedostosta
3. Max 8000 merkkiä

#### Vaihe 4: Lisää Knowledge
1. Siirry **Knowledge**-välilehdelle
2. Klikkaa **+ Add knowledge**
3. Valitse:
   - **SharePoint** - Sivustot ja dokumenttikirjastot
   - **Public websites** - Max 4 URL:ää
   - **Files** - Ladatut tiedostot
   - **Dataverse** - Dynamics 365 -data

#### Vaihe 5: Lisää Actions (Valinnainen)
1. Siirry **Actions**-välilehdelle
2. Lisää connektoreita tarpeen mukaan:
   - Power Automate -flowt
   - Custom API:t
   - Valmiit connektorit (1400+)

#### Vaihe 6: Julkaise
1. Testaa **Test**-paneelissa
2. Klikkaa **Publish**
3. Valitse kanavat:
   - Microsoft 365 Copilot
   - Teams
   - SharePoint
   - Web

---

## Agentin käyttäminen

### Microsoft 365 Copilotissa
1. Avaa **Microsoft 365 Copilot**
2. Klikkaa **Agents** vasemmasta sivupalkista
3. Valitse haluamasi agentti
4. Aloita keskustelu

### Teamsissa
1. Avaa **Microsoft Teams**
2. Etsi agentti hausta tai lisää se chattiin
3. Aloita keskustelu

### SharePointissa
1. Avaa SharePoint-sivusto, johon agentti on julkaistu
2. Agentti näkyy sivuston oikeassa reunassa
3. Aloita keskustelu

---

## Esimerkkejä keskustelun aloituksesta

**Business Strategy Consultant:**
- "Analyze the competitive landscape for [toimiala] using our strategy documents in SharePoint"
- "Help me develop a market entry strategy based on [SharePoint-dokumentti]"
- "Conduct a SWOT analysis using data from our recent reports"

**Financial Analyst:**
- "Create a 3-year financial projection based on [Excel-tiedosto SharePointissa]"
- "Analyze the unit economics using our sales data"
- "Calculate the valuation using our financial statements"

**Marketing Strategist:**
- "Develop a go-to-market strategy based on our brand guidelines"
- "Create campaign images for [tuote]"
- "Analyze our marketing performance from Teams-keskustelut"

---

## Vinkkejä tehokkaaseen käyttöön

| Vinkki | Esimerkki |
|--------|-----------|
| **Viittaa SharePoint-dokumentteihin** | "Based on our strategy document in SharePoint..." |
| **Käytä organisaation dataa** | "Using our sales data from last quarter..." |
| **Pyydä visualisointeja** | "Create a chart showing..." |
| **Pyydä kuvia** | "Generate an image for..." |

---

## Saatavilla olevat Agentit

| Agent | Tiedosto | Käyttötarkoitus |
|-------|----------|-----------------|
| **Business Strategy Consultant** | `Business-Strategy-Consultant-Copilot.md` | Strateginen suunnittelu, kilpailija-analyysi, SWOT |
| **Financial Analyst** | `Financial-Analyst-Copilot.md` | Talousennusteet, arvonmääritys, unit economics |
| **Marketing Strategist** | `Marketing-Strategist-Copilot.md` | Go-to-market, brand positioning, kampanjakuvat |

---

## Usein kysytyt kysymykset

### Tarvitsenko erillisen lisenssin?
Microsoft 365 Copilot -lisenssi sisältää Agent Builderin. Copilot Studio vaatii erillisen lisenssin tai pay-as-you-go -laskutuksen.

### Voiko agentteja jakaa organisaation ulkopuolelle?
Oletuksena agentit ovat vain organisaation sisäiseen käyttöön. Ulkoinen jakaminen vaatii erillisiä asetuksia.

### Miten agentti pääsee käsiksi SharePoint-dokumentteihini?
Agentti käyttää käyttäjän oikeuksia - se näkee vain ne dokumentit, joihin käyttäjällä on pääsy.

### Mikä ero on Agent Builderilla ja Copilot Studiolla?
- **Agent Builder:** Yksinkertainen, M365 Copilotin sisällä, peruskäyttöön
- **Copilot Studio:** Edistynyt, enemmän ominaisuuksia, custom actions, multi-agent

### Voinko käyttää samoja ohjeita kuin GPT:ssä tai Geminissä?
Kyllä! Ohjeiden sisältö on yhteensopiva. Muista vain 8000 merkin raja Copilotissa.

---

## Ongelmanratkaisu

| Ongelma | Ratkaisu |
|---------|----------|
| Agentti ei näe SharePoint-dokumentteja | Varmista, että dokumentit on lisätty Knowledge-lähteisiin |
| Agentti ei vastaa odotetulla tavalla | Tarkenna ohjeita tai pyydä eksplisiittisesti tiettyä viitekehystä |
| Code Interpreter ei toimi | Varmista, että se on aktivoitu Capabilities-osiossa |
| Ei pääsyä Agent Builderiin | Tarkista, että sinulla on Copilot-lisenssi |

---

## Resurssit

- [Microsoft Copilot Studio](https://copilotstudio.microsoft.com)
- [Build Agents with M365 Copilot](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/copilot-studio-lite-build)
- [Write Agent Instructions](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-instructions)
- [Knowledge Sources](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/copilot-studio-lite-knowledge)

---

*Latentti.fi - AI-avusteinen liiketoiminnan kehittäminen*
