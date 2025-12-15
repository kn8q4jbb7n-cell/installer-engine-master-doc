# Master Documentation Installer Engine

V1.6

## Contents {#contents}

[Contents	2](#contents)

[Data Model	6](#data-model)

[Backend model	6](#backend-model)

[Configuration layer (global, singleton-based)	6](#configuration-layer-\(global,-singleton-based\))

[Client & project domain	7](#client-&-project-domain)

[Quote lifecycle	7](#quote-lifecycle)

[Invoice lifecycle	7](#invoice-lifecycle)

[Document rendering	8](#document-rendering)

[Execution pattern	8](#execution-pattern)

[Frontend — Client-Facing Pages	9](#frontend-—-client-facing-pages)

[Frontend Dashboard — Admin-Facing Pages	9](#frontend-dashboard-—-admin-facing-pages)

[Core Client / Admin Workflow	10](#core-client-/-admin-workflow)

[1\. Visitor → Lead	10](#1.-visitor-→-lead)

[2\. Lead → Client	10](#2.-lead-→-client)

[3\. Lead → Project	11](#3.-lead-→-project)

[4\. Admin reviews the Project	11](#4.-admin-reviews-the-project)

[5\. Admin generates a Draft Quote	11](#5.-admin-generates-a-draft-quote)

[6\. Admin edits the Quote	12](#6.-admin-edits-the-quote)

[7\. Admin sends the Quote to the Client	12](#7.-admin-sends-the-quote-to-the-client)

[8\. Client views the Quote	12](#8.-client-views-the-quote)

[9\. Client signs the Quote	13](#9.-client-signs-the-quote)

[10\. Admin generates an Invoice from the signed Quote	13](#10.-admin-generates-an-invoice-from-the-signed-quote)

[11\. Client pays the Invoice	13](#11.-client-pays-the-invoice)

[12\. System sends Reminders	14](#12.-system-sends-reminders)

[13\. Admin closes the Project	14](#13.-admin-closes-the-project)

[Calculation Engine	15](#calculation-engine)

[1\. Data sources	15](#1.-data-sources)

[1.1 Project	15](#1.1-project)

[1.2 Configuration collections	15](#1.2-configuration-collections)

[2\. Core calculation flow	16](#2.-core-calculation-flow)

[Step 1: Normalize inputs	16](#step-1:-normalize-inputs)

[Step 2: Drilling metrics	17](#step-2:-drilling-metrics)

[Step 3: Excavation & evacuation	17](#step-3:-excavation-&-evacuation)

[Step 4: GEPS materials	18](#step-4:-geps-materials)

[Step 5: Admin, preparation, site work, finishing	18](#step-5:-admin,-preparation,-site-work,-finishing)

[Step 6: Wear and tool costs	19](#step-6:-wear-and-tool-costs)

[Step 7: Internal cost breakdown and markup	19](#step-7:-internal-cost-breakdown-and-markup)

[Step 8: VAT and totals	19](#step-8:-vat-and-totals)

[Step 9: QuoteLines (client-facing structure)	20](#step-9:-quotelines-\(client-facing-structure\))

[Step 10: Invoices	20](#step-10:-invoices)

[3\. Consistency guarantees	20](#3.-consistency-guarantees)

[Core Data Model Rules (canonical)	21](#core-data-model-rules-\(canonical\))

[1\. Member identity (Wix)	21](#1.-member-identity-\(wix\))

[2\. Client entity	21](#2.-client-entity)

[3\. Lead relations	21](#3.-lead-relations)

[4\. Project relations	22](#4.-project-relations)

[5\. Quote relations	22](#5.-quote-relations)

[6\. QuoteLines relations	22](#6.-quotelines-relations)

[7\. Invoice relations	23](#7.-invoice-relations)

[8\. InvoiceLines relations	23](#8.-invoicelines-relations)

[9\. Signatures relations	23](#9.-signatures-relations)

[10\. Source-of-truth principles	23](#10.-source-of-truth-principles)

[Calculation Engine — Developer Checklist	24](#calculation-engine-—-developer-checklist)

[1\. Load all required data	24](#1.-load-all-required-data)

[1.1 Load Project	24](#1.1-load-project)

[1.2 Load configuration	24](#1.2-load-configuration)

[2\. Normalize numeric values	24](#2.-normalize-numeric-values)

[3\. Drilling computations	24](#3.-drilling-computations)

[Inputs:	24](#inputs:)

[Computations:	24](#computations:)

[Aggregates:	25](#aggregates:)

[Drilling cost:	25](#drilling-cost:)

[4\. Excavation & evacuation	25](#4.-excavation-&-evacuation)

[Geometry:	25](#geometry:)

[Per GEPS type:	25](#per-geps-type:)

[Aggregates:	25](#aggregates:-1)

[Material costs:	25](#material-costs:)

[Labour:	25](#labour:)

[5\. GEPS material	26](#5.-geps-material)

[Per type:	26](#per-type:)

[Caps:	26](#caps:)

[Total:	26](#total:)

[6\. Work segments	26](#6.-work-segments)

[7\. Wear & tool cost	26](#7.-wear-&-tool-cost)

[8\. Markup	26](#8.-markup)

[9\. VAT and totals	27](#9.-vat-and-totals)

[10\. QuoteLines generation	27](#10.-quotelines-generation)

[11\. Invoice generation	27](#11.-invoice-generation)

[12\. Consistency rules	27](#12.-consistency-rules)

[13\. Required backend functions	28](#13.-required-backend-functions)

[Collections	29](#collections)

[Collection AppSettings	30](#collection-appsettings)

[Collection Clients	32](#collection-clients)

[Collection ComplexityCoefficients	33](#collection-complexitycoefficients)

[Collection DrillingConfig	34](#collection-drillingconfig)

[Collection EvacuationConfig	35](#collection-evacuationconfig)

[Collection GepsUnitPricing	36](#collection-gepsunitpricing)

[Collection InvoiceLines	37](#collection-invoicelines)

[Collection Invoices	38](#collection-invoices)

[Collection Leads	39](#collection-leads)

[Collection PricingItems	40](#collection-pricingitems)

[Collection PricingProfiles	41](#collection-pricingprofiles)

[Collection Projects	42](#collection-projects)

[Collection QuoteLines	43](#collection-quotelines)

[Collection Quotes	44](#collection-quotes)

[Collection Signatures	45](#collection-signatures)

[Collection PrivateMembersData (Wix App Collection)	46](#collection-privatemembersdata-\(wix-app-collection\))

[Backend files	47](#backend-files)

[Backend file appSettings.web.js	48](#backend-file-appsettings.web.js)

[Backend file clientsCreate.web.js	50](#backend-file-clientscreate.web.js)

[Backend file clientsUpdate.web.js	52](#backend-file-clientsupdate.web.js)

[Backend file projects.web.js	54](#backend-file-projects.web.js)

[Backend file utils.js	56](#backend-file-utils.js)

[Backend file drillingConfig.web.js	57](#backend-file-drillingconfig.web.js)

[Backend file emailDispatcher.web.js	58](#backend-file-emaildispatcher.web.js)

[Backend file evacuationConfig.web.js	60](#backend-file-evacuationconfig.web.js)

[Backend file quotesDraft.web.js	61](#backend-file-quotesdraft.web.js)

[Backend file gepsQuotes.web.js	63](#backend-file-gepsquotes.web.js)

[Backend file gepsUnitPricing.web.js	67](#backend-file-gepsunitpricing.web.js)

[Backend file getInvoiceHtml.web.js	68](#backend-file-getinvoicehtml.web.js)

[Backend file getOfferHtml.web.js	71](#backend-file-getofferhtml.web.js)

[Backend file invoices.web.js	75](#backend-file-invoices.web.js)

[Backend file markInvoiceAsPaid.web.js	78](#backend-file-markinvoiceaspaid.web.js)

[Backend file pricingProfiles.web.js	80](#backend-file-pricingprofiles.web.js)

[Backend file quotes.web.js	82](#backend-file-quotes.web.js)

[Backend file remindersScheduler.web.js	86](#backend-file-remindersscheduler.web.js)

[Backend file signQuote.web.js	89](#backend-file-signquote.web.js)

[Frontend pages & code	93](#frontend-pages-&-code)

[Frontend Dashboard /business-settings	94](#frontend-dashboard-/business-settings)

[Frontend Dashboard /back-office	102](#frontend-dashboard-/back-office)

[Frontend Dashboard /quotes-and-invoices	107](#frontend-dashboard-/quotes-and-invoices)

[Frontend Dashboard /client	113](#frontend-dashboard-/client)

[Frontend /my-documents	117](#frontend-/my-documents)

[Frontend /request-quote	121](#frontend-/request-quote)

[Frontend /geps-calculator	123](#frontend-/geps-calculator)

[Frontend /client-info	126](#frontend-/client-info)

[Frontend /sign-offer	128](#frontend-/sign-offer)

[Frontend /pdf-invoice	132](#frontend-/pdf-invoice)

[Frontend /pdf-offer	133](#frontend-/pdf-offer)

## Data Model {#data-model}

A normalized set of Collections defines the canonical structure:

**Clients, Leads, Projects, Quotes, QuoteLines, Signatures, Invoices, InvoiceLines, PricingProfiles, PricingItems, AppSettings, DrillingConfig, EvacuationConfig, GepsUnitPricing, ComplexityCoefficients.**

Each module in the app reads or writes into these collections using a consistent schema.

## Backend model {#backend-model}

The Installer Engine backend is composed of domain-focused, lifecycle-aware modules. 

Each module owns a clearly delimited responsibility and is designed to operate deterministically within the overall workflow.

Modules do not overlap responsibilities. Mutation, orchestration, locking, and snapshotting are intentionally separated.

### Configuration layer (global, singleton-based) {#configuration-layer-(global,-singleton-based)}

These modules expose global business rules and system parameters. Their underlying collections contain exactly one item (singleton), identified by a fixed ‘default’.

**appSettings.web.js**  
Global application configuration, email template keys, admin identifiers, default payment terms, and system-wide flags.

**drillingConfig.web.js**  
Global drilling calculation rules and coefficients used by the GEPS calculator (singleton).

**evacuationConfig.web.js**  
Global evacuation calculation rules and thresholds used by the GEPS calculator (singleton).

**gepsUnitPricing.web.js**  
Reference table of unit prices used during GEPS calculations (multi-row, read-only during runtime).

### 

### Client & project domain {#client-&-project-domain}

These modules manage client identity and project-level operational data.

**clientsCreate.web.js**  
Canonical client creation and initial segmentation.

**clientsUpdate.web.js**  
Controlled updates to client identity and metadata.

**projects.web.js**  
Project creation, GEPS configuration intake, and customer information updates linked to a project.

### Quote lifecycle {#quote-lifecycle}

The quote lifecycle is intentionally split into orchestration, mutation, and locking.

**gepsQuotes.web.js**  
GEPS calculator pipeline:  
GEPS input → project creation → draft quote creation → initial quote lines and totals.

**quotesDraft.web.js**  
Draft quote mutation (admin-only).  
Allows editing of quote lines and recomputation of totals only while the quote status is draft-internal-review.

**signQuote.web.js**  
Quote signature validation, signature recording, and quote locking.  
Once signed, the quote becomes immutable and eligible for invoicing.

### Invoice lifecycle {#invoice-lifecycle}

Invoices are immutable financial snapshots derived exclusively from signed quotes.

**invoices.web.js**  
Invoice creation from a signed quote.  
Generates an immutable snapshot of financial totals, issue date, due date, and invoice number.

**markInvoiceAsPaid.web.js**  
Invoice settlement logic: status update, payment timestamp, and confirmation emails.

**remindersScheduler.web.js**  
Automated overdue invoice reminders based on controlled reminder level progression.

### Document rendering {#document-rendering}

These modules generate HTML for downstream PDF rendering. They are strictly read-only with respect to business data.

**getOfferHtml.web.js**  
HTML generation for quote / offer PDFs.

**getInvoiceHtml.web.js**  
HTML generation for invoice PDFs.

### Execution pattern {#execution-pattern}

Every backend module follows the same execution structure:  
validation → data fetch → processing → persistence → optional triggered emails

While modules are technically independent, they are lifecycle-aware and respect strict boundaries:

* orchestration modules create state,  
* mutation modules operate under explicit guards,  
* locking modules freeze state,  
* snapshot modules create immutable records.

This separation is intentional and forms the backbone of the Installer Engine’s reliability.

### 

## Frontend — Client-Facing Pages {#frontend-—-client-facing-pages}

The frontend pages handle user onboarding and document access:

* **/request-quote:** sets client type  
* **/geps-calculator:** receives calculator payload, ensures client exists, creates Project  
* **/client-info:** user submits personal details for project validation  
* **/my-documents:** user dashboard for quotes, invoices, and signed documents  
* **/sign-offer:** public signature page with secure token  
* **/pdf-offer / pdf-invoice:** lightweight viewers for server-generated HTML

The pages only orchestrate UI and call backend modules. They contain no critical business logic.

## Frontend Dashboard — Admin-Facing Pages {#frontend-dashboard-—-admin-facing-pages}

The admin interface consists of three areas:

**/business-settings**  
Reads & writes global configuration across AppSettings, DrillingConfig, GepsUnitPricing, EvacuationConfig, and PricingProfile.  
Acts as the control panel of the Engine.

**/back-office**  
Overview lists for quotes (pending/signed) and invoices.  
Direct access to PDFs.  
Sorting, filtering, and quick navigation.

**/quotes-and-invoices**  
Unified admin & client view of a single quote or invoice.  
Handles draft editing, recalculation, sending, and marking invoices as paid.  
Acts as the core operational workspace.

### 

## Core Client / Admin Workflow {#core-client-/-admin-workflow}

Installer Engine follows a deterministic 13-step workflow. Each step updates specific collections, transitions objects to new states, and triggers notifications when required.

This workflow is binding: no backend module may deviate from it.

### 1\. Visitor → Lead {#1.-visitor-→-lead}

**Trigger**  
Access to /geps-calculator is restricted to authenticated users.  
If the visitor is not logged in, they must complete the signup flow (first name, last name, email, phone) before accessing the calculator.  
A Lead is created only after the user is authenticated.

**Actions**

* Create a Lead if none exists for this authenticated user.  
* Lead.user is a Reference → PrivateMembersData (canonical identity).  
* No Lead is ever created without an associated member.  
* Leads are considered qualified by construction.

**Collections affected**

* Leads (create)

### 2\. Lead → Client {#2.-lead-→-client}

**Logic**  
Each Lead must be associated with exactly one Client.

**Actions**

* If no Client exists for this person or company, create a new Client.  
* Assign:  
  * Client.primaryUser → PrivateMembersData.\_id (the authenticated member)  
* Link:  
  * Lead.client → Client  
* Clients are always created in the context of an existing member; deferred linking is not permitted.

**Collections affected**

* Clients (create)  
* Leads (update)

### 

### 3\. Lead → Project {#3.-lead-→-project}

**Trigger**  
The authenticated user confirms the calculation and requests a project review.

**Actions**

* Create a Project.  
* Store:  
  * raw calculation input in Projects.clientInfo  
* structured calculation data in Projects.gepsConfig  
* Set relationships:  
  * Project.client → Client  
  * Project.lead → Lead  
* Prefill address or contextual fields if available.

**Collections affected**

* Projects (create)

### 4\. Admin reviews the Project {#4.-admin-reviews-the-project}

**Actions**

* Admin opens the Project in the dashboard.  
* Validates the calculation, scope, and client information.  
* Chooses to create a draft Quote.

**Collections affected**

* \`Projects\` (update)

### 5\. Admin generates a Draft Quote {#5.-admin-generates-a-draft-quote}

**Actions**

* Create a \*\*Quote\*\* linked to the Project and Client.  
* Initialize pricing data using the selected Pricing Profile.  
* Create empty or prefilled QuoteLines.  
* Set Quote status → \`"draft-internal-review"\`.

**Collections affected**

* \`Quotes\` (create)  
* \`QuoteLines\` (create)

### 

### 6\. Admin edits the Quote {#6.-admin-edits-the-quote}

**Actions**

* Admin updates quantities, unit prices, VAT rates, and any manual adjustments.  
* System recalculates \`lineNet\`, \`lineVat\`, \`lineGross\`, and Quote totals (\`totalNet\`, \`totalVat\`, \`totalGross\`).  
* Quote remains in \`"draft-internal-review"\` until explicitly sent.

**Collections affected**

* \`QuoteLines\` (update)  
* \`Quotes\` (update)

### 7\. Admin sends the Quote to the Client {#7.-admin-sends-the-quote-to-the-client}

**Actions**

* Change Quote status → \`"pending-customer"\`.  
* Set \`sentAt\` and compute \`validUntil\`.  
* Generate a Signature Token (Signatures collection).  
* Send:  
  * Client email with sign URL  
  * Admin email with internal admin URL  
* If this is the first quote for the Client, send the Lead-created email.

**Collections affected**

* \`Quotes\` (update)  
* \`Signatures\` (create)  
* Email triggers

### 8\. Client views the Quote {#8.-client-views-the-quote}

**Actions**

* Client opens the Quote via the sign URL.  
* The system verifies the signature token and checks expiration.

**Collections affected**

* None (read only)

### 9\. Client signs the Quote {#9.-client-signs-the-quote}

**Actions**

* Update Signature record with signer details (name, email, IP, agent, timestamps).  
* Mark token as used.  
* Update Quote:  
  * status → \`"signed"\`  
  * \`signedAt\`  
  * \`signedByName\`, \`signedByEmail\`  
* Notify Admin of the signature.  
* Notify Client with a confirmation email.

**Collections affected**

* \`Signatures\` (update)  
* \`Quotes\` (update)  
* Email triggers

### 10\. Admin generates an Invoice from the signed Quote {#10.-admin-generates-an-invoice-from-the-signed-quote}

**Actions**

* Create an Invoice linked to:  
  * \`Invoice.quote\` → Quote  
  * \`Invoice.project\` → Project  
  * \`Invoice.client\` → Client  
* Copy totals as static snapshot values.  
* Invoice status → \`"sent"\` when emailed.

**Collections affected**

* \`Invoices\` (create)  
* \`InvoiceLines\` (create if derived from QuoteLines)

### 11\. Client pays the Invoice {#11.-client-pays-the-invoice}

**Actions**

* Admin updates Invoice status → \`"paid"\`.  
* Set \`paidAt\`.  
* Send payment confirmation email.

**Collections affected**

* \`Invoices\` (update)

### 

### 12\. System sends Reminders {#12.-system-sends-reminders}

**Actions (configurable via AppSettings)**

* Quote expiration reminders (24h, 3d, etc.)  
* Invoice late reminders (level 1, 2, 3\)  
* Late fee application if enabled

Each reminder updates the invoice reminder state and triggers emails.

**Collections affected**

* \`Invoices\` (update)  
* Email triggers

### 13\. Admin closes the Project {#13.-admin-closes-the-project}

**Actions**

* After payment and completion, Project may be marked as \`"completed"\` or \`"archived"\`.  
* This step is administrative; no automated actions follow.

**Collections affected**

* \`Projects\` (update)

## Calculation Engine {#calculation-engine}

The Calculation Engine ensures that all Quotes and Invoices are calculated in the same way DPZ currently calculates projects in its pricing spreadsheet, using the configuration stored in the site collections rather than hard-coded values.

The engine does not size GEPS. GEPS quantities per type (Booster, 1.5 m, 3 m, 6 m, 12 m) come from Exlterra’s GEPS Calculator and are stored on the Project. The engine consumes those quantities and computes time, volumes and costs.

### 1\. Data sources {#1.-data-sources}

The engine reads data from:

#### 1.1 Project {#1.1-project}

For a given project, the engine uses at minimum:

* GEPS unit quantities per type (as returned by Exlterra):  
  * boostersCount  
  * geps150Count  
  * geps3mCount  
  * geps6mCount  
  * geps12mCount  
* Any project-specific parameters used in cost build-up:  
  * distance (km)  
  * possible hotel nights / lodging  
  * crane / lifting needs  
  * access / complexity flags if defined  
  * site address and context (for reporting, not for computation)

These values are stored in Projects (typically in gepsConfig and/or explicit fields).

#### 1.2 Configuration collections {#1.2-configuration-collections}

The engine never uses numeric constants directly. It reads all parameters from configuration singletons:

* DrillingConfig  
  * production rates per GEPS type (holes/hour or equivalent)  
  * machine hourly cost  
  * drilling maintenance and wear parameters  
  * fuel consumption and fuel price  
  * vehicle km rate  
  * drill diameter and any drilling margin parameters  
* GepsUnitPricing  
  * unitPriceBooster, unitPrice150Cm, unitPrice3M, unitPrice6M, unitPrice12M  
  * unitPriceCaps  
  * lengthBoosterM, length150CmM, length3MM, length6MM, length12MM  
  * (all lengths in meters)  
* EvacuationConfig  
  * gepsDiameterMm (diameter of the drilled hole)  
  * gepsRadiusMm (derived or stored)  
  * soilDensityTPerM3  
  * wheelbarrowVolumeL  
  * timePerWheelbarrowMin  
  * swellingFactor  
  * excavationCostPerM3  
  * backfillCostPerM3  
  * gravelCostPerM3  
  * pipeCostPerMeter  
  * evacuationDistanceM  
* PricingProfiles (per key, usually "default")  
  * adminRate  
  * prepRate  
  * siteRate  
  * finishRate  
  * defaultMarkup  
* AppSettings  
  * defaultCurrency  
  * standardVatRate  
  * late fee / reminder settings (not part of the raw calculation, but used in totals and follow-up)

### 2\. Core calculation flow {#2.-core-calculation-flow}

For a given Project, the Calculation Engine runs in deterministic steps.  
The goal is to produce:

1. Internal cost breakdown per activity block.  
2. Client-facing line items (for QuoteLines / InvoiceLines) with unit prices and totals.  
3. Quote and Invoice totals that match DPZ’s spreadsheet output.

##### Step 1: Normalize inputs {#step-1:-normalize-inputs}

* Load the Project, DrillingConfig, GepsUnitPricing, EvacuationConfig, PricingProfile, and AppSettings.  
* Ensure all numeric fields are converted to numbers and defaulted to 0 where empty.  
* Ensure all lengths are in meters, all volumes in m³, all times in hours, and all monetary values in site currency.

##### 

##### Step 2: Drilling metrics {#step-2:-drilling-metrics}

For each GEPS type t ∈ {Booster, 150, 3M, 6M, 12M}:

**1\) Read:**

* quantity\[t\] from the Project (counts from Exlterra).  
* length\[t\] in meters from GepsUnitPricing (lengthBoosterM, length150CmM, etc.).  
* productionRate\[t\] from DrillingConfig (holes/hour for each type).


**2\) Compute effective depth per unit (conceptually):**  
depthPerUnit\[t\] \= length\[t\] (+ optional drilling margin from DrillingConfig)

**3\) Compute:**  
drilledMeters\[t\] \= quantity\[t\] \* depthPerUnit\[t\]  
drillingHours\[t\] \= quantity\[t\] / productionRate\[t\]

**4\) Aggregate:**  
totalDrilledMeters \= Σ drilledMeters\[t\]  
totalDrillingHours \= Σ drillingHours\[t\]

**5\) Compute drilling cost:**  
drillingCostMachine \= totalDrillingHours \* DrillingConfig.machineHourlyCost  
drillingCostTravel \= projectDistanceKm \* DrillingConfig.kmRate  
drillingCostWear \= function of (totalDrilledMeters, wear coefficients, tool prices)

All of this reproduces the “FORAGE” logic from the spreadsheet using the configuration collections.

##### Step 3: Excavation & evacuation {#step-3:-excavation-&-evacuation}

Using EvacuationConfig and the same GEPS counts:

**1\) Convert diameter to meters:**  
radiusM \= gepsDiameterMm / 1000 / 2

**2\) For each GEPS type t:**  
volumePerHole\[t\] \= π \* radiusM² \* depthPerUnit\[t\]    (m³)  
volumeTotal\[t\] \= volumePerHole\[t\] \* quantity\[t\]    (m³)

**3\) Aggregate excavation volume:**  
totalExcavationM3 \= Σ volumeTotal\[t\] \* swellingFactor

**4\) Compute wheelbarrows and time:**  
wheelbarrowVolumeM3 \= wheelbarrowVolumeL / 1000  
wheelbarrowCount \= totalExcavationM3 / wheelbarrowVolumeM3  
evacuationHours \= (wheelbarrowCount \* timePerWheelbarrowMin) / 60

**5\) Compute excavation / backfill / gravel costs:**  
excavationCost \= totalExcavationM3 \* excavationCostPerM3  
backfillCost \= totalExcavationM3 \* backfillCostPerM3  
gravelCost \= totalExcavationM3 \* gravelCostPerM3  
pipeCost \= evacuationDistanceM \* pipeCostPerMeter

**6\) Evacuation labour cost** is derived from evacuationHours multiplied by the appropriate rate (typically siteRate or prepRate depending on how you map it in Pricing).

##### Step 4: GEPS materials {#step-4:-geps-materials}

**For each GEPS type t:**  
gepsMaterialCost\[t\] \= quantity\[t\] \* unitPrice\[t\]

**where unitPrice\[t\] is one of:**  
unitPriceBooster  
unitPrice150Cm  
unitPrice3M  
unitPrice6M  
unitPrice12M

**Caps:**  
capsCount \= function of total GEPS units (as in Excel)  
capsMaterialCost \= capsCount \* unitPriceCaps

**Total GEPS material:**  
gepsMaterialTotal \= Σ gepsMaterialCost\[t\] \+ capsMaterialCost

##### Step 5: Admin, preparation, site work, finishing {#step-5:-admin,-preparation,-site-work,-finishing}

Using PricingProfiles:  
adminRate, prepRate, siteRate, finishRate are the base hourly rates.

The engine computes hours per activity block either:

* from fixed values / rules equivalent to the spreadsheet, or  
* from project-specific input fields (for example number of days, setup complexity, etc.),

then:  
adminCost \= adminHours \* adminRate  
prepCost \= prepHours \* prepRate  
siteCost \= siteHours \* siteRate (+ drillingHours \* siteRate if mapped there)  
finishCost \= finishHours \* finishRate

##### 

##### Step 6: Wear and tool costs {#step-6:-wear-and-tool-costs}

Using DrillingConfig values:

* tool purchase prices  
* wear per meter coefficients

The engine computes:  
wearCostAuger \= totalDrilledMeters \* augerWearCoefficient \* augerUnitCost  
wearCostHead  \= totalDrilledMeters \* headWearCoefficient  \* headUnitCost  
totalWearCost \= wearCostAuger \+ wearCostHead

These are then allocated to the appropriate activity block (usually site work).

##### Step 7: Internal cost breakdown and markup {#step-7:-internal-cost-breakdown-and-markup}

The engine now has a raw internal cost breakdown, e.g.:

* adminCost  
* prepCost  
* siteCost (including drilling and part of evacuation)  
* finishCost  
* gepsMaterialTotal  
* excavationCost \+ backfillCost \+ gravelCost \+ pipeCost  
* wearCost  
* travelCost  
* crane / lodging / other fixed costs (if modeled)

It computes the sell price per block using defaultMarkup (or more detailed markups if later added):  
sellPriceBlockX \= internalCostBlockX \* (1 \+ defaultMarkup)

and aggregates:  
totalNet \= Σ sellPriceBlockX

##### Step 8: VAT and totals {#step-8:-vat-and-totals}

Using AppSettings.standardVatRate:  
totalVat \= totalNet \* (standardVatRate / 100\)  
totalGross \= totalNet \+ totalVat

These values are written to the Quote:

* totalNet  
* totalVat  
* totalGross  
* currency (from AppSettings.defaultCurrency or Project/Client defaults)

##### Step 9: QuoteLines (client-facing structure) {#step-9:-quotelines-(client-facing-structure)}

The engine then maps internal blocks to QuoteLines that match the client-facing structure (similar to the “CLIENTS” sheet in Excel), for example:

* Studies / engineering  
* Material Exlterra  
* Installation and drilling  
* Excavation / evacuation / backfill  
* Finishing

For each line:  
line.description \= label  
line.quantity \= 1 (or meaningful unit)  
line.unitPrice \= sellPriceBlockX  
line.vatRate \= standardVatRate or specific VAT  
line.lineNet \= quantity \* unitPrice  
line.lineVat \= lineNet \* (vatRate / 100\)  
line.lineGross \= lineNet \+ lineVat

The sum of lineNet, lineVat, lineGross across all lines must equal Quote.totalNet, Quote.totalVat, Quote.totalGross.

##### Step 10: Invoices {#step-10:-invoices}

When creating an Invoice from a signed Quote:

* Invoice copies totalNet, totalVat, totalGross directly from the Quote.  
* InvoiceLines are created from QuoteLines (same description, quantity, unitPrice, vatRate, lineNet, lineVat, lineGross).  
* No recalculation is done at Invoice level.  
* The Invoice is a snapshot of the signed Quote values.

### 3\. Consistency guarantees {#3.-consistency-guarantees}

The Calculation Engine guarantees that:

1. All numeric parameters come only from the configuration collections and Project data.  
2. No GEPS sizing is performed internally; the engine consumes quantities from Exlterra.  
3. All cost calculations are deterministic and reproduce the DPZ spreadsheet logic.  
4. Quotes and Invoices are consistent:  
   1. Invoice totals match the originating Quote  
   2. InvoiceLines match QuoteLines  
5. Any change in configuration (rates, costs, diameters, fuel, etc.) is reflected in future calculations without changing historical Quotes or Invoices.

### Core Data Model Rules (canonical) {#core-data-model-rules-(canonical)}

The Installer Engine data model follows strict, immutable relations. These rules govern how all backend modules, workflows, and UI screens interact with data.

#### 1\. Member identity (Wix) {#1.-member-identity-(wix)}

All member identity and contact information comes exclusively from:

**PrivateMembersData**  
\* \`memberId\` (Wix internal ID)  
\* \`name\`  
\* \`loginEmail\` (primary and reliable email)

No other collection may store or duplicate member emails or names.  
Client-facing workflows always resolve emails through \`loginEmail\`.

#### 2\. Client entity {#2.-client-entity}

A Client is the business entity (person or company) that owns projects, quotes, and invoices.

**Key fields:**  
\* \`primaryUser\` → \*\*Reference → PrivateMembersData\*\*  
\* \`otherUsers\` → \*\*List of references → PrivateMembersData\*\*  
\* Billing fields  
\* Language / currency defaults

A Client always corresponds to at least one Wix Member (primaryUser).

#### 3\. Lead relations {#3.-lead-relations}

A Lead captures initial interest before a Project exists.

**Relations:**  
\* \`Lead.client\` → \*\*Clients\*\* (required)  
\* \`Lead.user\` \= \*\*customer email as Text\*\*, used to match a Wix Member via \`loginEmail\`

A Lead may or may not produce a Project.

#### 4\. Project relations {#4.-project-relations}

A Project represents a concrete installation request.

**Relations:**  
\* \`Project.client\` → Clients (required)  
\* \`Project.lead\` → Leads (required)

Each Client may own multiple Projects.  
Each Project originates from exactly one Lead.

**Project may contain:**  
\* \`address\` fields  
\* \`clientInfo\` (JSON)  
\* \`gepsConfig\` (JSON)  
\* \`activeQuote\` → Quotes

#### 5\. Quote relations {#5.-quote-relations}

A Quote is always tied to a Project and a Client.

**Relations:**  
\* \`Quote.project\` → Projects  
\* \`Quote.client\` → Clients  
\* \`Quote.pricingProfile\` → PricingProfiles  
\* \`Quote.parentQuote\` → Quotes (versioning)

Quotes contain computed totals and state fields (draft, sent, signed).

#### 6\. QuoteLines relations {#6.-quotelines-relations}

A QuoteLine belongs to a Quote and references a PricingItem.

**Relations:**  
\* \`QuoteLine.quote\` → Quotes  
\* \`QuoteLine.pricingItem\` → PricingItems

Each line contains pricing, VAT, and totals.

#### 

#### 7\. Invoice relations {#7.-invoice-relations}

An Invoice derives from a signed Quote.

**Relations:**  
\* \`Invoice.quote\` → Quotes  
\* \`Invoice.project\` → Projects  
\* \`Invoice.client\` → Clients

Totals are saved as static values (no recalculation).

#### 8\. InvoiceLines relations {#8.-invoicelines-relations}

Each InvoiceLine links to an Invoice and optionally to a QuoteLine.

**Relations:**  
\* \`InvoiceLine.invoice\` → Invoices  
\* \`InvoiceLine.quoteLine\` → QuoteLines

Totals are static snapshots.

#### 9\. Signatures relations {#9.-signatures-relations}

Signatures attach to Quotes.

**Relations:**  
\* \`Signatures.quote\` → Quotes

They track signing metadata (name, email, IP, agent, dates).

#### 10\. Source-of-truth principles {#10.-source-of-truth-principles}

1\. PrivateMembersData is the ONLY source of truth for contacting users.  
2\. Clients reference members; Quotes/Projects reference Clients (never members directly).  
3\. Email sending MUST use \`loginEmail\` resolved via PrivateMembersData.  
4\. Totals stored in Quotes and Invoices are authoritative snapshot values.  
5\. No circular dependencies except allowed Quote parent versioning.

## Calculation Engine — Developer Checklist {#calculation-engine-—-developer-checklist}

Use this checklist when implementing or reviewing the calculation backend.  
Every rule in this list is mandatory for quote and invoice consistency.

### 1\. Load all required data {#1.-load-all-required-data}

For a given projectId:

#### 1.1 Load Project {#1.1-load-project}

* quantities per GEPS type  
* distance / lodging / crane / context fields (if defined)

#### 1.2 Load configuration {#1.2-load-configuration}

* DrillingConfig  
* GepsUnitPricing  
* EvacuationConfig  
* PricingProfiles  
* AppSettings (VAT, currency)

Never hardcode numeric constants.

### 2\. Normalize numeric values {#2.-normalize-numeric-values}

* Convert all numeric fields with Number() and fallback to 0\.  
* All lengths in meters  
* All volumes in m³  
* All times in hours  
* All money in the selected currency

### 3\. Drilling computations {#3.-drilling-computations}

For each GEPS type (Booster, 150cm, 3m, 6m, 12m):

#### Inputs: {#inputs:}

quantity\[t\] from Project  
length\[t\] from GepsUnitPricing  
productionRate\[t\] from DrillingConfig

#### Computations: {#computations:}

depthPerUnit\[t\] \= length\[t\] (+ optional drilling margin)  
drilledMeters\[t\] \= quantity\[t\] \* depthPerUnit\[t\]  
drillingHours\[t\] \= quantity\[t\] / productionRate\[t\]

#### Aggregates: {#aggregates:}

totalDrilledMeters \= Σ drilledMeters\[t\]  
totalDrillingHours \= Σ drillingHours\[t\]

#### Drilling cost: {#drilling-cost:}

costMachine \= totalDrillingHours \* machineHourlyCost  
costTravel \= project.distanceKm \* kmRate  
costWear \= computeWear(totalDrilledMeters)

### 4\. Excavation & evacuation {#4.-excavation-&-evacuation}

#### Geometry: {#geometry:}

radiusM \= gepsDiameterMm / 1000 / 2

#### Per GEPS type: {#per-geps-type:}

volumePerHole\[t\] \= π \* radiusM² \* depthPerUnit\[t\]  
volumeTotal\[t\] \= volumePerHole\[t\] \* quantity\[t\]

#### Aggregates: {#aggregates:-1}

totalExcavationM3 \= Σ volumeTotal\[t\] \* swellingFactor  
wheelbarrowM3 \= wheelbarrowVolumeL / 1000  
wheelbarrowCount \= totalExcavationM3 / wheelbarrowM3  
evacuationHours \= (wheelbarrowCount \* timePerWheelbarrowMin) / 60

#### Material costs: {#material-costs:}

excavationCost \= totalExcavationM3 \* excavationCostPerM3  
backfillCost \= totalExcavationM3 \* backfillCostPerM3  
gravelCost \= totalExcavationM3 \* gravelCostPerM3  
pipeCost \= evacuationDistanceM \* pipeCostPerMeter

#### Labour: {#labour:}

evacuationLaborCost \= evacuationHours \* siteRate

### 

### 5\. GEPS material {#5.-geps-material}

#### Per type: {#per-type:}

materialCost\[t\] \= quantity\[t\] \* unitPrice\[t\]

#### Caps: {#caps:}

capsCount \= derive from total units (as Excel)  
capsMaterialCost \= capsCount \* unitPriceCaps

#### Total: {#total:}

gepsMaterialTotal \= Σ materialCost\[t\] \+ capsMaterialCost

### 6\. Work segments {#6.-work-segments}

Activities correspond to DPZ’s pricing spreadsheet blocks:

* Administration & engineering  
* Preparation & logistics  
* Site work (including drilling \+ part of excavation)  
* Finishing  
* GEPS material

Each block has associated hours and:

* blockCost \= blockHours \* rate  
* Where rate is one of:  
* adminRate  
* prepRate  
* siteRate  
* finishRate

### 7\. Wear & tool cost {#7.-wear-&-tool-cost}

wearAuger \= totalDrilledMeters \* augerWearCoefficient \* augerUnitCost  
wearHead \= totalDrilledMeters \* headWearCoefficient  \* headUnitCost  
wearTotal \= wearAuger \+ wearHead

Allocate to site work.

### 8\. Markup {#8.-markup}

sellPriceBlock \= internalCostBlock \* (1 \+ defaultMarkup)

Sum up all blocks:  
totalNet \= Σ sellPriceBlock

### 

### 9\. VAT and totals {#9.-vat-and-totals}

Using AppSettings.standardVatRate:  
totalVat \= totalNet \* (vatRate / 100\)  
totalGross \= totalNet \+ totalVat

Values written into Quote:  
totalNet  
totalVat  
totalGross  
currency

### 10\. QuoteLines generation {#10.-quotelines-generation}

For each client-facing block:  
line.description \= label  
line.quantity \= 1 (or meaningful)  
line.unitPrice \= sellPriceBlock  
line.vatRate \= standardVatRate  
line.lineNet \= quantity \* unitPrice  
line.lineVat \= lineNet \* vatRate/100  
line.lineGross \= lineNet \+ lineVat

Totals across all QuoteLines must match Quote totals.

### 11\. Invoice generation {#11.-invoice-generation}

When converting a signed Quote:

**Invoice:**  
Copy totalNet, totalVat, totalGross.

**InvoiceLines:**

* Duplicate from QuoteLines exactly.  
* No recalculation is performed.

Invoices are snapshots of Quotes.

### 12\. Consistency rules {#12.-consistency-rules}

* No sizing of GEPS inside the engine.  
* All GEPS quantities come from Exlterra.  
* No numeric constants anywhere.  
* All parameters come from configuration collections.  
* Changing configuration only affects future calculations.  
* Signed Quotes and created Invoices must never change.

### 13\. Required backend functions {#13.-required-backend-functions}

* calculateProjectQuote(projectId)  
* createQuoteLines(quote, breakdown)  
* createInvoiceFromQuote(quoteId)  
* Utility functions:  
  * computeDrilling()  
  * computeExcavation()  
  * computeMaterial()  
  * computeWear()  
  * applyMarkup()  
  * generateQuoteLineStructure()

## Collections {#collections}

### 

### Collection AppSettings {#collection-appsettings}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

key (Text) (Primary field)  
companyName (Text)  
companyLegalForm (Text)  
companyCapital (Number)  
companyLogoUrl (Text)  
companyAddress (Text)  
companyPostalCode (Text)  
companyCity (Text)  
companyCountry (Text)  
companyRegistration (Text)  
companyVat (Text)  
companyWebsite (Text)  
companyPhone (Text)  
companyBankName (Text)  
companyBic (Text)  
companyIban (Text)  
companySignatureUrl (Text)  
companyRcs (Text)  
companySiret (Text)

emailSenderName (Text)  
emailSenderAddress (Text)  
emailFooterLegal (Rich Text)

defaultCurrency (Text)  
standardVatRate (Number)  
defaultHourlyRate (Number)  
defaultDailyRate (Number)  
travelRateKm (Number)  
minimumProjectAmount (Number)  
defaultDiscountRate (Number)  
defaultQuoteValidityDays (Number)  
defaultPaymentTermsDays (Number)  
defaultInvoiceGracePeriodDays (Number)

invoiceLabel (Text)  
quoteLabel (Text)

emailIdLeadCreated (Text)  
emailIdQuoteSent (Text)  
emailIdQuoteSentAdmin (Text)  
emailIdQuoteReminder24H (Text)  
emailIdQuoteReminder3D (Text)  
emailIdQuoteOpenedAdmin (Text)  
emailIdQuoteSigned (Text)  
emailIdQuoteSignedAdmin (Text)  
emailIdDepositInvoiceSent (Text)  
emailIdDepositInvoiceAdmin (Text)  
emailIdDepositInvoicePaid (Text)  
emailIdFinalInvoiceSent (Text)  
emailIdFinalInvoiceAdmin (Text)  
emailIdFinalInvoicePaid (Text)  
emailIdInvoiceReminder1 (Text)  
emailIdInvoiceReminder2 (Text)  
emailIdInvoiceReminder3 (Text)  
emailQuoteRequestConfirmation (Text)

invoiceReminder1Days (Number)  
invoiceReminder2Days (Number)  
invoiceReminder3Days (Number)

quoteExpirationReminderDays (Number)  
invoiceReminderDays (Number)  
lateReminderDelayDays (Number)  
lateReminderIntervalDays (Number)  
lateFeeAnnualRate (Number)  
lateFeeFixedCharge (Number)  
lateFeeFixedChargeEnabled (Boolean)

autoSendQuoteOnStatusChange (Boolean)  
autoSendInvoiceOnCreation (Boolean)  
autoSendInvoiceLateReminders (Boolean)  
applyLateFeesToInvoiceAutomatically (Boolean)

systemMode (Text)  
webhookUrl (Text)  
enableDebugLogging (Boolean)

### Collection Clients {#collection-clients}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

title (Text) (Primary field)  
clientType (Text)  
companyName (Text)  
vatNumber (Text)

billingStreet (Text)  
billingZip (Text)  
billingCity (Text)  
billingCountryCode (Text)

defaultLanguage (Text)  
defaultCurrency (Text)

primaryUser (Reference → PrivateMembersData)  
otherUsers (Reference List → PrivateMembersData)

### Collection ComplexityCoefficients {#collection-complexitycoefficients}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

key (Text) (Primary field)  
terrainType (Text)   
slopeCategory (Text)   
accessCategory (Text)   
coefficientDrilling (Number)   
coefficientEvacuation (Number)  
coefficientSiteSetup (Number)  
coefficientAdmin (Number)  
isActive (Boolean)

### Collection DrillingConfig {#collection-drillingconfig}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

key (Text) (Primary field)  
prodBooster (Number)  
prod150 (Number)  
prod3M (Number)  
prod6M (Number)  
prod12M (Number)  
drillDiameterMm (Number)  
drillFuelConsumptionLph (Number)  
drillMaintenanceCostPerHour (Number)  
drillDepreciationPerHour (Number)  
machineHourlyCost (Number)  
fuelPricePerLiter (Number)  
kmRate (Number)  
globalWearPerMeter (Number)  
augerWearCoefficient (Number)  
headWearCoefficient (Number)

### Collection EvacuationConfig {#collection-evacuationconfig}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

key (Text) (Primary field)  
gepsDiameterMm (Number)  
gepsRadiusMm (Number)  
soilDensityTPerM3 (Number)  
wheelbarrowVolumeL (Number)  
timePerWheelbarrowMin (Number)  
swellingFactor (Number)  
excavationCostPerM3 (Number)  
backfillCostPerM3 (Number)  
gravelCostPerM3 (Number)  
pipeCostPerMeter (Number)  
evacuationDistanceM (Number)

### Collection GepsUnitPricing {#collection-gepsunitpricing}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

key (Text) (Primary field)  
unitPriceBooster (Number)  
unitPrice150Cm (Number)  
unitPrice3M (Number)  
unitPrice6M (Number)  
unitPrice12M (Number)  
unitPriceCaps (Number)  
lengthBoosterM (Number)  
length150CmM (Number)  
length3MM (Number)  
length6MM (Number)  
length12MM (Number)  
lengthCapsM (Number)

### Collection InvoiceLines {#collection-invoicelines}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

title (Text) (Primary field)  
invoice (Reference → Invoices)  
quoteLine (Reference → QuoteLines)  
label (Text)  
quantity (Number)  
unitType (Text)  
unitPrice (Number)  
lineNet (Number)  
vatRate (Number)  
lineVat (Number)  
lineGross (Number)  
sortOrder (Number)

### Collection Invoices {#collection-invoices}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

title (Text) (Primary field)  
project (Reference → Projects)  
client (Reference → Clients)  
quote (Reference → Quotes)  
type (Text)  
number (Text)  
currency (Text)  
depositPercent (Number)  
issueDate (Date and time)  
dueDate (Date and time)  
status (Text)  
totalNet (Number)  
totalVat (Number)  
totalGross (Number)  
iban (Text)  
paymentReference (Text)  
paidAt (Date and time)  
reminderLevel (Number)

### Collection Leads {#collection-leads}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

title (Text) (Primary field)  
client (Reference → Clients)  
user (Reference → PrivateMembersData)  
problemType (Text)   
terrainType (Text)   
terrainUsage (Text)   
slopeCategory (Text)   
accessConstraints (Tags)   
siteStreet (Text)   
siteZip (Text)   
siteCity (Text)   
siteCountryCode (Text)   
siteAreaM2 (Number)   
gepsUnits3m (Number)  
gepsUnits6m (Number)  
gepsUnits12m (Number)  
gepsBoosters (Number)  
coordinatesLat (Number)  
coordinatesLng (Number)  
iframePayloadJson (Text)  
status (Text)  
internalNotes (Rich text)

### Collection PricingItems {#collection-pricingitems}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

code (Text) (Primary field)  
label (Text)  
category (Text)  
unit (Text)  
unitPrice (Number)  
markup (Number)  
isActive (Boolean)  
isGepsDependent (Boolean)  
quantityPerGeps (Number)  
fixedQuantity (Number)

### Collection PricingProfiles {#collection-pricingprofiles}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

key (Text) (Primary field)  
adminRate (Number)  
prepRate (Number)  
siteRate (Number)  
finishRate (Number)  
defaultMarkup (Number)

### Collection Projects {#collection-projects}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

title (Text) (Primary field)  
client (Reference → Clients)  
lead (Reference → Leads)  
countryCode (Text)  
currency (Text)  
Status (Text)  
activeQuote (Reference → Quotes)  
tags (Tags)  
internalNotes (Rich text)  
addressText (text)  
latitude (Number)  
longitude (Number)  
gepsArea (Number)  
gepsMainLength (Number)  
gepsCrossLength (Number)  
gepsTotalBstr (Number)  
gepsTotalGeps (Number)  
gepsMin (Number)  
gepsMax (Number)  
gepsUnit (Number)  
type (Text)  
clientInfo (Object/JSON)  
gepsConfig (Object/JSON)  
createdAt (Date and time)  
updatedAt  (Date and time)

### Collection QuoteLines {#collection-quotelines}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

title (Text) (Primary field)  
quote (Reference → Quotes)  
pricingItem (Reference → PricingItems)  
section (Text)  
labelFrOverride (Text)  
labelEnOverride (Text)  
quantity (Number)  
unitType (Text)  
unitPrice (Number)  
vatRate (Number)  
lineNet (Number)  
lineVat (Number)  
lineGross (Number)  
phaseLabel (Text)  
sortOrder (Number)

### Collection Quotes {#collection-quotes}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

title (Text) (Primary field)  
project (Reference → Projects)  
client (Reference → Clients)  
pricingProfile (Reference → PricingProfiles)  
parentQuote (Reference → Quotes)  
versionNumber (Number)  
status (Text)  
language  (Text)  
currency  (Text)  
validUntil (Date and time)  
sentAt (Date and time)  
acceptedAt (Date and time)  
rejectedAt (Date and time)  
discountGroupAmount (Number)  
discountPromotionAmount (Number)  
discountGoodwillAmount (Number)  
customDepositPercent (Number)  
totalNet (Number)  
totalVat (Number)  
totalGross (Number)  
acceptanceIp (Text)  
acceptanceUser (Text)  
signatureImageBase64 (Text)

### Collection Signatures {#collection-signatures}

\_id (Text, system)  
\_owner (Text, system)  
\_createdDate (Date, system)  
\_updatedDate (Date, system)

title (Text) (Primary field)  
quote (Reference → Quotes)  
token (Text)  
expiresAt (Date and time)  
signedAt (Date and time)  
signerName (Text)  
signerEmail (Text)  
ipAddress (Text)  
userAgent (Text)  
status (Text)  
signatureImage (Text)  
signatureImageBase64 (Text)

### Collection PrivateMembersData (Wix App Collection) {#collection-privatemembersdata-(wix-app-collection)}

Name  
Last Login Date  
Login Email  
ID  
Created date  
Updated date  
Slug  
Phones  
Last Name  
First Name  
Main Phone  
Language  
Status  
Picture  
Nickname

## Backend files {#backend-files}

### 

### Backend file appSettings.web.js {#backend-file-appsettings.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/appSettings.web.js  
 \* Centralized application settings (singleton record)  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "AppSettings";  
const SINGLETON\_KEY\_VALUE \= "default";

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Internal helpers  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

async function getSingletonRecord() {  
    const result \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY\_VALUE)  
        .limit(1)  
        .find();

    return result.items\[0\];  
}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Public API  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

/\*\*  
 \* Returns the application settings.  
 \*/  
export const getAppSettings \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await getSingletonRecord();  
    }  
);

/\*\*  
 \* Updates the application settings.  
 \* Expects an object with any subset of fields.  
 \*/  
export const updateAppSettings \= webMethod(  
    Permissions.Anyone,  
    async (updates) \=\> {  
        const current \= await getSingletonRecord();

        const merged \= {  
            ...current,  
            ...updates  
        };

        return await wixData.update(COLLECTION, merged);  
    }  
);

### Backend file clientsCreate.web.js {#backend-file-clientscreate.web.js}

// backend/clientsCreate.web.js  
import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "Clients";

/\*\*  
 \* Creates a Client record if it doesn't exist yet.  
 \* Call from frontend by passing userId (memberId).  
 \* Canonical schema: Clients.primaryUser (Reference \-\> PrivateMembersData)  
 \*/  
export const createClientRecord \= webMethod(  
  Permissions.SiteMember,  
  async (userId) \=\> {  
    try {  
      if (\!userId) {  
        throw new Error("userId (memberId) manquant");  
      }

      const memberId \= userId;

      const existing \= await wixData.query(COLLECTION)  
        .eq("primaryUser", memberId)  
        .limit(1)  
        .find();

      if (existing.totalCount \> 0\) {  
        return {  
          success: true,  
          clientId: existing.items\[0\].\_id,  
          created: false  
        };  
      }

      const client \= await wixData.insert(COLLECTION, {  
        primaryUser: memberId  
      });

      return {  
        success: true,  
        clientId: client.\_id,  
        created: true  
      };

    } catch (e) {  
      console.error("createClientRecord error:", e);  
      return { success: false, error: e.message };  
    }  
  }  
);

### Backend file clientsUpdate.web.js {#backend-file-clientsupdate.web.js}

// backend/clientsUpdate.web.js  
import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "Clients";

/\*\*  
 \* Met à jour le type de client (private / business)  
 \* Identifié par le memberId (userId côté frontend).  
 \* Canonical field: Clients.primaryUser (Reference → PrivateMembersData)  
 \*/  
export const setClientType \= webMethod(  
    Permissions.SiteMember,  
    async (userId, type) \=\> {  
        try {  
            if (\!userId) {  
                throw new Error("userId (memberId) manquant");  
            }

            const memberId \= userId;

            const query \= await wixData.query(COLLECTION)  
                .eq("primaryUser", memberId)  
                .limit(1)  
                .find();

            let client;

            if (query.items.length \=== 0\) {  
                // create minimal Client if missing  
                client \= {  
                    primaryUser: memberId,  
                    clientType: type  
                };  
                await wixData.insert(COLLECTION, client);  
            } else {  
                client \= query.items\[0\];  
                client.clientType \= type;  
                await wixData.update(COLLECTION, client);  
            }

            return { success: true };

        } catch (e) {  
            console.error("setClientType error:", e);  
            return { success: false, error: e.message };  
        }  
    }  
);

### Backend file projects.web.js {#backend-file-projects.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/projects.web.js  
 \* Installer Engine v1.4  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixData from "wix-data";  
import { Permissions, webMethod } from "wix-web-module";

/\* \------------------------------------  
   Create project from lead  
\------------------------------------ \*/  
export const createProjectFromLead \= webMethod(  
    Permissions.SiteMember,  
    async ({ leadId, clientId, clientInfo, gepsConfig }) \=\> {  
        if (\!leadId) throw new Error("Missing leadId");  
        if (\!clientId) throw new Error("Missing clientId");

        const project \= {  
            lead: leadId,  
            client: clientId,

            // v1.4 canonical field  
            status: "new",

            clientInfo: clientInfo || {},  
            gepsConfig: gepsConfig || {},

            createdAt: new Date()  
        };

        const savedProject \= await wixData.insert("Projects", project);

        return {  
            ok: true,  
            projectId: savedProject.\_id  
        };  
    }  
);

/\* \------------------------------------  
   Update project client info  
\------------------------------------ \*/  
export const updateProjectClientInfo \= webMethod(  
    Permissions.SiteMember,  
    async (projectId, clientInfo) \=\> {  
        if (\!projectId) throw new Error("Missing projectId");

        const project \= await wixData.get("Projects", projectId).catch(() \=\> null);  
        if (\!project) throw new Error("Project not found");

        project.clientInfo \= clientInfo || project.clientInfo;

        if (project.status \=== "new") {  
            project.status \= "client\_info\_pending";  
        }

        const updated \= await wixData.update("Projects", project);

        return {  
            ok: true,  
            projectId: updated.\_id  
        };  
    }  
);

/\* \------------------------------------  
   Mark project ready for quote  
\------------------------------------ \*/  
export const markProjectReadyForQuote \= webMethod(  
    Permissions.Admin,  
    async ({ projectId }) \=\> {  
        if (\!projectId) throw new Error("Missing projectId");

        const project \= await wixData.get("Projects", projectId).catch(() \=\> null);  
        if (\!project) throw new Error("Project not found");

        project.status \= "ready\_for\_quote";

        await wixData.update("Projects", project);

        return { ok: true };  
    }  
);

### Backend file utils.js {#backend-file-utils.js}

// backend/utils.js

export function round(num, decimals \= 2\) {  
    const factor \= Math.pow(10, decimals);  
    return Math.round(num \* factor) / factor;  
}

export function safeNumber(v, fallback \= 0\) {  
    const n \= Number(v);  
    return isNaN(n) ? fallback : n;  
}

### Backend file drillingConfig.web.js {#backend-file-drillingconfig.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/drillingConfig.web.js  
 \* Collection: DrillingConfig (singleton)  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "DrillingConfig";  
const SINGLETON\_KEY\_VALUE \= "default";

async function getSingletonRecord() {  
    const res \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY\_VALUE)  
        .limit(1)  
        .find();

    return res.items\[0\];  
}

export const getDrillingConfig \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await getSingletonRecord();  
    }  
);

export const updateDrillingConfig \= webMethod(  
    Permissions.Anyone,  
    async (updates) \=\> {  
        const current \= await getSingletonRecord();

        return await wixData.update(COLLECTION, {  
            ...current,  
            ...updates  
        });  
    }  
);

### Backend file emailDispatcher.web.js {#backend-file-emaildispatcher.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/emailDispatcher.web.js  
 \* Central email sending utility  
 \*  
 \* Provides:  
 \*   sendEmailByKey(emailKey, memberId, variables)  
 \*  
 \* Unified dispatcher for all triggered emails defined  
 \* in AppSettings and Wix Automations.  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import { triggeredEmails } from "wix-crm-backend";

/\*\*  
 \* Sends a triggered email to a site member.  
 \*  
 \* @param {string} emailKey   Triggered email ID (from AppSettings)  
 \* @param {string} memberId  Wix Member ID  
 \* @param {object} variables Variables injected into the email  
 \*/  
export const sendEmailByKey \= webMethod(  
    Permissions.Admin,  
    async (emailKey, memberId, variables \= {}) \=\> {

        if (\!emailKey) {  
            throw new Error("Missing emailKey");  
        }

        if (\!memberId) {  
            throw new Error("Missing memberId");  
        }

        try {  
            await triggeredEmails.emailMember(emailKey, memberId, {  
                variables  
            });

            return {  
                success: true,  
                emailKey,  
                memberId  
            };

        } catch (e) {  
            console.error("sendEmailByKey error:", e.message || e);  
            return {  
                success: false,  
                error: e.message || String(e),  
                emailKey,  
                memberId  
            };  
        }  
    }  
);

### Backend file evacuationConfig.web.js {#backend-file-evacuationconfig.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/evacuationConfig.web.js  
 \* Collection: EvacuationConfig (singleton)  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "EvacuationConfig";  
const SINGLETON\_KEY\_VALUE \= "default";

async function getSingletonRecord() {  
    const res \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY\_VALUE)  
        .limit(1)  
        .find();

    return res.items\[0\];  
}

export const getEvacuationConfig \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await getSingletonRecord();  
    }  
);

export const updateEvacuationConfig \= webMethod(  
    Permissions.Anyone,  
    async (updates) \=\> {  
        const current \= await getSingletonRecord();

        return await wixData.update(COLLECTION, {  
            ...current,  
            ...updates  
        });  
    }  
);

## 

### Backend file quotesDraft.web.js {#backend-file-quotesdraft.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
  backend/quotesDraft.web.js  
  Installer Engine  
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { Permissions, webMethod } from "wix-web-module";  
import wixData from "wix-data";  
import { round, safeNumber } from "backend/utils";

/\* \-------------------------------------------------  
   UPDATE QUOTE DRAFT (ADMIN ONLY)  
   \- Allowed only in draft-internal-review  
   \- Mutates QuoteLines  
   \- Recomputes totals  
\---------------------------------------------------\*/  
export const updateQuoteDraft \= webMethod(  
    Permissions.Admin,  
    async ({ quoteId, lines }) \=\> {

        if (\!quoteId) {  
            throw new Error("Missing quoteId");  
        }

        if (\!Array.isArray(lines)) {  
            throw new Error("Invalid lines payload");  
        }

        /\* \------------------------------------------  
           Load quote  
        \-------------------------------------------\*/  
        const quote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        if (\!quote) {  
            throw new Error("Quote not found");  
        }

        if (quote.status \!== "draft-internal-review") {  
            throw new Error("Quote is not editable in its current status");  
        }

        /\* \------------------------------------------  
           Update lines  
        \-------------------------------------------\*/  
        let totalNet \= 0;  
        let totalVat \= 0;  
        let totalGross \= 0;

        for (const l of lines) {  
            if (\!l.lineId) continue;

            const quantity \= safeNumber(l.quantity);  
            const unitPrice \= safeNumber(l.unitPrice);  
            const vatRate \= safeNumber(l.vatRate);

            const lineNet \= round(quantity \* unitPrice);  
            const lineVat \= round(lineNet \* vatRate / 100);  
            const lineGross \= round(lineNet \+ lineVat);

            await wixData.update("QuoteLines", {  
                \_id: l.lineId,  
                quantity,  
                unitPrice,  
                vatRate,  
                lineNet,  
                lineVat,  
                lineGross  
            });

            totalNet \+= lineNet;  
            totalVat \+= lineVat;  
            totalGross \+= lineGross;  
        }

        totalNet \= round(totalNet);  
        totalVat \= round(totalVat);  
        totalGross \= round(totalGross);

        /\* \------------------------------------------  
           Update quote totals  
        \-------------------------------------------\*/  
        const updatedQuote \= await wixData.update("Quotes", {  
            \_id: quoteId,  
            totalNet,  
            totalVat,  
            totalGross  
        });

        return {  
            totalNet: updatedQuote.totalNet,  
            totalVat: updatedQuote.totalVat,  
            totalGross: updatedQuote.totalGross  
        };  
    }  
);

### Backend file gepsQuotes.web.js {#backend-file-gepsquotes.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/gepsQuotes.web.js  
 \* Create a GEPS project \+ draft quote  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { Permissions, webMethod } from "wix-web-module";  
import wixData from "wix-data";  
import { getAppSettings } from "backend/appSettings.web";

/\*\*  
 \* PUBLIC API  
 \*  
 \* Called from frontend with:  
 \*   { memberId, calculationData }  
 \*  
 \* \- memberId: Wix member \_id  
 \* \- calculationData:  
 \*      {  
 \*        type: "CALCULATION\_DATA",  
 \*        typedAddress,  
 \*        lat,  
 \*        lng,  
 \*        structured: {  
 \*          area,  
 \*          mainLength,  
 \*          crossLength,  
 \*          totalBSTR,  
 \*          totalGEPS,  
 \*          gepsMin,  
 \*          gepsMax,  
 \*          unit  
 \*        }  
 \*      }  
 \*/  
export const createQuoteFromGeps \= webMethod(  
    Permissions.SiteMember,  
    async ({ memberId, calculationData }) \=\> {

        if (\!memberId) {  
            throw new Error("Missing memberId");  
        }

        if (\!calculationData || calculationData.type \!== "CALCULATION\_DATA") {  
            throw new Error("Invalid calculationData payload");  
        }

        // 1\. Resolve client from memberId (canonical: primaryUser)  
        const clientRes \= await wixData.query("Clients")  
            .eq("primaryUser", memberId)  
            .limit(1)  
            .find();

        if (clientRes.items.length \=== 0\) {  
            throw new Error("Client not found for this memberId");  
        }

        const clientId \= clientRes.items\[0\].\_id;

        // 2\. Create GEPS project  
        const projectId \= await createProjectFromGeps(clientId, calculationData);

        // 3\. Create draft quote linked to this project  
        const quoteId \= await createDraftQuote(clientId, projectId);

        return { quoteId, projectId, clientId };  
    }  
);

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \*  INTERNAL HELPERS  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

/\*\*  
 \* Creates a Project record with GEPS configuration data.  
 \*  
 \* Collection: Projects  
 \*/  
async function createProjectFromGeps(clientId, calculationData) {  
    const { typedAddress, lat, lng, structured \= {} } \= calculationData;  
    const now \= new Date();

    const project \= {  
        client: clientId,

        addressText: typedAddress || null,  
        latitude: lat ?? null,  
        longitude: lng ?? null,

        gepsArea: structured.area ?? null,  
        gepsMainLength: structured.mainLength ?? null,  
        gepsCrossLength: structured.crossLength ?? null,  
        gepsTotalBstr: structured.totalBSTR ?? null,  
        gepsTotalGeps: structured.totalGEPS ?? null,  
        gepsMin: structured.gepsMin ?? null,  
        gepsMax: structured.gepsMax ?? null,  
        gepsUnit: structured.unit ?? null,

        type: "GEPS",  
        status: "draft",

        gepsConfig: structured,

        createdAt: now,  
        updatedAt: now  
    };

    const inserted \= await wixData.insert("Projects", project);  
    return inserted.\_id;  
}

/\*\*  
 \* Creates a draft quote for a GEPS project.  
 \*  
 \* Collection: Quotes  
 \*/  
async function createDraftQuote(clientId, projectId) {  
    const now \= new Date();  
    const settings \= await getAppSettings();  
    const currency \= settings.defaultCurrency || "CHF";

    const quote \= {  
        project: projectId,  
        client: clientId,

        pricingProfile: null,  
        versionNumber: 1,  
        parentQuote: null,

        status: "draft-internal-review",  
        language: "fr",  
        currency,

        discountGroupAmount: 0,  
        discountPromotionAmount: 0,  
        discountGoodwillAmount: 0,  
        customDepositPercent: null,

        totalNet: 0,  
        totalVat: 0,  
        totalGross: 0,

        validUntil: null,

        sentAt: null,  
        acceptedAt: null,  
        rejectedAt: null,  
        acceptanceIp: null,  
        acceptanceUser: null,  
        signatureImageBase64: null  
    };

    const inserted \= await wixData.insert("Quotes", quote);  
    return inserted.\_id;  
}

### Backend file gepsUnitPricing.web.js {#backend-file-gepsunitpricing.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/gepsUnitPricing.web.js  
 \* Collection: GepsUnitPricing (singleton)  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "GepsUnitPricing";  
const SINGLETON\_KEY\_VALUE \= "default";

async function getSingletonRecord() {  
    const res \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY\_VALUE)  
        .limit(1)  
        .find();

    return res.items\[0\];  
}

export const getGepsUnitPricing \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await getSingletonRecord();  
    }  
);

export const updateGepsUnitPricing \= webMethod(  
    Permissions.Anyone,  
    async (updates) \=\> {  
        const current \= await getSingletonRecord();

        return await wixData.update(COLLECTION, {  
            ...current,  
            ...updates  
        });  
    }  
);

### Backend file getInvoiceHtml.web.js {#backend-file-getinvoicehtml.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/getInvoiceHtml.web.js  
 \* Generate HTML for an invoice for PDF rendering  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";  
import { getAppSettings } from "backend/appSettings.web";

export const getInvoiceHtml \= webMethod(  
    Permissions.Admin,  
    async ({ invoiceId }) \=\> {

        if (\!invoiceId) {  
            throw new Error("Missing invoiceId");  
        }

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 1\. Load invoice  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const invoice \= await wixData.get("Invoices", invoiceId)  
            .catch(() \=\> null);

        if (\!invoice) {  
            throw new Error("Invoice not found");  
        }

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 2\. Load client (entity only)  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const client \= invoice.client  
            ? await wixData.get("Clients", invoice.client).catch(() \=\> ({}))  
            : {};

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 3\. Load global settings  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const settings \= await getAppSettings();

        const companyName \= settings.companyName || "";  
        const companyAddress \= settings.companyAddress || "";  
        const companyEmail \= settings.emailSenderAddress || "";  
        const companyPhone \= settings.companyPhone || "";

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 4\. Helpers  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        function fmtDate(d) {  
            if (\!d) return "";  
            return new Date(d).toLocaleDateString("fr-CH", {  
                year: "numeric",  
                month: "2-digit",  
                day: "2-digit"  
            });  
        }

        function fmtAmount(v) {  
            return Number(v || 0).toLocaleString("fr-CH", {  
                minimumFractionDigits: 2,  
                maximumFractionDigits: 2  
            });  
        }

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 5\. HTML  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const html \= \`  
\<\!DOCTYPE html\>  
\<html lang="fr"\>  
\<head\>  
\<meta charset="UTF-8" /\>  
\<title\>Invoice ${invoice.number || ""}\</title\>  
\<style\>  
    body { font-family: Arial, sans-serif; font-size: 13px; margin: 40px; }  
    h1 { font-size: 24px; margin-bottom: 10px; }  
    .section { margin-bottom: 25px; }  
    .label { font-weight: bold; }  
    table { width: 100%; border-collapse: collapse; margin-top: 15px; }  
    th, td { padding: 8px; border-bottom: 1px solid \#ccc; }  
    th { text-align: left; }  
    .total-row td { font-weight: bold; }  
\</style\>  
\</head\>

\<body\>

    \<h1\>Invoice ${invoice.number || ""}\</h1\>

    \<div class="section"\>  
        \<div class="label"\>${companyName}\</div\>  
        \<div\>${companyAddress}\</div\>  
        \<div\>${companyEmail}\</div\>  
        \<div\>${companyPhone}\</div\>  
    \</div\>

    \<div class="section"\>  
        \<div class="label"\>Issued to:\</div\>  
        \<div\>${client.name || ""}\</div\>  
    \</div\>

    \<div class="section"\>  
        \<div\>\<span class="label"\>Issued on:\</span\> ${fmtDate(invoice.issueDate)}\</div\>  
        \<div\>\<span class="label"\>Due date:\</span\> ${fmtDate(invoice.dueDate)}\</div\>  
        \<div\>\<span class="label"\>Type:\</span\> ${invoice.type || ""}\</div\>  
        \<div\>\<span class="label"\>Status:\</span\> ${invoice.status || ""}\</div\>  
    \</div\>

    \<div class="section"\>  
        \<table\>  
            \<tr\>\<th\>Description\</th\>\<th\>Amount\</th\>\</tr\>  
            \<tr\>  
                \<td\>Invoice total (net)\</td\>  
                \<td\>${fmtAmount(invoice.totalNet)}\</td\>  
            \</tr\>  
            \<tr\>  
                \<td\>VAT\</td\>  
                \<td\>${fmtAmount(invoice.totalVat)}\</td\>  
            \</tr\>  
            \<tr class="total-row"\>  
                \<td\>Total (gross)\</td\>  
                \<td\>${fmtAmount(invoice.totalGross)}\</td\>  
            \</tr\>  
        \</table\>  
    \</div\>

\</body\>  
\</html\>  
        \`;

        return html;  
    }  
);

### Backend file getOfferHtml.web.js {#backend-file-getofferhtml.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/getOfferHtml.web.js  
 \* Generate HTML for a quote (offer) for PDF rendering  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";  
import { getAppSettings } from "backend/appSettings.web";

export const getOfferHtml \= webMethod(  
    Permissions.Admin,  
    async ({ quoteId }) \=\> {

        if (\!quoteId) {  
            throw new Error("Missing quoteId");  
        }

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 1\. Load quote  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const quote \= await wixData.get("Quotes", quoteId)  
            .catch(() \=\> null);

        if (\!quote) {  
            throw new Error("Quote not found");  
        }

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 2\. Load client (entity only)  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const client \= quote.client  
            ? await wixData.get("Clients", quote.client).catch(() \=\> ({}))  
            : {};

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 3\. Load quote lines (canonical ref)  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const linesRes \= await wixData.query("QuoteLines")  
            .eq("quote", quoteId)  
            .ascending("positionIndex")  
            .find();

        const lines \= linesRes.items || \[\];

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 4\. Load global settings  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const settings \= await getAppSettings();

        const companyName \= settings.companyName || "";  
        const companyAddress \= settings.companyAddress || "";  
        const companyEmail \= settings.emailSenderAddress || "";  
        const companyPhone \= settings.companyPhone || "";

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 5\. Helpers  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        function fmtDate(d) {  
            if (\!d) return "";  
            return new Date(d).toLocaleDateString("fr-CH", {  
                year: "numeric",  
                month: "2-digit",  
                day: "2-digit"  
            });  
        }

        function fmtAmount(v) {  
            return Number(v || 0).toLocaleString("fr-CH", {  
                minimumFractionDigits: 2,  
                maximumFractionDigits: 2  
            });  
        }

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 6\. Build HTML for lines  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const linesHtml \= lines.map(l \=\> \`  
            \<tr\>  
                \<td\>${l.description || ""}\</td\>  
                \<td\>${fmtAmount(l.quantity)}\</td\>  
                \<td\>${fmtAmount(l.unitPrice)}\</td\>  
                \<td\>${fmtAmount(l.total)}\</td\>  
            \</tr\>  
        \`).join("");

        /\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
         \* 7\. Final HTML  
         \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
        const html \= \`  
\<\!DOCTYPE html\>  
\<html lang="fr"\>  
\<head\>  
\<meta charset="UTF-8" /\>  
\<title\>Offer ${quote.number || ""}\</title\>  
\<style\>  
    body { font-family: Arial, sans-serif; font-size: 13px; margin: 40px; }  
    h1 { font-size: 24px; margin-bottom: 10px; }  
    .section { margin-bottom: 25px; }  
    .label { font-weight: bold; }  
    table { width: 100%; border-collapse: collapse; margin-top: 15px; }  
    th, td { padding: 8px; border-bottom: 1px solid \#ccc; }  
    th { text-align: left; }  
    .total-row td { font-weight: bold; }  
\</style\>  
\</head\>

\<body\>

    \<h1\>Offer\</h1\>

    \<div class="section"\>  
        \<div class="label"\>${companyName}\</div\>  
        \<div\>${companyAddress}\</div\>  
        \<div\>${companyEmail}\</div\>  
        \<div\>${companyPhone}\</div\>  
    \</div\>

    \<div class="section"\>  
        \<div class="label"\>Issued to:\</div\>  
        \<div\>${client.name || ""}\</div\>  
    \</div\>

    \<div class="section"\>  
        \<div\>\<span class="label"\>Issued on:\</span\> ${fmtDate(quote.createdAt)}\</div\>  
        \<div\>\<span class="label"\>Status:\</span\> ${quote.status || ""}\</div\>  
        \<div\>\<span class="label"\>Currency:\</span\> ${quote.currency || ""}\</div\>  
    \</div\>

    \<div class="section"\>  
        \<table\>  
            \<tr\>  
                \<th\>Description\</th\>  
                \<th\>Qty\</th\>  
                \<th\>Unit\</th\>  
                \<th\>Total\</th\>  
            \</tr\>

            ${linesHtml}

            \<tr class="total-row"\>  
                \<td colspan="3"\>Subtotal\</td\>  
                \<td\>${fmtAmount(quote.totalNet)}\</td\>  
            \</tr\>  
            \<tr class="total-row"\>  
                \<td colspan="3"\>VAT\</td\>  
                \<td\>${fmtAmount(quote.totalVat)}\</td\>  
            \</tr\>  
            \<tr class="total-row"\>  
                \<td colspan="3"\>Total\</td\>  
                \<td\>${fmtAmount(quote.totalGross)}\</td\>  
            \</tr\>  
        \</table\>  
    \</div\>

\</body\>  
\</html\>  
        \`;

        return html;  
    }  
);

### Backend file invoices.web.js {#backend-file-invoices.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/invoices.web.js  
 \* Installer Engine v1.4  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixData from "wix-data";  
import { Permissions, webMethod } from "wix-web-module";  
import { sendEmailByKey } from "backend/emailDispatcher.web";  
import { getAppSettings } from "backend/appSettings.web";

/\* \------------------------------------  
   Helpers  
\------------------------------------ \*/  
async function resolveMemberIdFromClient(clientId) {  
    if (\!clientId) return null;

    const client \= await wixData.get("Clients", clientId).catch(() \=\> null);  
    if (\!client || \!client.primaryUser) return null;

    return client.primaryUser;  
}

/\* \------------------------------------  
   Create invoice from signed quote  
\------------------------------------ \*/  
export const createInvoiceFromQuote \= webMethod(  
    Permissions.Admin,  
    async ({ quoteId }) \=\> {  
        if (\!quoteId) throw new Error("Missing quoteId");

        /\* \------------------------------------  
           Load and validate quote  
        \------------------------------------ \*/  
        const quote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        if (\!quote) throw new Error("Quote not found");

        if (quote.status \!== "signed") {  
            throw new Error("Only signed quotes can generate invoices");  
        }

        /\* \------------------------------------  
           Create invoice snapshot  
        \------------------------------------ \*/  
        const invoice \= {  
            quote: quote.\_id,  
            client: quote.client,  
            project: quote.project,

            status: "issued",  
            issuedAt: new Date(),  
            dueDate: quote.dueDate || null,

            totalNet: quote.totalNet,  
            totalVat: quote.totalVat,  
            totalGross: quote.totalGross,

            reminderLevel: 0  
        };

        const savedInvoice \= await wixData.insert("Invoices", invoice);

        /\* \------------------------------------  
           Clone QuoteLines \-\> InvoiceLines  
           (canonical field: label)  
        \------------------------------------ \*/  
        const quoteLinesRes \= await wixData.query("QuoteLines")  
            .eq("quote", quote.\_id)  
            .ascending("sortOrder")  
            .find();

        for (const ql of quoteLinesRes.items) {  
            await wixData.insert("InvoiceLines", {  
                invoice: savedInvoice.\_id,  
                sortOrder: ql.sortOrder,

                label: ql.label,

                quantity: ql.quantity,  
                unitNet: ql.unitNet,  
                lineNet: ql.lineNet,  
                lineVat: ql.lineVat,  
                lineGross: ql.lineGross  
            });  
        }

        /\* \------------------------------------  
           Email invoice to client (member)  
        \------------------------------------ \*/  
        const memberId \= await resolveMemberIdFromClient(savedInvoice.client);  
        if (\!memberId) {  
            throw new Error("Unable to resolve member for invoice email");  
        }

        const settings \= await getAppSettings();  
        const baseUrl \= (settings.companyWebsite || "").replace(/\\/$/, "");  
        const pdfUrl \= \`${baseUrl}/pdf-invoice?invoiceId=${savedInvoice.\_id}\`;

        await sendEmailByKey(  
            "emailIdInvoiceIssued",  
            memberId,  
            {  
                invoiceNumber: savedInvoice.number || savedInvoice.\_id,  
                invoiceAmount: savedInvoice.totalGross,  
                dueDate: savedInvoice.dueDate,  
                invoicePdfUrl: pdfUrl  
            }  
        );

        return {  
            ok: true,  
            invoiceId: savedInvoice.\_id  
        };  
    }  
);

### Backend file markInvoiceAsPaid.web.js {#backend-file-markinvoiceaspaid.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/markInvoiceAsPaid.web.js  
 \* Installer Engine v1.4  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixData from "wix-data";  
import { Permissions, webMethod } from "wix-web-module";  
import { sendEmailByKey } from "backend/emailDispatcher.web";  
import { getAppSettings } from "backend/appSettings.web";

/\* \------------------------------------  
   Helpers  
\------------------------------------ \*/  
async function resolveMemberIdFromClient(clientId) {  
    if (\!clientId) return null;

    const client \= await wixData.get("Clients", clientId).catch(() \=\> null);  
    if (\!client || \!client.primaryUser) return null;

    return client.primaryUser;  
}

/\* \------------------------------------  
   Mark invoice as paid  
\------------------------------------ \*/  
export const markInvoiceAsPaid \= webMethod(  
    Permissions.Admin,  
    async ({ invoiceId, paidAt }) \=\> {  
        if (\!invoiceId) throw new Error("Missing invoiceId");

        const invoice \= await wixData.get("Invoices", invoiceId).catch(() \=\> null);  
        if (\!invoice) throw new Error("Invoice not found");

        if (invoice.status \=== "paid") {  
            return { ok: true };  
        }

        invoice.status \= "paid";  
        invoice.paidAt \= paidAt ? new Date(paidAt) : new Date();

        const updatedInvoice \= await wixData.update("Invoices", invoice);

        const settings \= await getAppSettings();

        /\* \------------------------------------  
           Notify client (member)  
        \------------------------------------ \*/  
        const memberId \= await resolveMemberIdFromClient(updatedInvoice.client);  
        if (memberId) {  
            await sendEmailByKey(  
                "emailIdInvoicePaid",  
                memberId,  
                {  
                    invoiceNumber: updatedInvoice.number || updatedInvoice.\_id,  
                    invoiceAmount: updatedInvoice.totalGross,  
                    paidAt: updatedInvoice.paidAt  
                }  
            );  
        }

        /\* \------------------------------------  
           Notify admin (optional)  
        \------------------------------------ \*/  
        if (settings?.adminMemberId) {  
            await sendEmailByKey(  
                "emailIdInvoicePaidAdmin",  
                settings.adminMemberId,  
                {  
                    invoiceNumber: updatedInvoice.number || updatedInvoice.\_id,  
                    invoiceAmount: updatedInvoice.totalGross,  
                    paidAt: updatedInvoice.paidAt  
                }  
            );  
        }

        return {  
            ok: true,  
            invoiceId: updatedInvoice.\_id  
        };  
    }  
);

### Backend file pricingProfiles.web.js {#backend-file-pricingprofiles.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/pricingProfiles.web.js  
 \* Pricing profile management (singleton)  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "PricingProfiles";  
const SINGLETON\_KEY \= "default";

async function loadProfile() {  
    const res \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY)  
        .limit(1)  
        .find();

    if (res.items.length \> 0\) {  
        return res.items\[0\];  
    }

    return await wixData.insert(COLLECTION, {  
        key: SINGLETON\_KEY  
    });  
}

export const getPricingProfile \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await loadProfile();  
    }  
);

export const updatePricingProfile \= webMethod(  
    Permissions.Anyone,  
    async ({ updates } \= {}) \=\> {

        const existing \= await loadProfile();

        return await wixData.update(COLLECTION, {  
            ...existing,  
            ...updates,  
            key: SINGLETON\_KEY  
        });  
    }  
);

### Backend file quotes.web.js {#backend-file-quotes.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
  backend/quotes.web.js  
  Installer Engine  
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import { Permissions, webMethod } from "wix-web-module";  
import wixData from "wix-data";

import { getAppSettings } from "backend/appSettings.web";  
import { sendEmailByKey } from "backend/emailDispatcher.web";

/\* \-------------------------------------------------  
   UPDATE QUOTE DRAFT  
\---------------------------------------------------\*/  
export const updateQuoteDraft \= webMethod(  
    Permissions.Admin,  
    async ({ quoteId, lines }) \=\> {

        if (\!quoteId) throw new Error("Missing quoteId");  
        if (\!Array.isArray(lines)) throw new Error("Lines must be an array");

        const quote \= await wixData.get("Quotes", quoteId);  
        if (\!quote) throw new Error("Quote not found");

        if (quote.status \!== "draft-internal-review") {  
            throw new Error("Cannot modify a quote that is not in internal draft");  
        }

        let totalNet \= 0;  
        let totalVat \= 0;  
        let totalGross \= 0;

        for (const line of lines) {  
            const { lineId, quantity, unitPrice, vatRate } \= line;

            const ql \= await wixData.get("QuoteLines", lineId);  
            if (\!ql) continue;

            ql.quantity \= Number(quantity) || 0;  
            ql.unitPrice \= Number(unitPrice) || 0;  
            ql.vatRate \= Number(vatRate) || 0;

            const net \= ql.quantity \* ql.unitPrice;  
            const vat \= net \* (ql.vatRate / 100);  
            const gross \= net \+ vat;

            ql.lineNet \= net;  
            ql.lineVat \= vat;  
            ql.lineGross \= gross;

            await wixData.update("QuoteLines", ql);

            totalNet \+= net;  
            totalVat \+= vat;  
            totalGross \+= gross;  
        }

        quote.totalNet \= totalNet;  
        quote.totalVat \= totalVat;  
        quote.totalGross \= totalGross;

        await wixData.update("Quotes", quote);

        return { totalNet, totalVat, totalGross };  
    }  
);

/\* \-------------------------------------------------  
   SEND QUOTE TO CUSTOMER  
\---------------------------------------------------\*/  
export const sendQuoteToCustomer \= webMethod(  
    Permissions.Admin,  
    async ({ quoteId }) \=\> {

        if (\!quoteId) throw new Error("Missing quoteId");

        const quote \= await wixData.get("Quotes", quoteId);  
        if (\!quote) throw new Error("Quote not found");

        const settings \= await getAppSettings();  
        const validityDays \= Number(settings.defaultQuoteValidityDays) || 30;  
        const baseUrl \= (settings.companyWebsite || "").replace(/\\/$/, "");

        const now \= new Date();  
        const validUntil \= new Date(now);  
        validUntil.setDate(now.getDate() \+ validityDays);

        const firstTimeSent \= \!quote.sentAt;

        quote.status \= "pending-customer";  
        quote.sentAt \= now;  
        quote.validUntil \= validUntil;

        const updatedQuote \= await wixData.update("Quotes", quote);

        /\* \-------------------------------------------------  
           CREATE SIGNATURE TOKEN (canonical)  
        \---------------------------------------------------\*/  
        const expiresAt \= new Date();  
        expiresAt.setDate(expiresAt.getDate() \+ 30);

        const signature \= await wixData.insert("Signatures", {  
            quote: quoteId,  
            used: false,  
            expiresAt  
        });

        const token \= signature.\_id;

        const signUrl  \= \`${baseUrl}/sign-offer?token=${token}\`;  
        const adminUrl \= \`${baseUrl}/quote-admin?quoteId=${quoteId}\`;

        /\* \-------------------------------------------------  
           EMAIL — customer (member)  
        \---------------------------------------------------\*/  
        await sendEmailByKey(  
            "emailIdQuoteSent",  
            updatedQuote.client,  
            {  
                quoteNumber: updatedQuote.number,  
                quoteTotal: updatedQuote.totalGross,  
                sentAt: updatedQuote.sentAt,  
                validUntil: updatedQuote.validUntil,  
                signUrl  
            }  
        );

        /\* \-------------------------------------------------  
           EMAIL — installer admin  
        \---------------------------------------------------\*/  
        if (settings.adminMemberId) {  
            await sendEmailByKey(  
                "emailIdQuoteSentAdmin",  
                settings.adminMemberId,  
                {  
                    quoteNumber: updatedQuote.number,  
                    quoteTotal: updatedQuote.totalGross,  
                    sentAt: updatedQuote.sentAt,  
                    validUntil: updatedQuote.validUntil,  
                    adminUrl  
                }  
            );  
        }

        /\* \-------------------------------------------------  
           EMAIL — first-time lead creation  
        \---------------------------------------------------\*/  
        if (firstTimeSent) {  
            await sendEmailByKey(  
                "emailIdLeadCreated",  
                updatedQuote.client,  
                {  
                    quoteNumber: updatedQuote.number  
                }  
            );  
        }

        return {  
            quoteId,  
            token,  
            status: updatedQuote.status,  
            sentAt: updatedQuote.sentAt,  
            validUntil: updatedQuote.validUntil  
        };  
    }  
);

### Backend file remindersScheduler.web.js {#backend-file-remindersscheduler.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/remindersScheduler.web.js  
 \* Invoice overdue reminder scheduler (v1.4)  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixData from "wix-data";  
import { getAppSettings } from "backend/appSettings.web";  
import { sendEmailByKey } from "backend/emailDispatcher.web";

/\*\*  
 \* Utility: returns a new date minus X days.  
 \*/  
function subtractDays(date, days) {  
    const d \= new Date(date.getTime());  
    d.setDate(d.getDate() \- days);  
    return d;  
}

/\*\*  
 \* Resolve memberId from a Client record (v1.4 canonical).  
 \* Invoices.client \-\> Clients.primaryUser \-\> PrivateMembersData (memberId)  
 \*/  
async function resolveMemberIdFromClientId(clientId) {  
    if (\!clientId) return null;

    const client \= await wixData.get("Clients", clientId).catch(() \=\> null);  
    if (\!client || \!client.primaryUser) return null;

    return client.primaryUser;  
}

/\*\*  
 \* Main scheduled job entry point.  
 \* Runs once every 24 hours.  
 \*/  
export async function runInvoiceReminders() {  
    const settings \= await getAppSettings();  
    const now \= new Date();

    const firstDelay \= Number(settings.invoiceReminderDays) || 0;  
    const lateDelay \= Number(settings.lateReminderDelayDays) || 0;  
    const interval \= Number(settings.lateReminderIntervalDays) || 0;

    const baseUrl \= (settings.companyWebsite || "").replace(/\\/$/, "");

    // Reminder 1  
    if (firstDelay \> 0\) {  
        await processLevel(1, firstDelay, now, baseUrl);  
    }

    // Reminder 2  
    if (lateDelay \> 0\) {  
        await processLevel(2, lateDelay, now, baseUrl);  
    }

    // Reminder 3  
    if (interval \> 0\) {  
        await processLevel(3, lateDelay \+ interval, now, baseUrl);  
    }  
}

/\*\*  
 \* Processes one reminder level.  
 \*  
 \* Applies to invoices where:  
 \* \- status \!== "paid"  
 \* \- reminderLevel \=== level \- 1  
 \* \- dueDate \< threshold  
 \*/  
async function processLevel(level, delayDays, now, baseUrl) {  
    const threshold \= subtractDays(now, delayDays);

    const res \= await wixData.query("Invoices")  
        .ne("status", "paid")  
        .eq("reminderLevel", level \- 1\)  
        .lt("dueDate", threshold)  
        .find();

    for (const inv of res.items) {  
        if (\!inv.dueDate) continue;

        // v1.4: sendEmailByKey expects memberId  
        const memberId \= await resolveMemberIdFromClientId(inv.client);  
        if (\!memberId) {  
            console.error("runInvoiceReminders: unable to resolve memberId for invoice", inv.\_id, "client", inv.client);  
            continue;  
        }

        const emailKey \=  
            level \=== 1 ? "emailIdInvoiceReminder1"  
          : level \=== 2 ? "emailIdInvoiceReminder2"  
          : "emailIdInvoiceReminder3";

        const pdfUrl \= \`${baseUrl}/pdf-invoice?invoiceId=${inv.\_id}\`;

        await sendEmailByKey(  
            emailKey,  
            memberId,  
            {  
                invoiceNumber: inv.number,  
                invoiceAmount: inv.totalGross,  
                dueDate: inv.dueDate,  
                invoicePdfUrl: pdfUrl  
            }  
        );

        // v1.4 permitted mutation: reminderLevel progression only  
        inv.reminderLevel \= level;  
        await wixData.update("Invoices", inv);  
    }  
}

### Backend file signQuote.web.js {#backend-file-signquote.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
  backend/signQuote.web.js  
  Installer Engine v1.4  
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import { Permissions, webMethod } from "wix-web-module";  
import wixData from "wix-data";  
import { sendEmailByKey } from "backend/emailDispatcher.web";  
import { getAppSettings } from "backend/appSettings.web";

const SIG\_COLLECTION \= "Signatures";  
const QUOTE\_COLLECTION \= "Quotes";  
const CLIENTS\_COLLECTION \= "Clients";  
const MEMBERS\_COLLECTION \= "PrivateMembersData";

/\* \-------------------------------------------------  
   HELPERS  
\---------------------------------------------------\*/  
async function getSignatureByToken(token) {  
    if (\!token) return null;

    // Canonical: token IS the Signature \_id  
    return await wixData.get(SIG\_COLLECTION, token).catch(() \=\> null);  
}

function isSigAlreadySigned(sig) {  
    return sig?.status \=== "signed" || \!\!sig?.signedAt;  
}

function isQuoteExpired(quote) {  
    if (\!quote?.validUntil) return false;  
    return new Date(quote.validUntil) \< new Date();  
}

/\* \-------------------------------------------------  
   VALIDATE SIGNATURE TOKEN  
\---------------------------------------------------\*/  
export const validateSignatureToken \= webMethod(  
    Permissions.Anyone,  
    async (token) \=\> {  
        if (\!token) throw new Error("Missing token");

        const sig \= await getSignatureByToken(token);  
        if (\!sig) throw new Error("Invalid signature link");

        if (isSigAlreadySigned(sig)) {  
            throw new Error("This link has already been used");  
        }

        const quote \= await wixData.get(QUOTE\_COLLECTION, sig.quote).catch(() \=\> null);  
        if (\!quote) throw new Error("Quote not found");

        if (isQuoteExpired(quote)) {  
            throw new Error("This quote has expired");  
        }

        return {  
            ok: true,  
            quoteId: sig.quote  
        };  
    }  
);

/\* \-------------------------------------------------  
   SIGN QUOTE  
\---------------------------------------------------\*/  
export const signQuote \= webMethod(  
    Permissions.Anyone,  
    async ({  
        token,  
        signerName,  
        signerEmail,  
        signatureImage,  
        ipAddress,  
        userAgent  
    }) \=\> {  
        if (\!token) throw new Error("Missing token");

        /\* \-------------------------------------------------  
           Load signature  
        \---------------------------------------------------\*/  
        const sig \= await getSignatureByToken(token);  
        if (\!sig) throw new Error("Invalid signature link");

        if (isSigAlreadySigned(sig)) {  
            throw new Error("This link has already been used");  
        }

        /\* \-------------------------------------------------  
           Load quote  
        \---------------------------------------------------\*/  
        const quote \= await wixData.get(QUOTE\_COLLECTION, sig.quote).catch(() \=\> null);  
        if (\!quote) throw new Error("Quote not found");

        if (isQuoteExpired(quote)) {  
            throw new Error("This quote has expired");  
        }

        if (\!quote.client) throw new Error("Quote has no client");

        /\* \-------------------------------------------------  
           Resolve client \+ member identity (canonical)  
        \---------------------------------------------------\*/  
        const client \= await wixData.get(CLIENTS\_COLLECTION, quote.client).catch(() \=\> null);  
        if (\!client || \!client.primaryUser) {  
            throw new Error("Unable to resolve client/member identity");  
        }

        const member \= await wixData.get(MEMBERS\_COLLECTION, client.primaryUser).catch(() \=\> null);  
        if (\!member) {  
            throw new Error("Unable to resolve member identity");  
        }

        const canonicalSignerName \= member.name || signerName || "";  
        const canonicalSignerEmail \= member.loginEmail || signerEmail || "";

        if (\!signatureImage) {  
            throw new Error("Missing signatureImage");  
        }

        /\* \-------------------------------------------------  
           Persist signature  
        \---------------------------------------------------\*/  
        const now \= new Date();

        sig.status \= "signed";  
        sig.signedAt \= now;  
        sig.signerName \= canonicalSignerName;  
        sig.signerEmail \= canonicalSignerEmail;  
        sig.ipAddress \= ipAddress || null;  
        sig.userAgent \= userAgent || null;  
        sig.signatureImageBase64 \= signatureImage;

        await wixData.update(SIG\_COLLECTION, sig);

        /\* \-------------------------------------------------  
           Update quote  
        \---------------------------------------------------\*/  
        quote.status \= "signed";  
        quote.acceptedAt \= now;  
        quote.acceptanceIp \= ipAddress || null;  
        quote.acceptanceUser \= userAgent || null;  
        quote.signatureImageBase64 \= signatureImage;

        const updatedQuote \= await wixData.update(QUOTE\_COLLECTION, quote);

        /\* \-------------------------------------------------  
           Emails  
        \---------------------------------------------------\*/  
        const settings \= await getAppSettings();

        await sendEmailByKey(  
            "emailIdQuoteSigned",  
            client.primaryUser,  
            {  
                signerName: canonicalSignerName,  
                signerEmail: canonicalSignerEmail,  
                quoteNumber: updatedQuote.quoteNumber || updatedQuote.number || updatedQuote.\_id,  
                quoteTotal: updatedQuote.totalGross,  
                signedAt: updatedQuote.acceptedAt  
            }  
        );

        if (settings?.adminMemberId) {  
            await sendEmailByKey(  
                "emailIdQuoteSignedAdmin",  
                settings.adminMemberId,  
                {  
                    signerName: canonicalSignerName,  
                    signerEmail: canonicalSignerEmail,  
                    quoteNumber: updatedQuote.quoteNumber || updatedQuote.number || updatedQuote.\_id,  
                    quoteTotal: updatedQuote.totalGross,  
                    signedAt: updatedQuote.acceptedAt  
                }  
            );  
        }

        return {  
            ok: true,  
            quoteId: updatedQuote.\_id  
        };  
    }  
);

## Frontend pages & code {#frontend-pages-&-code}

#### 

### Frontend Dashboard /business-settings {#frontend-dashboard-/business-settings}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Business settings  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import { getAppSettings, updateAppSettings } from "backend/appSettings.web";  
import { getDrillingConfig, updateDrillingConfig } from "backend/drillingConfig.web";  
import { getGepsUnitPricing, updateGepsUnitPricing } from "backend/gepsUnitPricing.web";  
import { getEvacuationConfig, updateEvacuationConfig } from "backend/evacuationConfig.web";  
import { getPricingProfile, updatePricingProfile } from "backend/pricingProfiles.web";

let appSettings;  
let drillingConfig;  
let gepsUnitPricing;  
let evacuationConfig;  
let pricingProfile;

/\* \-----------------------------  
   Helpers  
\------------------------------ \*/  
function num(v) {  
    const n \= Number(v);  
    return isNaN(n) ? null : n;  
}

function safeStr(v) {  
    return v \== null ? "" : String(v);  
}

function showConfirmation(selector) {  
    const el \= $w(selector);  
    if (\!el) return;  
    el.show();  
    setTimeout(() \=\> {  
        if (typeof el.hide \=== "function") el.hide();  
    }, 2500);  
}

function safeShow(selector) {  
    const el \= $w(selector);  
    if (el && typeof el.show \=== "function") el.show();  
}

function safeHide(selector) {  
    const el \= $w(selector);  
    if (el && typeof el.hide \=== "function") el.hide();  
}

function safeExpand(selector) {  
    const el \= $w(selector);  
    if (el && typeof el.expand \=== "function") el.expand();  
}

function safeCollapse(selector) {  
    const el \= $w(selector);  
    if (el && typeof el.collapse \=== "function") el.collapse();  
}

/\* \-----------------------------  
   Section toggles  
\------------------------------ \*/  
function openSection(sectionId, btnOpenId, btnCloseId) {  
    safeExpand(sectionId);  
    safeHide(btnOpenId);  
    safeShow(btnCloseId);  
}

function closeSection(sectionId, btnOpenId, btnCloseId) {  
    safeCollapse(sectionId);  
    safeHide(btnCloseId);  
    safeShow(btnOpenId);  
}

function bindSectionToggles() {  
    // Company  
    $w("\#btnOpenCompany").onClick(() \=\> openSection("\#sectionCompany", "\#btnOpenCompany", "\#btnCloseCompany"));  
    $w("\#btnCloseCompany").onClick(() \=\> closeSection("\#sectionCompany", "\#btnOpenCompany", "\#btnCloseCompany"));

    // Billing  
    $w("\#btnOpenBilling").onClick(() \=\> openSection("\#sectionBilling", "\#btnOpenBilling", "\#btnCloseBilling"));  
    $w("\#btnCloseBilling").onClick(() \=\> closeSection("\#sectionBilling", "\#btnOpenBilling", "\#btnCloseBilling"));

    // Emails  
    $w("\#btnOpenEmails").onClick(() \=\> openSection("\#sectionEmails", "\#btnOpenEmails", "\#btnCloseEmails"));  
    $w("\#btnCloseEmails").onClick(() \=\> closeSection("\#sectionEmails", "\#btnOpenEmails", "\#btnCloseEmails"));

    // Drilling  
    $w("\#btnOpenDrilling").onClick(() \=\> openSection("\#sectionDrilling", "\#btnOpenDrilling", "\#btnCloseDrilling"));  
    $w("\#btnCloseDrilling").onClick(() \=\> closeSection("\#sectionDrilling", "\#btnOpenDrilling", "\#btnCloseDrilling"));

    // Geps  
    $w("\#btnOpenGeps").onClick(() \=\> openSection("\#sectionGeps", "\#btnOpenGeps", "\#btnCloseGeps"));  
    $w("\#btnCloseGeps").onClick(() \=\> closeSection("\#sectionGeps", "\#btnOpenGeps", "\#btnCloseGeps"));

    // Evacuation  
    $w("\#btnOpenEvacuation").onClick(() \=\> openSection("\#sectionEvacuation", "\#btnOpenEvacuation", "\#btnCloseEvacuation"));  
    $w("\#btnCloseEvacuation").onClick(() \=\> closeSection("\#sectionEvacuation", "\#btnOpenEvacuation", "\#btnCloseEvacuation"));

    // Technical settings (section5)  
    $w("\#btnShowTechnicalSettings").onClick(() \=\> openSection("\#section5", "\#btnShowTechnicalSettings", "\#btnHideTechnicalSettings"));  
    $w("\#btnHideTechnicalSettings").onClick(() \=\> closeSection("\#section5", "\#btnShowTechnicalSettings", "\#btnHideTechnicalSettings"));  
}

/\* \-----------------------------  
   ON READY  
\------------------------------ \*/  
$w.onReady(async () \=\> {  
    // Default UI state (safe even if already set in the editor)  
    safeShow("\#btnOpenCompany"); safeHide("\#btnCloseCompany"); safeCollapse("\#sectionCompany");  
    safeShow("\#btnOpenBilling"); safeHide("\#btnCloseBilling"); safeCollapse("\#sectionBilling");  
    safeShow("\#btnOpenEmails"); safeHide("\#btnCloseEmails"); safeCollapse("\#sectionEmails");  
    safeShow("\#btnOpenGeps"); safeHide("\#btnCloseGeps"); safeCollapse("\#sectionGeps");  
    safeShow("\#btnOpenDrilling"); safeHide("\#btnCloseDrilling"); safeCollapse("\#sectionDrillling");  
    safeShow("\#btnOpenEvacuation"); safeHide("\#btnCloseEvacuation"); safeCollapse("\#sectionEvacuation");  
    safeShow("\#btnShowTechnicalSettings"); safeHide("\#btnHideTechnicalSettings"); safeCollapse("\#section5");

    bindSectionToggles();

    await Promise.all(\[  
        loadAppSettings(),  
        loadDrillingConfig(),  
        loadGepsUnitPricing(),  
        loadEvacuationConfig(),  
        loadPricingProfile()  
    \]);  
});

/\* \-----------------------------  
   Loaders  
\------------------------------ \*/  
async function loadAppSettings() {  
    appSettings \= await getAppSettings();

    $w("\#inputCompanyName").value \= safeStr(appSettings.companyName);  
    $w("\#inputCompanyLegalForm").value \= safeStr(appSettings.companyLegalForm);  
    $w("\#inputCompanyCapital").value \= safeStr(appSettings.companyCapital);  
    $w("\#inputCompanyLogoUrl").value \= safeStr(appSettings.companyLogoUrl);  
    $w("\#inputCompanyAddress").value \= safeStr(appSettings.companyAddress);  
    $w("\#inputCompanyPostalCode").value \= safeStr(appSettings.companyPostalCode);  
    $w("\#inputCompanyCity").value \= safeStr(appSettings.companyCity);  
    $w("\#inputCompanyCountry").value \= safeStr(appSettings.companyCountry);  
    $w("\#inputCompanyRegistration").value \= safeStr(appSettings.companyRegistration);  
    $w("\#inputCompanyVat").value \= safeStr(appSettings.companyVat);  
    $w("\#inputCompanyWebsite").value \= safeStr(appSettings.companyWebsite);  
    $w("\#inputCompanyPhone").value \= safeStr(appSettings.companyPhone);  
    $w("\#inputCompanyBankName").value \= safeStr(appSettings.companyBankName);  
    $w("\#inputCompanyBic").value \= safeStr(appSettings.companyBic);  
    $w("\#inputCompanyIban").value \= safeStr(appSettings.companyIban);  
    $w("\#inputCompanySignatureUrl").value \= safeStr(appSettings.companySignatureUrl);  
    $w("\#inputCompanyRcs").value \= safeStr(appSettings.companyRcs);  
    $w("\#inputCompanySiret").value \= safeStr(appSettings.companySiret);

    $w("\#inputEmailSenderName").value \= safeStr(appSettings.emailSenderName);  
    $w("\#inputEmailSenderAddress").value \= safeStr(appSettings.emailSenderAddress);  
    $w("\#inputEmailFooterLegal").value \= safeStr(appSettings.emailFooterLegal);

    $w("\#dropdownDefaultCurrency").value \= safeStr(appSettings.defaultCurrency);

    $w("\#inputStandardVatRate").value \= safeStr(appSettings.standardVatRate);  
    $w("\#inputDefaultHourlyRate").value \= safeStr(appSettings.defaultHourlyRate);  
    $w("\#inputDefaultDailyRate").value \= safeStr(appSettings.defaultDailyRate);  
    $w("\#inputTravelRateKm").value \= safeStr(appSettings.travelRateKm);  
    $w("\#inputMinimumProjectAmount").value \= safeStr(appSettings.minimumProjectAmount);  
    $w("\#inputDefaultDiscountRate").value \= safeStr(appSettings.defaultDiscountRate);  
    $w("\#inputDefaultQuoteValidityDays").value \= safeStr(appSettings.defaultQuoteValidityDays);  
    $w("\#inputDefaultPaymentTermsDays").value \= safeStr(appSettings.defaultPaymentTermsDays);  
    $w("\#inputDefaultInvoiceGracePeriodDays").value \= safeStr(appSettings.defaultInvoiceGracePeriodDays);  
    $w("\#inputQuoteExpirationReminderDays").value \= safeStr(appSettings.quoteExpirationReminderDays);  
    $w("\#inputInvoiceReminderDays").value \= safeStr(appSettings.invoiceReminderDays);  
    $w("\#inputLateReminderDelayDays").value \= safeStr(appSettings.lateReminderDelayDays);  
    $w("\#inputLateReminderIntervalDays").value \= safeStr(appSettings.lateReminderIntervalDays);  
    $w("\#inputLateReminderLevels").value \= safeStr(appSettings.lateReminderLevels);  
    $w("\#inputLateFeeAnnualRate").value \= safeStr(appSettings.lateFeeAnnualRate);  
    $w("\#inputLateFeeFixedCharge").value \= safeStr(appSettings.lateFeeFixedCharge);  
    $w("\#inputInvoiceLabel").value \= safeStr(appSettings.invoiceLabel);  
    $w("\#inputQuoteLabel").value \= safeStr(appSettings.quoteLabel);

    // Missing AppSettings fields (requested)  
    $w("\#webhookUrl").value \= safeStr(appSettings.webhookUrl);  
    $w("\#systemMode").value \= safeStr(appSettings.systemMode);

    $w("\#checkboxLateFeeFixedChargeEnabled").checked \= \!\!appSettings.lateFeeFixedChargeEnabled;  
    $w("\#checkboxAutoSendQuoteOnStatusChange").checked \= \!\!appSettings.autoSendQuoteOnStatusChange;  
    $w("\#checkboxAutoSendInvoiceOnCreation").checked \= \!\!appSettings.autoSendInvoiceOnCreation;  
    $w("\#checkboxAutoSendInvoiceLateReminders").checked \= \!\!appSettings.autoSendInvoiceLateReminders;  
    $w("\#checkboxApplyLateFeesAutomatically").checked \= \!\!appSettings.applyLateFeesToInvoiceAutomatically;  
}

async function loadDrillingConfig() {  
    drillingConfig \= await getDrillingConfig();

    $w("\#globalWearPerMeter").value \= safeStr(drillingConfig.globalWearPerMeter);  
    $w("\#augerWearCoefficient").value \= safeStr(drillingConfig.augerWearCoefficient);  
    $w("\#headWearCoefficient").value \= safeStr(drillingConfig.headWearCoefficient);  
}

async function loadGepsUnitPricing() {  
    gepsUnitPricing \= await getGepsUnitPricing();

    $w("\#unitPriceBooster").value \= safeStr(gepsUnitPricing.unitPriceBooster);  
    $w("\#unitPrice150cm").value \= safeStr(gepsUnitPricing.unitPrice150Cm);  
    $w("\#unitPrice3m").value \= safeStr(gepsUnitPricing.unitPrice3M);  
    $w("\#unitPrice6m").value \= safeStr(gepsUnitPricing.unitPrice6M);  
    $w("\#unitPrice12m").value \= safeStr(gepsUnitPricing.unitPrice12M);  
    $w("\#unitPriceCaps").value \= safeStr(gepsUnitPricing.unitPriceCaps);  
}

async function loadEvacuationConfig() {  
    evacuationConfig \= await getEvacuationConfig();

    $w("\#gepsDiameterMm").value \= safeStr(evacuationConfig.gepsDiameterMm);  
    $w("\#gepsRadiusMm").value \= safeStr(evacuationConfig.gepsRadiusMm);  
    $w("\#soilDensityTPerM3").value \= safeStr(evacuationConfig.soilDensityTPerM3);  
    $w("\#wheelbarrowVolumeL").value \= safeStr(evacuationConfig.wheelbarrowVolumeL);  
    $w("\#timePerWheelbarrowMin").value \= safeStr(evacuationConfig.timePerWheelbarrowMin);  
    $w("\#swellingFactor").value \= safeStr(evacuationConfig.swellingFactor);  
    $w("\#excavationCostPerM3").value \= safeStr(evacuationConfig.excavationCostPerM3);  
    $w("\#backfillCostPerM3").value \= safeStr(evacuationConfig.backfillCostPerM3);  
    $w("\#gravelCostPerM3").value \= safeStr(evacuationConfig.gravelCostPerM3);  
    $w("\#pipeCostPerMeter").value \= safeStr(evacuationConfig.pipeCostPerMeter);  
    $w("\#evacuationDistanceM").value \= safeStr(evacuationConfig.evacuationDistanceM);  
}

async function loadPricingProfile() {  
    pricingProfile \= await getPricingProfile();

    $w("\#adminRate").value \= safeStr(pricingProfile.adminRate);  
    $w("\#prepRate").value \= safeStr(pricingProfile.prepRate);  
    $w("\#siteRate").value \= safeStr(pricingProfile.siteRate);  
    $w("\#finishRate").value \= safeStr(pricingProfile.finishRate);  
    $w("\#defaultMarkup").value \= safeStr(pricingProfile.defaultMarkup);  
}

/\* \-----------------------------  
   Save handlers  
\------------------------------ \*/  
export function btnSaveCompany\_click() {  
    updateAppSettings({  
        ...appSettings,  
        companyName: $w("\#inputCompanyName").value,  
        companyLegalForm: $w("\#inputCompanyLegalForm").value,  
        companyCapital: $w("\#inputCompanyCapital").value,  
        companyLogoUrl: $w("\#inputCompanyLogoUrl").value,  
        companyAddress: $w("\#inputCompanyAddress").value,  
        companyPostalCode: $w("\#inputCompanyPostalCode").value,  
        companyCity: $w("\#inputCompanyCity").value,  
        companyCountry: $w("\#inputCompanyCountry").value,  
        companyRegistration: $w("\#inputCompanyRegistration").value,  
        companyVat: $w("\#inputCompanyVat").value,  
        companyWebsite: $w("\#inputCompanyWebsite").value,  
        companyPhone: $w("\#inputCompanyPhone").value,  
        companyBankName: $w("\#inputCompanyBankName").value,  
        companyBic: $w("\#inputCompanyBic").value,  
        companyIban: $w("\#inputCompanyIban").value,  
        companySignatureUrl: $w("\#inputCompanySignatureUrl").value,  
        companyRcs: $w("\#inputCompanyRcs").value,  
        companySiret: $w("\#inputCompanySiret").value,

        emailSenderName: $w("\#inputEmailSenderName").value,  
        emailSenderAddress: $w("\#inputEmailSenderAddress").value,  
        emailFooterLegal: $w("\#inputEmailFooterLegal").value,

        defaultCurrency: $w("\#dropdownDefaultCurrency").value,

        standardVatRate: num($w("\#inputStandardVatRate").value),  
        defaultHourlyRate: num($w("\#inputDefaultHourlyRate").value),  
        defaultDailyRate: num($w("\#inputDefaultDailyRate").value),  
        travelRateKm: num($w("\#inputTravelRateKm").value),  
        minimumProjectAmount: num($w("\#inputMinimumProjectAmount").value),  
        defaultDiscountRate: num($w("\#inputDefaultDiscountRate").value),  
        defaultQuoteValidityDays: num($w("\#inputDefaultQuoteValidityDays").value),  
        defaultPaymentTermsDays: num($w("\#inputDefaultPaymentTermsDays").value),  
        defaultInvoiceGracePeriodDays: num($w("\#inputDefaultInvoiceGracePeriodDays").value),  
        quoteExpirationReminderDays: num($w("\#inputQuoteExpirationReminderDays").value),  
        invoiceReminderDays: num($w("\#inputInvoiceReminderDays").value),  
        lateReminderDelayDays: num($w("\#inputLateReminderDelayDays").value),  
        lateReminderIntervalDays: num($w("\#inputLateReminderIntervalDays").value),

        // Missing AppSettings fields (requested)  
        lateReminderLevels: $w("\#inputLateReminderLevels").value,  
        webhookUrl: $w("\#webhookUrl").value,  
        systemMode: $w("\#systemMode").value,

        lateFeeAnnualRate: num($w("\#inputLateFeeAnnualRate").value),  
        lateFeeFixedCharge: num($w("\#inputLateFeeFixedCharge").value),

        lateFeeFixedChargeEnabled: $w("\#checkboxLateFeeFixedChargeEnabled").checked,  
        autoSendQuoteOnStatusChange: $w("\#checkboxAutoSendQuoteOnStatusChange").checked,  
        autoSendInvoiceOnCreation: $w("\#checkboxAutoSendInvoiceOnCreation").checked,  
        autoSendInvoiceLateReminders: $w("\#checkboxAutoSendInvoiceLateReminders").checked,  
        applyLateFeesToInvoiceAutomatically: $w("\#checkboxApplyLateFeesAutomatically").checked  
    }).then((r) \=\> {  
        appSettings \= r;  
        showConfirmation("\#confirmCompany");  
    });  
}

export function btnSaveDrilling\_click() {  
    updateDrillingConfig({  
        globalWearPerMeter: num($w("\#globalWearPerMeter").value),  
        augerWearCoefficient: num($w("\#augerWearCoefficient").value),  
        headWearCoefficient: num($w("\#headWearCoefficient").value)  
    }).then((r) \=\> {  
        drillingConfig \= r;  
        showConfirmation("\#confirmDrilling");  
    });  
}

export function btnSaveGeps\_click() {  
    updateGepsUnitPricing({  
        unitPriceBooster: num($w("\#unitPriceBooster").value),  
        unitPrice150Cm: num($w("\#unitPrice150cm").value),  
        unitPrice3M: num($w("\#unitPrice3m").value),  
        unitPrice6M: num($w("\#unitPrice6m").value),  
        unitPrice12M: num($w("\#unitPrice12m").value),  
        unitPriceCaps: num($w("\#unitPriceCaps").value)  
    }).then((r) \=\> {  
        gepsUnitPricing \= r;  
        showConfirmation("\#confirmGeps");  
    });  
}

export function btnSaveEvacuation\_click() {  
    updateEvacuationConfig({  
        gepsDiameterMm: num($w("\#gepsDiameterMm").value),  
        gepsRadiusMm: num($w("\#gepsRadiusMm").value),  
        soilDensityTPerM3: num($w("\#soilDensityTPerM3").value),  
        wheelbarrowVolumeL: num($w("\#wheelbarrowVolumeL").value),  
        timePerWheelbarrowMin: num($w("\#timePerWheelbarrowMin").value),  
        swellingFactor: num($w("\#swellingFactor").value),  
        excavationCostPerM3: num($w("\#excavationCostPerM3").value),  
        backfillCostPerM3: num($w("\#backfillCostPerM3").value),  
        gravelCostPerM3: num($w("\#gravelCostPerM3").value),  
        pipeCostPerMeter: num($w("\#pipeCostPerMeter").value),  
        evacuationDistanceM: num($w("\#evacuationDistanceM").value)  
    }).then((r) \=\> {  
        evacuationConfig \= r;  
        showConfirmation("\#confirmEvacuation");  
    });  
}

export function btnSaveRates\_click() {  
    updatePricingProfile({  
        updates: {  
            adminRate: num($w("\#adminRate").value),  
            prepRate: num($w("\#prepRate").value),  
            siteRate: num($w("\#siteRate").value),  
            finishRate: num($w("\#finishRate").value),  
            defaultMarkup: num($w("\#defaultMarkup").value)  
        }  
    }).then((r) \=\> {  
        pricingProfile \= r;  
        showConfirmation("\#confirmRates");  
    });  
}

### Frontend Dashboard /back-office {#frontend-dashboard-/back-office}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Back office  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixData from "wix-data";  
import wixLocation from "wix-location";

const clientCache \= {};

/\* \---------------------------------  
   INIT  
\-----------------------------------\*/  
$w.onReady(() \=\> {  
    loadQuotes();  
    loadSignedQuotes();  
    loadInvoices();

    $w("\#dropdownQuotesSort").onChange(loadQuotes);  
    $w("\#dropdownSignedQuotesSort").onChange(loadSignedQuotes);  
    $w("\#dropdownInvoicesSort").onChange(loadInvoices);  
});

/\* \---------------------------------  
   Helper: client display name  
   (Prefer Members/FullData via client.primaryUser)  
\-----------------------------------\*/  
async function getClientDisplayName(clientId) {  
    if (\!clientId) return "";  
    if (clientCache\[clientId\]) return clientCache\[clientId\];

    try {  
        const client \= await wixData.get("Clients", clientId);

        // Preferred: resolve from Members/FullData  
        if (client.primaryUser) {  
            try {  
                const res \= await wixData.query("Members/FullData")  
                    .eq("\_id", client.primaryUser)  
                    .limit(1)  
                    .find();

                const memberName \= res.items\[0\]?.name;  
                if (memberName) {  
                    clientCache\[clientId\] \= memberName;  
                    return memberName;  
                }  
            } catch (\_) {  
                // fallback below  
            }  
        }

        const fullName \= \`${client.firstName || ""} ${client.lastName || ""}\`.trim();  
        const result \= fullName || client.companyName || client.email || "";  
        clientCache\[clientId\] \= result;  
        return result;  
    } catch (e) {  
        return "";  
    }  
}

/\* \---------------------------------  
   A. LOAD QUOTES (not signed)  
\-----------------------------------\*/  
async function loadQuotes() {  
    const sortValue \= $w("\#dropdownQuotesSort").value;

    let query \= wixData.query("Quotes")  
        .ne("status", "signed");

    query \= applySorting(query, sortValue, {  
        amountField: "totalGross",  
        dateField: "\_createdDate"  
    });

    const results \= await query.find();  
    $w("\#repeaterQuotes").data \= results.items;

    $w("\#repeaterQuotes").onItemReady(($item, item) \=\> {  
        $item("\#textQuoteId").text \= item.quoteNumber || item.\_id;

        $item("\#textQuoteClientName").text \= "";  
        if (item.client) {  
            getClientDisplayName(item.client).then(name \=\> {  
                if ($item("\#textQuoteClientName")) {  
                    $item("\#textQuoteClientName").text \= name;  
                }  
            });  
        }

        $item("\#textQuoteAmount").text \= formatAmount(item.totalGross);  
        $item("\#textQuoteStatus").text \= item.status || "";

        $item("\#btnOpenQuote").onClick(() \=\> {  
            wixLocation.to(\`/pdf-offer?quoteId=${item.\_id}\`);  
        });  
    });  
}

/\* \---------------------------------  
   B. LOAD SIGNED QUOTES  
\-----------------------------------\*/  
async function loadSignedQuotes() {  
    const sortValue \= $w("\#dropdownSignedQuotesSort").value;

    let query \= wixData.query("Quotes")  
        .eq("status", "signed");

    query \= applySorting(query, sortValue, {  
        amountField: "totalGross",  
        dateField: "signedAt"  
    });

    const results \= await query.find();  
    $w("\#repeaterSignedQuotes").data \= results.items;

    $w("\#repeaterSignedQuotes").onItemReady(($item, item) \=\> {  
        $item("\#textSignedOfferId").text \= item.quoteNumber || item.\_id;

        $item("\#textSignedOfferClientName").text \= "";  
        if (item.client) {  
            getClientDisplayName(item.client).then(name \=\> {  
                if ($item("\#textSignedOfferClientName")) {  
                    $item("\#textSignedOfferClientName").text \= name;  
                }  
            });  
        }

        $item("\#textSignedOfferDate").text \= formatDate(item.signedAt);

        $item("\#btnOpenSignedPdf").onClick(() \=\> {  
            wixLocation.to(\`/pdf-offer?quoteId=${item.\_id}\`);  
        });

        $item("\#btnOpenSignedDetails").onClick(() \=\> {  
            wixLocation.to(\`/quotes-and-invoices?quoteId=${item.\_id}\`);  
        });  
    });  
}

/\* \---------------------------------  
   C. LOAD INVOICES  
\-----------------------------------\*/  
async function loadInvoices() {  
    const sortValue \= $w("\#dropdownInvoicesSort").value;

    let query \= wixData.query("Invoices");

    query \= applySorting(query, sortValue, {  
        amountField: "totalGross",  
        dateField: "issueDate"  
    });

    const results \= await query.find();  
    $w("\#repeaterInvoices").data \= results.items;

    $w("\#repeaterInvoices").onItemReady(($item, item) \=\> {  
        $item("\#textInvoiceId").text \= item.number || item.\_id;

        $item("\#textInvoiceClient").text \= "";  
        const clientId \= item.client;  
        if (clientId) {  
            getClientDisplayName(clientId).then(name \=\> {  
                if ($item("\#textInvoiceClient")) {  
                    $item("\#textInvoiceClient").text \= name;  
                }  
            });  
        }

        $item("\#textInvoiceAmount").text \= formatAmount(item.totalGross);  
        $item("\#textInvoiceStatus").text \= item.status || "";

        // Back-office: direct access to PDFs  
        $item("\#btnOpenInvoicePdf").onClick(() \=\> {  
            wixLocation.to(\`/pdf-invoice?invoiceId=${item.\_id}\`);  
        });  
    });  
}

/\* \---------------------------------  
   SORTING  
\-----------------------------------\*/  
function applySorting(query, sortValue, { amountField, dateField }) {  
    switch (sortValue) {  
        case "amount-asc":  
            return query.ascending(amountField);  
        case "amount-desc":  
            return query.descending(amountField);  
        case "date-asc":  
            return query.ascending(dateField);  
        case "date-desc":  
            return query.descending(dateField);  
        default:  
            return query.descending(dateField);  
    }  
}

/\* \---------------------------------  
   HELPERS  
\-----------------------------------\*/  
function formatAmount(v) {  
    if (v \== null) return "";  
    const n \= Number(v);  
    if (isNaN(n)) return "";  
    return n.toFixed(2) \+ " CHF";  
}

function formatDate(v) {  
    if (\!v) return "";  
    return new Date(v).toLocaleDateString("fr-CH");  
}

### Frontend Dashboard /quotes-and-invoices {#frontend-dashboard-/quotes-and-invoices}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Quotes and Invoices  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixLocation from "wix-location";  
import wixUsers from "wix-users";  
import wixWindow from "wix-window";  
import wixData from "wix-data";

import { updateQuoteDraft } from "backend/quotesDraft.web";  
import { sendEmailByKey } from "backend/emailDispatcher.web";  
import { markInvoiceAsPaid } from "backend/markInvoiceAsPaid.web";  
import { getAppSettings } from "backend/appSettings.web";

/\* \---------------------------------------------------  
   STATE  
\-----------------------------------------------------\*/  
let quoteId \= null;  
let invoiceId \= null;

let currentQuote \= null;  
let currentInvoice \= null;  
let client \= null;

let appSettings \= null;  
let isAdmin \= false;  
let isInvoiceView \= false;

/\* \---------------------------------------------------  
   ON READY  
\-----------------------------------------------------\*/  
$w.onReady(async () \=\> {

    quoteId \= wixLocation.query.quoteId || null;  
    invoiceId \= wixLocation.query.invoiceId || null;

    if (\!quoteId && \!invoiceId) return;

    const user \= wixUsers.currentUser;  
    if (\!user.loggedIn) {  
        wixLocation.to("/login");  
        return;  
    }

    const roles \= await user.getRoles();  
    isAdmin \= roles.some(r \=\> r.name \=== "Admin");

    appSettings \= await getAppSettings();

    if (invoiceId) {  
        currentInvoice \= await wixData.get("Invoices", invoiceId).catch(() \=\> null);  
        if (\!currentInvoice) return;

        quoteId \= currentInvoice.quote;  
        currentQuote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        isInvoiceView \= true;  
    } else {  
        currentQuote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        if (\!currentQuote) return;  
    }

    client \= await wixData.get("Clients", currentQuote.client).catch(() \=\> null);  
    if (\!client) return;

    if (\!isAdmin) {  
        if (client.primaryUser \!== user.id) {  
            wixLocation.to("/");  
            return;  
        }  
    }

    renderHeader();  
    await renderLines();  
    renderTotals();  
    renderButtons();  
});

/\* \---------------------------------------------------  
   FORMAT HELPERS  
\-----------------------------------------------------\*/  
function formatMoney(v) {  
    const n \= Number(v);  
    if (isNaN(n)) return "-";  
    return n.toFixed(2);  
}

function formatDate(v) {  
    if (\!v) return "";  
    return new Date(v).toLocaleDateString("fr-CH");  
}

function clientDisplayName(c) {  
    return c.companyName || "";  
}

/\* \---------------------------------------------------  
   HEADER  
\-----------------------------------------------------\*/  
function renderHeader() {

    const label \= isInvoiceView  
        ? appSettings.invoiceLabel  
        : appSettings.quoteLabel;

    $w("\#titleDoc").text \= label;

    const docNumber \= isInvoiceView  
        ? currentInvoice.number || currentInvoice.\_id  
        : currentQuote.quoteNumber || currentQuote.\_id;

    $w("\#textDocumentId").text \= docNumber;

    $w("\#textClientName").text \= clientDisplayName(client);  
    $w("\#textClientEmail").text \= client.email || "";

    const status \= isInvoiceView  
        ? currentInvoice.status  
        : currentQuote.status;

    $w("\#textStatus").text \= status || "";  
}

/\* \---------------------------------------------------  
   LINE ITEMS (QUOTE ONLY)  
\-----------------------------------------------------\*/  
async function renderLines() {

    const res \= await wixData.query("QuoteLines")  
        .eq("quote", quoteId)  
        .ascending("lineOrder")  
        .find();

    $w("\#repQuoteLines").data \= res.items;

    $w("\#repQuoteLines").onItemReady(($item, line) \=\> {

        const editable \=  
            isAdmin &&  
            \!isInvoiceView &&  
            currentQuote.status \=== "draft-internal-review";

        $item("\#textLineLabel").text \= line.label || "";

        $item("\#inputQuantity").value \= String(line.quantity ?? "");  
        $item("\#inputUnitPrice").value \= String(line.unitPrice ?? "");  
        $item("\#inputVatRate").value \= String(line.vatRate ?? "");

        $item("\#inputQuantity").readOnly \= \!editable;  
        $item("\#inputUnitPrice").readOnly \= \!editable;  
        $item("\#inputVatRate").readOnly \= \!editable;

        $item("\#textLineNet").text \= formatMoney(line.lineNet);  
        $item("\#textLineVat").text \= formatMoney(line.lineVat);  
        $item("\#textLineGross").text \= formatMoney(line.lineGross);  
    });  
}

/\* \---------------------------------------------------  
   TOTALS  
\-----------------------------------------------------\*/  
function renderTotals() {  
    const src \= isInvoiceView ? currentInvoice : currentQuote;

    $w("\#textTotalNet").text \= formatMoney(src.totalNet);  
    $w("\#textTotalVat").text \= formatMoney(src.totalVat);  
    $w("\#textTotalGross").text \= formatMoney(src.totalGross);  
}

/\* \---------------------------------------------------  
   BUTTONS  
\-----------------------------------------------------\*/  
function renderButtons() {

    if (  
        \!isAdmin ||  
        isInvoiceView ||  
        currentQuote.status \!== "draft-internal-review"  
    ) {  
        $w("\#btnSaveDraft").hide();  
        $w("\#btnSendToClient").hide();  
    } else {  
        $w("\#btnSaveDraft").show();  
        $w("\#btnSendToClient").show();  
        $w("\#btnSaveDraft").onClick(onSaveDraftClick);  
        $w("\#btnSendToClient").onClick(onSendToClientClick);  
    }

    if (  
        \!isAdmin ||  
        \!isInvoiceView ||  
        currentInvoice.status \=== "paid"  
    ) {  
        $w("\#btnMarkAsPaid").hide();  
    } else {  
        $w("\#btnMarkAsPaid").show();  
        $w("\#btnMarkAsPaid").onClick(onMarkAsPaidClick);  
    }  
}

/\* \---------------------------------------------------  
   SAVE QUOTE DRAFT  
\-----------------------------------------------------\*/  
async function onSaveDraftClick() {  
    if (\!isAdmin || isInvoiceView) return;

    const lines \= \[\];

    await $w("\#repQuoteLines").forEachItem(($item, line) \=\> {  
        lines.push({  
            lineId: line.\_id,  
            quantity: Number($item("\#inputQuantity").value),  
            unitPrice: Number($item("\#inputUnitPrice").value),  
            vatRate: Number($item("\#inputVatRate").value)  
        });  
    });

    const updated \= await updateQuoteDraft({ quoteId, lines });  
    if (\!updated) return;

    currentQuote.totalNet \= updated.totalNet;  
    currentQuote.totalVat \= updated.totalVat;  
    currentQuote.totalGross \= updated.totalGross;

    renderTotals();  
}

/\* \---------------------------------------------------  
   SEND QUOTE TO CLIENT  
\-----------------------------------------------------\*/  
async function onSendToClientClick() {  
    if (\!isAdmin || isInvoiceView) return;

    await onSaveDraftClick();  
    await sendEmailByKey("quote-to-customer", { quoteId });

    wixWindow.openLightbox("Quote sent");  
}

/\* \---------------------------------------------------  
   MARK INVOICE AS PAID  
\-----------------------------------------------------\*/  
async function onMarkAsPaidClick() {  
    if (\!isAdmin || \!isInvoiceView) return;

    await markInvoiceAsPaid({ invoiceId });

    wixWindow.openLightbox("Invoice marked as paid");  
}

### Frontend Dashboard /client {#frontend-dashboard-/client}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Client record  
 \* Master Doc v1.3  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixData from "wix-data";  
import wixLocation from "wix-location";

/\* \------------------------------------------  
   STATE  
\-------------------------------------------\*/  
let clientId \= null;  
let client \= null;  
let memberData \= null;

/\* \------------------------------------------  
   ON READY  
\-------------------------------------------\*/  
$w.onReady(async () \=\> {  
    clientId \= wixLocation.query.clientId || null;  
    if (\!clientId) return;

    client \= await wixData.get("Clients", clientId).catch(() \=\> null);  
    if (\!client) return;

    memberData \= await resolveMemberData(client);

    renderClientInfo();

    await loadProjects(clientId);  
    await loadClientQuotes(clientId);  
    await loadClientSignedQuotes(clientId);  
    await loadClientInvoices(clientId);

    // Explicitly disable forbidden actions (v1.3)  
    if ($w("\#btnCreateInvoice")) {  
        $w("\#btnCreateInvoice").collapse();  
    }  
});

/\* \------------------------------------------  
   IDENTITY (v1.3 canonical)  
\-------------------------------------------\*/  
async function resolveMemberData(c) {  
    if (\!c.primaryUser) return null;

    return await wixData  
        .get("PrivateMembersData", c.primaryUser)  
        .catch(() \=\> null);  
}

function getClientDisplayName() {  
    if (memberData?.name) return memberData.name;  
    return client.companyName || "";  
}

/\* \------------------------------------------  
   CLIENT INFO  
\-------------------------------------------\*/  
function renderClientInfo() {  
    $w("\#textClientName").text \= getClientDisplayName();  
    $w("\#textClientCompany").text \= client.companyName || "";  
    $w("\#textClientEmail").text \= memberData?.loginEmail || "";  
    $w("\#textClientPhone").text \= ""; // v1.3: no phone duplication in Clients

    const billingAddress \= \[  
        client.billingStreet,  
        client.billingZip && client.billingCity  
            ? \`${client.billingZip} ${client.billingCity}\`  
            : "",  
        client.billingCountryCode  
    \].filter(Boolean).join(", ");

    $w("\#textClientAddress").text \= billingAddress;  
    $w("\#textClientNotes").text \= client.notes || "";  
}

/\* \------------------------------------------  
   PROJECTS (READ-ONLY)  
\-------------------------------------------\*/  
async function loadProjects(clientId) {  
    const res \= await wixData.query("Projects")  
        .eq("client", clientId)  
        .descending("\_createdDate")  
        .find();

    $w("\#repeaterProjects").data \= res.items;

    $w("\#repeaterProjects").onItemReady(($item, project) \=\> {  
        $item("\#textProjectName").text \= project.title || "";  
        $item("\#textProjectReference").text \= project.projectNumber || "";  
        $item("\#textProjectStatus").text \= project.status || "";

        if ($item("\#btnOpenProject")) {  
            $item("\#btnOpenProject").collapse();  
        }  
    });  
}

/\* \------------------------------------------  
   QUOTES (NON-SIGNED)  
\-------------------------------------------\*/  
async function loadClientQuotes(clientId) {  
    const res \= await wixData.query("Quotes")  
        .eq("client", clientId)  
        .ne("status", "signed") // status value as defined in v1.3  
        .descending("\_createdDate")  
        .find();

    $w("\#repeaterClientQuotes").data \= res.items;

    $w("\#repeaterClientQuotes").onItemReady(($item, q) \=\> {  
        $item("\#textQuoteId").text \= q.quoteNumber || q.\_id;  
        $item("\#textQuoteAmount").text \=  
            q.totalGross \!= null ? String(q.totalGross) : "";  
        $item("\#textQuoteStatus").text \= q.status || "";  
        $item("\#textQuoteDate").text \= q.\_createdDate  
            ? new Date(q.\_createdDate).toLocaleDateString("fr-CH")  
            : "";

        $item("\#btnOpenQuote").onClick(() \=\> {  
            wixLocation.to(\`/quotes-and-invoices?quoteId=${q.\_id}\`);  
        });  
    });  
}

/\* \------------------------------------------  
   SIGNED QUOTES (READ-ONLY)  
\-------------------------------------------\*/  
async function loadClientSignedQuotes(clientId) {  
    const res \= await wixData.query("Quotes")  
        .eq("client", clientId)  
        .eq("status", "signed") // canonical v1.3 status  
        .descending("signedAt")  
        .find();

    $w("\#repeaterClientOffers").data \= res.items;

    $w("\#repeaterClientOffers").onItemReady(($item, q) \=\> {  
        $item("\#textOfferId").text \= q.quoteNumber || q.\_id;  
        $item("\#textOfferAmount").text \=  
            q.totalGross \!= null ? String(q.totalGross) : "";  
        $item("\#textOfferSignedDate").text \= q.signedAt  
            ? new Date(q.signedAt).toLocaleDateString("fr-CH")  
            : "";

        // v1.3: client record is read-only; no signing actions exposed here  
        if ($item("\#btnOpenOffer")) {  
            $item("\#btnOpenOffer").collapse();  
        }

        $item("\#btnOpenOfferPdf").onClick(() \=\> {  
            wixLocation.to(\`/pdf-offer?quoteId=${q.\_id}\`);  
        });  
    });  
}

/\* \------------------------------------------  
   INVOICES (READ-ONLY)  
\-------------------------------------------\*/  
async function loadClientInvoices(clientId) {  
    const res \= await wixData.query("Invoices")  
        .eq("client", clientId)  
        .descending("issueDate")  
        .find();

    $w("\#repeaterClientInvoices").data \= res.items;

    $w("\#repeaterClientInvoices").onItemReady(($item, inv) \=\> {  
        $item("\#textInvoiceId").text \= inv.number || inv.\_id;  
        $item("\#textInvoiceAmount").text \=  
            inv.totalGross \!= null ? String(inv.totalGross) : "";  
        $item("\#textInvoiceStatus").text \= inv.status || "";  
        $item("\#textInvoiceDate").text \= inv.issueDate  
            ? new Date(inv.issueDate).toLocaleDateString("fr-CH")  
            : "";

        $item("\#btnOpenInvoicePdf").onClick(() \=\> {  
            wixLocation.to(\`/pdf-invoice?invoiceId=${inv.\_id}\`);  
        });  
    });  
}

### Frontend /my-documents {#frontend-/my-documents}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: My documents  
 \* Master Doc v1.3 compliant  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixUsers from "wix-users";  
import wixData from "wix-data";  
import wixLocation from "wix-location";

/\* \------------------------------------------  
   ON READY  
\-------------------------------------------\*/  
$w.onReady(async () \=\> {  
    const user \= wixUsers.currentUser;

    if (\!user.loggedIn) {  
        wixLocation.to("/login");  
        return;  
    }

    const client \= await getClientForMember(user.id);  
    if (\!client) return;

    // v1.3: identity comes ONLY from PrivateMembersData  
    const clientName \= await getMemberDisplayName(client.primaryUser);

    // Keep existing UI id as per v1.3 doc (even if the label says “FirstName”)  
    $w("\#textClientFirstName").text \= clientName || "";

    const \[quotes, invoices, signedQuotes\] \= await Promise.all(\[  
        loadQuotesNotSigned(client.\_id),  
        loadInvoices(client.\_id),  
        loadSignedQuotes(client.\_id)  
    \]);

    fillQuotes(quotes);  
    fillInvoices(invoices);  
    fillSignedDocs(signedQuotes);  
});

/\* \------------------------------------------  
   CLIENT RESOLUTION (v1.3 canonical)  
   Clients.primaryUser (ref \-\> PrivateMembersData)  
   Clients.otherUsers  (ref list \-\> PrivateMembersData)  
\-------------------------------------------\*/  
async function getClientForMember(memberId) {  
    if (\!memberId) return null;

    // 1\) primaryUser  
    const byPrimary \= await wixData.query("Clients")  
        .eq("primaryUser", memberId)  
        .limit(1)  
        .find();

    if (byPrimary.items.length) return byPrimary.items\[0\];

    // 2\) otherUsers (reference list)  
    const byOther \= await wixData.query("Clients")  
        .hasSome("otherUsers", \[memberId\])  
        .limit(1)  
        .find();

    return byOther.items\[0\] || null;  
}

/\* \------------------------------------------  
   MEMBER IDENTITY (v1.3 canonical)  
   PrivateMembersData: name \+ loginEmail  
\-------------------------------------------\*/  
async function getMemberDisplayName(memberId) {  
    if (\!memberId) return "";

    const member \= await wixData  
        .get("PrivateMembersData", memberId)  
        .catch(() \=\> null);

    return member?.name || "";  
}

/\* \------------------------------------------  
   LOAD DATA  
\-------------------------------------------\*/  
async function loadQuotesNotSigned(clientId) {  
    const res \= await wixData.query("Quotes")  
        .eq("client", clientId)  
        .ne("status", "signed")          // v1.3 status  
        .descending("\_createdDate")  
        .find();

    return res.items || \[\];  
}

async function loadInvoices(clientId) {  
    const res \= await wixData.query("Invoices")  
        .eq("client", clientId)  
        .descending("issueDate")         // v1.3 canonical invoice date  
        .find();

    return res.items || \[\];  
}

async function loadSignedQuotes(clientId) {  
    const res \= await wixData.query("Quotes")  
        .eq("client", clientId)  
        .eq("status", "signed")          // v1.3 status  
        .descending("signedAt")  
        .find();

    return res.items || \[\];  
}

/\* \------------------------------------------  
   FILL — QUOTES  
\-------------------------------------------\*/  
function fillQuotes(items) {  
    $w("\#repeaterQuotes").data \= items;

    $w("\#repeaterQuotes").onItemReady(($item, q) \=\> {  
        $item("\#textQuoteNumber").text \= q.quoteNumber || q.\_id;  
        $item("\#textQuoteAmount").text \= formatAmount(q.totalGross);  
        $item("\#textQuoteDate").text \= formatDate(q.\_createdDate);

        $item("\#btnOpenQuotePdf").onClick(() \=\>  
            wixLocation.to(\`/pdf-offer?quoteId=${q.\_id}\`)  
        );  
    });  
}

/\* \------------------------------------------  
   FILL — INVOICES (read-only)  
\-------------------------------------------\*/  
function fillInvoices(items) {  
    $w("\#repeaterInvoices").data \= items;

    $w("\#repeaterInvoices").onItemReady(($item, inv) \=\> {  
        $item("\#textInvoiceNumber").text \= inv.number || inv.\_id;  
        $item("\#textInvoiceAmount").text \= formatAmount(inv.totalGross);  
        $item("\#textInvoiceStatus").text \= inv.status || "";  
        $item("\#textInvoiceDate").text \= formatDate(inv.issueDate);

        $item("\#btnOpenInvoicePdf").onClick(() \=\>  
            wixLocation.to(\`/pdf-invoice?invoiceId=${inv.\_id}\`)  
        );  
    });  
}

/\* \------------------------------------------  
   FILL — SIGNED DOCS (offers)  
\-------------------------------------------\*/  
function fillSignedDocs(items) {  
    $w("\#repeaterSignedDocs").data \= items;

    $w("\#repeaterSignedDocs").onItemReady(($item, doc) \=\> {  
        $item("\#textSignedDocName").text \= doc.quoteNumber || doc.\_id;  
        $item("\#textSignedDocDate").text \= formatDate(doc.signedAt);

        $item("\#btnOpenSignedDoc").onClick(() \=\>  
            wixLocation.to(\`/pdf-offer?quoteId=${doc.\_id}\`)  
        );  
    });  
}

/\* \------------------------------------------  
   FORMATTERS (v1.3)  
\-------------------------------------------\*/  
function formatAmount(v) {  
    if (v \== null) return "";  
    const n \= Number(v);  
    if (isNaN(n)) return "";  
    return n.toFixed(2) \+ " CHF";  
}

function formatDate(v) {  
    if (\!v) return "";  
    return new Date(v).toLocaleDateString("fr-CH");  
}

### Frontend /request-quote {#frontend-/request-quote}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Request quote  
 \* Master Doc v1.3 compliant  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixLocation from "wix-location";  
import wixUsers from "wix-users";  
import wixData from "wix-data";  
import { setClientType } from "backend/clientsUpdate.web";

let isProcessing \= false;

/\* \------------------------------------------  
   CORE HANDLER  
\-------------------------------------------\*/  
async function handleChoice(clientType, redirectUrl) {  
    if (isProcessing) return;  
    isProcessing \= true;

    try {  
        const user \= wixUsers.currentUser;

        if (\!user.loggedIn) {  
            wixLocation.to("/login");  
            return;  
        }

        const client \= await resolveClientForMember(user.id);  
        if (\!client) {  
            console.error("No client record linked to this user");  
            return;  
        }

        const result \= await setClientType({  
            clientId: client.\_id,  
            clientType  
        });

        if (\!result || result.success \!== true) {  
            console.error(result?.error || "Failed to set client type");  
            return;  
        }

        // v1.3: client type is persisted, not passed via URL  
        wixLocation.to(redirectUrl);

    } finally {  
        // lock intentionally not released: page redirects  
    }  
}

/\* \------------------------------------------  
   CLIENT RESOLUTION (v1.3 canonical)  
\-------------------------------------------\*/  
async function resolveClientForMember(memberId) {  
    if (\!memberId) return null;

    // 1\) primaryUser  
    const byPrimary \= await wixData.query("Clients")  
        .eq("primaryUser", memberId)  
        .limit(1)  
        .find();

    if (byPrimary.items.length) return byPrimary.items\[0\];

    // 2\) otherUsers (reference list)  
    const byOther \= await wixData.query("Clients")  
        .hasSome("otherUsers", \[memberId\])  
        .limit(1)  
        .find();

    return byOther.items\[0\] || null;  
}

/\* \------------------------------------------  
   UI EVENTS  
   Client types are EXACT v1.3 enum values  
\-------------------------------------------\*/  
export function btnParticulier\_click() {  
    handleChoice("private", "/geps-calculator?source=signup");  
}

export function btnEntreprise\_click() {  
    handleChoice("business", "/geps-calculator?source=signup");  
}

### Frontend /geps-calculator {#frontend-/geps-calculator}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: GEPS Calculator  
 \* Master Doc v1.3 compliant  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixUsers from "wix-users";  
import wixLocation from "wix-location";  
import wixData from "wix-data";

import { createClientRecord } from "backend/clientsCreate.web";  
import { saveGepsConfig } from "backend/projects.web";

/\* \------------------------------------------  
   ON READY  
\-------------------------------------------\*/  
$w.onReady(() \=\> {  
    const html \= $w("\#htmlCalculator");  
    const btn \= $w("\#btnValidateCalculation");

    html.onMessage(async (event) \=\> {  
        const data \= event.data;  
        if (\!data || data.type \!== "CALCULATION\_DATA") return;

        try {  
            const user \= wixUsers.currentUser;  
            if (\!user.loggedIn) {  
                wixLocation.to("/login");  
                return;  
            }

            btn.disable();

            /\* \------------------------------------------  
               1\. Resolve or create client (v1.3 canonical)  
            \-------------------------------------------\*/  
            const client \= await resolveClientForMember(user.id);  
            let clientId \= client?.\_id || null;

            if (\!clientId) {  
                const email \= await user.getEmail().catch(() \=\> "");  
                const createRes \= await createClientRecord({  
                    memberId: user.id,  
                    email  
                });

                if (\!createRes || \!createRes.success) {  
                    throw new Error(createRes?.error || "Client creation failed");  
                }

                clientId \= createRes.clientId;  
            }

            /\* \------------------------------------------  
               2\. Save GEPS configuration → Project  
            \-------------------------------------------\*/  
            const saveRes \= await saveGepsConfig({  
                clientId,  
                calculation: data.calculation  
            });

            if (\!saveRes || \!saveRes.success) {  
                throw new Error(saveRes?.error || "GEPS configuration save failed");  
            }

            /\* \------------------------------------------  
               3\. Redirect to canonical continuation  
               (Client record page already defined in v1.3)  
            \-------------------------------------------\*/  
            wixLocation.to(\`/client-record?clientId=${clientId}\`);

        } catch (err) {  
            console.error("GEPS calculator error:", err);

            if ($w("\#textConfirmation")) {  
                $w("\#textConfirmation").text \=  
                    "An error occurred. Please try again or contact support.";  
            }  
            if ($w("\#boxConfirmation")) {  
                $w("\#boxConfirmation").expand();  
            }  
        } finally {  
            btn.enable();  
        }  
    });

    btn.onClick(() \=\> {  
        $w("\#htmlCalculator").postMessage({ request: "SEND\_DATA" });  
    });  
});

/\* \------------------------------------------  
   CLIENT RESOLUTION (v1.3 canonical)  
\-------------------------------------------\*/  
async function resolveClientForMember(memberId) {  
    if (\!memberId) return null;

    // 1\) primaryUser  
    const byPrimary \= await wixData.query("Clients")  
        .eq("primaryUser", memberId)  
        .limit(1)  
        .find();

    if (byPrimary.items.length) return byPrimary.items\[0\];

    // 2\) otherUsers (if defined in v1.3)  
    const byOther \= await wixData.query("Clients")  
        .hasSome("otherUsers", \[memberId\])  
        .limit(1)  
        .find();

    return byOther.items\[0\] || null;  
}

### Frontend /client-info {#frontend-/client-info}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Client info  
 \* Master Doc v1.3 compliant  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixLocation from "wix-location";  
import wixUsers from "wix-users";  
import { updateProjectCustomerInfo } from "backend/projects.web";

let projectId \= null;

/\* \------------------------------------------  
   ON READY  
\-------------------------------------------\*/  
$w.onReady(async () \=\> {  
    projectId \= wixLocation.query.projectId || null;  
    if (\!projectId) return;

    if ($w("\#textConfirmation")) {  
        $w("\#textConfirmation").hide();  
    }

    const user \= wixUsers.currentUser;  
    if (user.loggedIn && user.getEmail && $w("\#inputEmail")) {  
        const email \= await user.getEmail().catch(() \=\> "");  
        $w("\#inputEmail").value \= email;  
        $w("\#inputEmail").readOnly \= true;  
    }  
});

/\* \------------------------------------------  
   SUBMIT PROJECT CUSTOMER INFO  
\-------------------------------------------\*/  
export async function btnSubmitClientInfo\_click() {  
    if (\!projectId) return;  
    if ($w("\#textConfirmation")) $w("\#textConfirmation").hide();

    const customerInfo \= {  
        isCompany: $w("\#checkboxIsCompany").checked,

        address: $w("\#inputAddress").value || "",  
        postalCode: $w("\#inputPostalCode").value || "",  
        city: $w("\#inputCity").value || "",

        companyName: $w("\#inputCompanyName").value || "",  
        vat: $w("\#inputCompanyVat").value || "",  
        regNumber: $w("\#inputCompanyReg").value || ""  
    };

    try {  
        const res \= await updateProjectCustomerInfo({  
            projectId,  
            customerInfo  
        });

        if (\!res || res.success \!== true) {  
            throw new Error(res?.error || "Update failed");  
        }

        if ($w("\#textConfirmation")) {  
            $w("\#textConfirmation").text \=  
                "Thank you. Your request has been submitted for review.";  
            $w("\#textConfirmation").show();  
        }

        if ($w("\#btnSubmitClientInfo")) {  
            $w("\#btnSubmitClientInfo").disable();  
        }  
    } catch (e) {  
        if ($w("\#textConfirmation")) {  
            $w("\#textConfirmation").text \=  
                "An error occurred. Please try again.";  
            $w("\#textConfirmation").show();  
        }  
    }  
}

### Frontend /sign-offer {#frontend-/sign-offer}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Sign offer  
 \* Master Doc v1.3 compliant  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixLocation from "wix-location";  
import wixData from "wix-data";  
import { validateSignatureToken, signQuote } from "backend/signQuote.web";

/\* \------------------------------------------  
   HELPERS  
\-------------------------------------------\*/  
function safe(v) {  
    return v \== null ? "" : String(v);  
}

function fmtAmount(v) {  
    if (v \== null) return "";  
    const n \= Number(v);  
    if (isNaN(n)) return "";  
    return n.toFixed(2);  
}

function fmtDate(v) {  
    if (\!v) return "";  
    return new Date(v).toLocaleDateString("fr-CH");  
}

function showError(msg) {  
    if ($w("\#textMainError")) {  
        $w("\#textMainError").text \= msg;  
        $w("\#textMainError").expand();  
    }  
}

/\* \------------------------------------------  
   ON READY  
\-------------------------------------------\*/  
$w.onReady(async () \=\> {  
    if ($w("\#textMainError")) $w("\#textMainError").collapse();  
    if ($w("\#boxSignedMessage")) $w("\#boxSignedMessage").collapse();

    const token \= wixLocation.query.token;  
    if (\!token) {  
        showError("Lien de signature invalide.");  
        return;  
    }

    let validation;  
    try {  
        validation \= await validateSignatureToken(token);  
    } catch (e) {  
        showError("Lien de signature invalide ou expiré.");  
        return;  
    }

    if (\!validation || validation.ok \!== true || \!validation.quoteId) {  
        showError("Lien de signature invalide.");  
        return;  
    }

    try {  
        await loadOffer(validation.quoteId, token);  
    } catch (e) {  
        showError("Impossible de charger l’offre.");  
    }  
});

/\* \------------------------------------------  
   LOAD OFFER  
\-------------------------------------------\*/  
async function loadOffer(quoteId, token) {  
    const quote \= await wixData.get("Quotes", quoteId);

    const client \= await wixData.get("Clients", quote.client).catch(() \=\> null);

    let clientName \= "";  
    let clientEmail \= "";

    if (client?.primaryUser) {  
        const member \= await wixData  
            .get("PrivateMembersData", client.primaryUser)  
            .catch(() \=\> null);

        if (member) {  
            clientName \= member.name || "";  
            clientEmail \= member.loginEmail || "";  
        }  
    }

    if (\!clientName && client?.companyName) {  
        clientName \= client.companyName;  
    }

    const linesRes \= await wixData.query("QuoteLines")  
        .eq("quote", quoteId)  
        .ascending("sortOrder")  
        .find();

    const lines \= linesRes.items || \[\];

    fillUI(quote, client, clientName, clientEmail, lines);  
    setupSignatureButton(token, clientName, clientEmail);  
}

/\* \------------------------------------------  
   FILL UI  
\-------------------------------------------\*/  
function fillUI(quote, client, clientName, clientEmail, lines) {  
    $w("\#subtitleOffer").text \= safe(quote.title || quote.quoteNumber || quote.\_id);

    $w("\#textClientName").text \= safe(clientName);  
    $w("\#textClientEmail").text \= safe(clientEmail);  
    $w("\#textClientPhone").text \= "";

    const billingAddress \= \[  
        client?.billingStreet,  
        client?.billingZip && client?.billingCity  
            ? \`${client.billingZip} ${client.billingCity}\`  
            : "",  
        client?.billingCountryCode  
    \]  
        .filter(Boolean)  
        .join(", ");

    $w("\#textClientAddress").text \= billingAddress;

    $w("\#publicSubtotalHT").text \= fmtAmount(quote.totalNet);  
    $w("\#publicTotalVAT").text \= fmtAmount(quote.totalVat);  
    $w("\#publicGrandTotalTTC").text \= fmtAmount(quote.totalGross);

    $w("\#repeaterLines").data \= lines;

    $w("\#repeaterLines").onItemReady(($item, item) \=\> {  
        const label \=  
            item.labelFrOverride ||  
            item.labelEnOverride ||  
            item.label ||  
            "";

        $item("\#publicLineLabel").text \= safe(label);  
        $item("\#publicLineQty").text \= safe(item.quantity);  
        $item("\#publicLineUnitPrice").text \= fmtAmount(item.unitPrice);  
        $item("\#publicLineVATRate").text \=  
            item.vatRate \!= null ? \`${item.vatRate}%\` : "";  
        $item("\#publicLineTotalHT").text \= fmtAmount(item.lineNet);  
        $item("\#publicLineVATAmount").text \= fmtAmount(item.lineVat);  
        $item("\#publicLineTotalTTC").text \= fmtAmount(item.lineGross);  
    });  
}

/\* \------------------------------------------  
   SIGNATURE  
\-------------------------------------------\*/  
function setupSignatureButton(token, clientName, clientEmail) {  
    $w("\#btnSignOffer").onClick(async () \=\> {  
        const signatureImage \= $w("\#signatureInput").value;

        if (\!signatureImage) {  
            showError("Veuillez ajouter votre signature.");  
            return;  
        }

        $w("\#btnSignOffer").disable();  
        $w("\#btnSignOffer").label \= "Signature en cours…";

        const payload \= {  
            token,  
            signerName: clientName,  
            signerEmail: clientEmail,  
            signatureImage  
        };

        let res;  
        try {  
            res \= await signQuote(payload);  
        } catch (e) {  
            showError("Impossible de signer l’offre.");  
            $w("\#btnSignOffer").enable();  
            $w("\#btnSignOffer").label \= "Signer l’offre";  
            return;  
        }

        if (res && res.ok \=== true) {  
            $w("\#btnSignOffer").collapse();  
            if ($w("\#boxSignedMessage")) $w("\#boxSignedMessage").expand();  
        } else {  
            showError("Erreur lors de la signature.");  
            $w("\#btnSignOffer").enable();  
            $w("\#btnSignOffer").label \= "Signer l’offre";  
        }  
    });  
}

### Frontend /pdf-invoice {#frontend-/pdf-invoice}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: PDF Invoice  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixLocation from "wix-location";  
import { getInvoiceHtml } from "backend/getInvoiceHtml.web";

$w.onReady(async () \=\> {  
    const invoiceId \= wixLocation.query.invoiceId;  
    if (\!invoiceId) return;

    try {  
        const html \= await getInvoiceHtml(invoiceId);  
        $w('\#htmlComponent').src \=  
            "data:text/html;charset=utf-8," \+ encodeURIComponent(html);  
    } catch (err) {  
        console.error("Failed to load invoice HTML:", err);  
    }  
});

### Frontend /pdf-offer {#frontend-/pdf-offer}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: PDF Offer  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixLocation from "wix-location";  
import { getOfferHtml } from "backend/getOfferHtml.web";

$w.onReady(async () \=\> {  
    const quoteId \= wixLocation.query.quoteId;  
    if (\!quoteId) return;

    try {  
        const html \= await getOfferHtml(quoteId);  
        $w('\#htmlComponent').src \=  
            "data:text/html;charset=utf-8," \+ encodeURIComponent(html);  
    } catch (err) {  
        console.error("Failed to load offer HTML:", err);  
    }  
});

