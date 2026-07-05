## Samenvatting: Palantir AIP’s Agentic Runtime

Deze blogpost van Palantir beschrijft de beveiligingsarchitectuur van Palantir AIP’s **Agentic Runtime**—een geïntegreerde toolchain voor het bouwen, implementeren en beheren van operationele AI-agents binnen bedrijfskritische infrastructuren.

In plaats van te vertrouwen op oppervlakkige, losstaande rollenpolissen, integreert Palantir de beveiliging direct in vijf kerncomponenten van de autonome levenscyclus van een agent:

---

## De 5 Kernbeveiligingsdimensies

### 1. Veilige en veerkrachtige toegang tot de 'Reasoning Core'

Palantir beschouwt Large Language Models (LLMs) als "commodity cognition" (gestandaardiseerde denkkracht) en biedt schaalbare toegang tot een breed scala aan commerciële en open-source modellen via regionaal verspreide modelhubs.

* **Shared Security Model:** Gebouwd op de fundering van Palantir Foundry en Rubix-infrastructuur. Dit garandeert dat firewalls, netwerkverkeer, encryptie (at rest/in transit) en kortstondige compute-omgevingen native worden beheerd.
* **Privacygaranties:** Externe modelleveranciers bewaren geen prompts of completions, en uitgewisselde gegevens worden nooit gebruikt voor modeltraining.
* **Toegangssegmentatie:** Het gebruik van standaard AI-assistentie (zoals AIP Assist) is strikt gescheiden van de diepere rechten die nodig zijn voor het bouwen en ontwikkelen van agents.

### 2. Geïsoleerde orkestratie van 'Agent Executors'

Een agent functioneert als een statusgevoelige controlelus (*stateful control loop*). Palantir beveiligt deze executielaag via **Rubix**, hun geharde Kubernetes-infrastructuur.

* **Ephemerality & Hoge Beschikbaarheid:** Nodes binnen de Rubix-omgeving hebben een maximale levensduur van 48 uur. Dit dwingt af dat elke agent-orkestratie ontworpen is om bestand te zijn tegen verstoringen, met automatische failover en retry-policies (zoals exponential backoff).
* **Complexe, gelaagde rechten:** De rechten van een agent worden dynamisch berekend op basis van de ontwikkelaar/eigenaar, de scope van de service-user én de specifieke eindgebruiker namens wie de agent op dat moment handelt. Als een agent bijvoorbeeld geografisch beperkte verkoopdata analyseert, worden de resultaten en notificaties alleen getoond aan gebruikers die al expliciet toegang hadden tot die specifieke regio.

### 3. Granulaire beleidshandhaving over alle geheugenvormen

Palantir structureert het geheugen van agents in vier categorieën via hun centrale **Ontology**-systeem:

* **Working Memory:** Prompt-informatie en actieve variabelen binnen de huidige lus.
* **Episodic Memory:** Relevante data en temporele markers over verschillende sessies heen (vaak via vector-embeddings).
* **Semantic Memory:** Een aangeleerde verzameling van categorische kennis en vaardigheden.
* **Procedural Memory:** De feitelijke code en logica die stabiele uitvoering en toolgebruik aansturen.

De Ontology berekent bij elke interactie realtime de toepasselijke restricties (zoals row- en column-level security, SSO-attributen en security markings). Dit minimaliseert de risico's op privilege-escalatie en *prompt-injection*.

### 4. Gereguleerde toegang tot en gebruik van 'Multimodal Tools'

Binnen een agentic paradigma is elk systeem of elk informatiebron met een interface een potentiële tool (data-query's, logische berekeningen of actiegerichte handelingen zoals ERP-updates).

* **Provenance-Based Security:** Gepresenteerd tijdens DevCon 4. Dit systeem lost de volledige keten van functieaanroepen (*call chain*) realtime op tijdens de runtime. Het voorkomt dat een agent data verwerkt of exporteert als de onderliggende databronnen beveiligingsmarkeringen bevatten waarvoor de agent of de gebruiker niet geautoriseerd is.
* **Egress-controle:** Strikte netwerkgrenzen en uitgaande regels bepalen welke externe API-endpoints of webhooks mogen worden aangeroepen.

### 5. Realtime observatie en post-hoc auditing

Omdat AI-agents non-deterministisch zijn, hanteert AIP een geïntegreerde benadering voor telemetrie: van "data tot beslissing".

* **Granulaire Tracing:** Binnen een distributed trace kunnen ontwikkelaars individuele LLM-vragen, transformaties en functieaanroepen controleren. Elke query kan worden gekoppeld aan de exacte historische versie van de databron én de specifieke semantische codeversie van de tool op het moment van uitvoering.
* **Beveiligde Logbestanden:** Toegang tot de gegenereerde telemetrie- en logbestanden wordt beheerd door dezelfde actieve security markings die de productiedata beschermen. Beheerders kunnen logs veilig realtime streamen naar interne analyse-applicaties (zoals Quiver en Contour) of externe SIEM-systemen.

---

> **Volgende onderwerpen in deze reeks:** Toekomstige blogposts over de Agentic Runtime zullen dieper ingaan op het bouwen van AI Evaluation suites (Evals), resource management, release management, fouttolerantie en kennisbeheer.
