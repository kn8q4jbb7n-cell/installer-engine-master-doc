# Master Documentation Installer Engine

V1.7.2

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

[7\. Invoice relations	24](#7.-invoice-relations)

[8\. InvoiceLines relations	24](#8.-invoicelines-relations)

[9\. Signatures relations	24](#9.-signatures-relations)

[10\. Source-of-truth principles	24](#10.-source-of-truth-principles)

[Calculation Engine — Developer Checklist	25](#calculation-engine-—-developer-checklist)

[1\. Load all required data	25](#1.-load-all-required-data)

[1.1 Load Project	25](#1.1-load-project)

[1.2 Load configuration	25](#1.2-load-configuration)

[2\. Normalize numeric values	25](#2.-normalize-numeric-values)

[3\. Drilling computations	25](#3.-drilling-computations)

[Inputs:	25](#inputs:)

[Computations:	25](#computations:)

[Aggregates:	26](#aggregates:)

[Drilling cost:	26](#drilling-cost:)

[4\. Excavation & evacuation	26](#4.-excavation-&-evacuation)

[Geometry:	26](#geometry:)

[Per GEPS type:	26](#per-geps-type:)

[Aggregates:	26](#aggregates:-1)

[Material costs:	26](#material-costs:)

[Labour:	26](#labour:)

[5\. GEPS material	27](#5.-geps-material)

[Per type:	27](#per-type:)

[Caps:	27](#caps:)

[Total:	27](#total:)

[6\. Work segments	27](#6.-work-segments)

[7\. Wear & tool cost	27](#7.-wear-&-tool-cost)

[8\. Markup	27](#8.-markup)

[9\. VAT and totals	28](#9.-vat-and-totals)

[10\. QuoteLines generation	28](#10.-quotelines-generation)

[11\. Invoice generation	28](#11.-invoice-generation)

[12\. Consistency rules	28](#12.-consistency-rules)

[13\. Required backend functions	29](#13.-required-backend-functions)

[Collections	30](#collections)

[Collection AppSettings	31](#collection-appsettings)

[Collection Clients	33](#collection-clients)

[Collection ComplexityCoefficients	34](#collection-complexitycoefficients)

[Collection DrillingConfig	35](#collection-drillingconfig)

[Collection EvacuationConfig	36](#collection-evacuationconfig)

[Collection GepsUnitPricing	37](#collection-gepsunitpricing)

[Collection InvoiceLines	38](#collection-invoicelines)

[Collection Invoices	39](#collection-invoices)

[Collection Leads	40](#collection-leads)

[Collection PricingItems	41](#collection-pricingitems)

[Collection PricingProfiles	42](#collection-pricingprofiles)

[Collection Projects	43](#collection-projects)

[Collection QuoteLines	44](#collection-quotelines)

[Collection Quotes	45](#collection-quotes)

[Collection Signatures	46](#collection-signatures)

[Collection PrivateMembersData (Wix App Collection)	47](#collection-privatemembersdata-\(wix-app-collection\))

[Backend files	48](#backend-files)

[Backend file appSettings.web.js	49](#backend-file-appsettings.web.js)

[Backend file clientsCreate.web.js	51](#backend-file-clientscreate.web.js)

[Backend file clientsUpdate.web.js	53](#backend-file-clientsupdate.web.js)

[Backend file projects.web.js	54](#backend-file-projects.web.js)

[Backend file utils.js	57](#backend-file-utils.js)

[Backend file drillingConfig.web.js	58](#backend-file-drillingconfig.web.js)

[Backend file emailDispatcher.web.js	59](#backend-file-emaildispatcher.web.js)

[Backend file evacuationConfig.web.js	61](#backend-file-evacuationconfig.web.js)

[Backend file quotesDraft.web.js	63](#backend-file-quotesdraft.web.js)

[Backend file gepsQuotes.web.js	66](#backend-file-gepsquotes.web.js)

[Backend file gepsUnitPricing.web.js	74](#backend-file-gepsunitpricing.web.js)

[Backend file getInvoiceHtml.web.js	75](#backend-file-getinvoicehtml.web.js)

[Backend file getOfferHtml.web.js	85](#backend-file-getofferhtml.web.js)

[Backend file invoices.web.js	96](#backend-file-invoices.web.js)

[Backend file markInvoiceAsPaid.web.js	99](#backend-file-markinvoiceaspaid.web.js)

[Backend file pricingProfiles.web.js	102](#backend-file-pricingprofiles.web.js)

[Backend file quotes.web.js	103](#backend-file-quotes.web.js)

[Backend file remindersScheduler.web.js	108](#backend-file-remindersscheduler.web.js)

[Backend file signQuote.web.js	111](#backend-file-signquote.web.js)

[Frontend pages & code	116](#frontend-pages-&-code)

[Frontend Dashboard /business-settings	117](#frontend-dashboard-/business-settings)

[Frontend Dashboard /back-office	125](#frontend-dashboard-/back-office)

[Frontend Dashboard /quotes-and-invoices	130](#frontend-dashboard-/quotes-and-invoices)

[Frontend Dashboard /client	135](#frontend-dashboard-/client)

[Frontend /my-documents	141](#frontend-/my-documents)

[Frontend /request-quote	145](#frontend-/request-quote)

[Frontend /geps-calculator	147](#frontend-/geps-calculator)

[Frontend /client-record	150](#frontend-/client-record)

[Frontend /sign-offer	153](#frontend-/sign-offer)

[Frontend /pdf-invoice	157](#frontend-/pdf-invoice)

[Frontend /pdf-offer	158](#frontend-/pdf-offer)

[Frontend custom signup page	159](#frontend-custom-signup-page)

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
Canonical client creation and initial segmentation. This module is ONLY used during signup / onboarding.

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

* **/request-quote:** post-signup confirmation page; validates authenticated context and redirects to the GEPS calculator  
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

* Access to /geps-calculator is restricted to authenticated users.  
* If the visitor is not logged in, they must complete the signup flow (first name, last name, email, phone) before accessing the calculator.  
* A Lead is created only after the user is authenticated.

**Actions**

* Create a Lead if none exists for this authenticated user.  
* Lead.user is a Reference → PrivateMembersData (canonical identity).  
* No Lead is ever created without an associated member.  
* Leads are considered qualified by construction.

**Collections affected**

* Leads (create)

### 2\. Lead → Client {#2.-lead-→-client}

**Logic**  
Each Lead must be associated with exactly one Client. Client existence is guaranteed at signup time.

**Actions**

* During signup / onboarding:  
  * If no Client exists for the authenticated member, create exactly one Client.  
  * Assign:  
    * Client.primaryUser → PrivateMembersData.\_id (authenticated member)  
* After signup:  
  * No downstream flow may create or mutate Client identity.  
  * Lead-to-Client association is resolved deterministically.  
* Link:  
  * Lead.client → Client

Clients are always created in the context of an existing member.  
Deferred Client creation or late binding is not permitted.

**Collections affected**

* Clients (create — signup only)  
* Leads (update)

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

* Create a Quote linked to the Project and Client.  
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

**Address and billing ownership rule**  
\* A Client owns all billing and legal information used for quotes, invoices, and documents (billing address, company name, VAT, registration data).  
\* A Project owns the site / installation address and all operational data related to execution.

Billing and legal data must never be stored, duplicated, or inferred from Project data.  
Project address data must never override or redefine Client billing information.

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
 \* Collection: AppSettings (singleton)  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "AppSettings";  
const SINGLETON\_KEY\_VALUE \= "default";

async function getSingletonRecord() {  
    const res \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY\_VALUE)  
        .limit(1)  
        .find();

    if (\!res.items.length) {  
        throw new Error("AppSettings singleton is missing. Installer Engine cannot run.");  
    }

    return res.items\[0\];  
}

export const getAppSettings \= webMethod(  
    Permissions.Admin,  
    async () \=\> {  
        return await getSingletonRecord();  
    }  
);

export const updateAppSettings \= webMethod(  
    Permissions.Admin,  
    async (updates) \=\> {  
        const current \= await getSingletonRecord();

        // Structural invariant: key must never change  
        if ("key" in updates) {  
            delete updates.key;  
        }

        return await wixData.update(COLLECTION, {  
            ...current,  
            ...updates  
        });  
    }  
);

### Backend file clientsCreate.web.js {#backend-file-clientscreate.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/clientsCreate.web.js  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

/\*\*  
 \* NOTE (v1.7.1+)  
 \* This module is ONLY used during signup / onboarding.  
 \* It must NOT be called from calculators, project flows,  
 \* or any post-signup operational page.  
 \*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "Clients";

/\*\*  
 \* Ensure a Client record exists for a given member.  
 \* One Client per primaryUser.  
 \*/  
export const createClientRecord \= webMethod(  
    Permissions.SiteMember,  
    async ({ memberId }) \=\> {  
        try {  
            if (\!memberId) {  
                throw new Error("Missing memberId");  
            }

            const existing \= await wixData.query(COLLECTION)  
                .eq("primaryUser", memberId)  
                .limit(1)  
                .find();

            if (existing.items.length \> 0\) {  
                return {  
                    success: true,  
                    clientId: existing.items\[0\].\_id,  
                    created: false  
                };  
            }

            const client \= await wixData.insert(COLLECTION, {  
                primaryUser: memberId  
                // no implicit defaults here  
            });

            return {  
                success: true,  
                clientId: client.\_id,  
                created: true  
            };

        } catch (e) {  
            console.error("createClientRecord error:", e);  
            return {  
                success: false,  
                error: e.message  
            };  
        }  
    }  
);

### Backend file clientsUpdate.web.js {#backend-file-clientsupdate.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/clientsUpdate.web.js  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "Clients";

/\*\*  
 \* Update client type (private / business)  
 \* Client identity is explicit and trusted.  
 \*/  
export const setClientType \= webMethod(  
    Permissions.SiteMember,  
    async ({ clientId, clientType }) \=\> {  
        try {  
            if (\!clientId) {  
                throw new Error("Missing clientId");  
            }

            if (\!clientType) {  
                throw new Error("Missing clientType");  
            }

            const client \= await wixData.get(COLLECTION, clientId).catch(() \=\> null);  
            if (\!client) {  
                throw new Error("Client not found");  
            }

            client.clientType \= clientType;

            await wixData.update(COLLECTION, client);

            return { success: true };

        } catch (e) {  
            console.error("setClientType error:", e);  
            return {  
                success: false,  
                error: e.message  
            };  
        }  
    }  
);

### Backend file projects.web.js {#backend-file-projects.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/projects.web.js  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import wixData from "wix-data";  
import { Permissions, webMethod } from "wix-web-module";  
import { currentMember } from "wix-members-backend";

/\* \------------------------------------  
   Save GEPS configuration (calculator)  
\------------------------------------ \*/  
export const saveGepsConfig \= webMethod(  
    Permissions.SiteMember,  
    async ({ clientId, calculation }) \=\> {

        if (\!clientId) {  
            throw new Error("Missing clientId");  
        }

        if (\!calculation) {  
            throw new Error("Missing calculation data");  
        }

        /\* \------------------------------------  
           Resolve authenticated member  
        \------------------------------------ \*/  
        const member \= await currentMember.getMember().catch(() \=\> null);  
        if (\!member || \!member.\_id) {  
            throw new Error("User not authenticated");  
        }

        /\* \------------------------------------  
           Resolve and validate client ownership  
        \------------------------------------ \*/  
        const client \= await wixData.get("Clients", clientId).catch(() \=\> null);  
        if (\!client) {  
            throw new Error("Client not found");  
        }

        const memberId \= member.\_id;  
        const isOwner \=  
            client.primaryUser \=== memberId ||  
            (Array.isArray(client.otherUsers) && client.otherUsers.includes(memberId));

        if (\!isOwner) {  
            throw new Error("Unauthorized client access");  
        }

        /\* \------------------------------------  
           Create project (technical scope only)  
        \------------------------------------ \*/  
        const project \= {  
            client: clientId,  
            status: "created",  
            gepsConfig: calculation,  
            createdAt: new Date()  
        };

        const saved \= await wixData.insert("Projects", project);

        return {  
            success: true,  
            projectId: saved.\_id  
        };  
    }  
);

/\* \------------------------------------  
   Update customer info for project  
   (client-record page)  
\------------------------------------ \*/  
export const updateProjectCustomerInfo \= webMethod(  
    Permissions.SiteMember,  
    async ({ projectId, customerInfo }) \=\> {

        if (\!projectId) {  
            throw new Error("Missing projectId");  
        }

        if (\!customerInfo || typeof customerInfo \!== "object") {  
            throw new Error("Invalid customerInfo");  
        }

        /\* \------------------------------------  
           Resolve authenticated member (backend-safe)  
        \------------------------------------ \*/  
        const member \= await currentMember.getMember().catch(() \=\> null);  
        if (\!member || \!member.\_id) {  
            throw new Error("User not authenticated");  
        }

        const project \= await wixData.get("Projects", projectId).catch(() \=\> null);  
        if (\!project) {  
            throw new Error("Project not found");  
        }

        if (\!project.client) {  
            throw new Error("Project has no client");  
        }

        /\* \------------------------------------  
           Enforce client ownership  
        \------------------------------------ \*/  
        const client \= await wixData.get("Clients", project.client).catch(() \=\> null);  
        if (\!client) {  
            throw new Error("Client not found");  
        }

        const memberId \= member.\_id;  
        const isOwner \=  
            client.primaryUser \=== memberId ||  
            (Array.isArray(client.otherUsers) && client.otherUsers.includes(memberId));

        if (\!isOwner) {  
            throw new Error("Unauthorized project access");  
        }

        /\* \------------------------------------  
           Update project with customer snapshot  
        \------------------------------------ \*/  
        project.customerInfo \= {  
            isCompany: \!\!customerInfo.isCompany,

            address: customerInfo.address || "",  
            postalCode: customerInfo.postalCode || "",  
            city: customerInfo.city || "",

            companyName: customerInfo.companyName || "",  
            vat: customerInfo.vat || "",  
            regNumber: customerInfo.regNumber || ""  
        };

        project.status \= "ready-for-quote";  
        project.updatedAt \= new Date();

        await wixData.update("Projects", project);

        return {  
            success: true,  
            projectId: project.\_id  
        };  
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
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "DrillingConfig";  
const SINGLETON\_KEY \= "default";

async function getDrillingConfigInternal() {  
    const { items } \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY)  
        .limit(1)  
        .find();

    return items\[0\];  
}

export const getDrillingConfig \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await getDrillingConfigInternal();  
    }  
);

export const updateDrillingConfig \= webMethod(  
    Permissions.Anyone,  
    async (updates) \=\> {  
        const existing \= await getDrillingConfigInternal();

        return await wixData.update(COLLECTION, {  
            ...existing,  
            ...updates,  
            key: SINGLETON\_KEY  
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
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "EvacuationConfig";  
const SINGLETON\_KEY \= "default";

async function getEvacuationConfigInternal() {  
    const { items } \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY)  
        .limit(1)  
        .find();

    return items\[0\];  
}

export const getEvacuationConfig \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await getEvacuationConfigInternal();  
    }  
);

export const updateEvacuationConfig \= webMethod(  
    Permissions.Anyone,  
    async (updates) \=\> {  
        const existing \= await getEvacuationConfigInternal();

        return await wixData.update(COLLECTION, {  
            ...existing,  
            ...updates,  
            key: SINGLETON\_KEY  
        });  
    }  
);

## 

### Backend file quotesDraft.web.js {#backend-file-quotesdraft.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
  backend/quotesDraft.web.js  
  Installer Engine v1.7  
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { Permissions, webMethod } from "wix-web-module";  
import wixData from "wix-data";

/\* \------------------------------------  
   Helpers (inline, canonical)  
\------------------------------------ \*/  
function round(value, decimals \= 2\) {  
    const factor \= Math.pow(10, decimals);  
    return Math.round(value \* factor) / factor;  
}

function safeNumber(value) {  
    const n \= Number(value);  
    return isNaN(n) ? 0 : n;  
}

/\* \-------------------------------------------------  
   UPDATE QUOTE DRAFT (ADMIN ONLY)  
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
           Update lines \+ totals  
        \-------------------------------------------\*/  
        let totalNet \= 0;  
        let totalVat \= 0;  
        let totalGross \= 0;

        for (const line of lines) {  
            if (\!line.lineId) continue;

            const quantity \= safeNumber(line.quantity);  
            const unitPrice \= safeNumber(line.unitPrice);  
            const vatRate \= safeNumber(line.vatRate);

            const lineNet \= round(quantity \* unitPrice);  
            const lineVat \= round(lineNet \* vatRate / 100);  
            const lineGross \= round(lineNet \+ lineVat);

            await wixData.update("QuoteLines", {  
                \_id: line.lineId,  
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
 \* Installer Engine v1.7  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { Permissions, webMethod } from "wix-web-module";  
import wixData from "wix-data";

import { getAppSettings } from "backend/appSettings.web";  
import { getDrillingConfig } from "backend/drillingConfig.web";  
import { getEvacuationConfig } from "backend/evacuationConfig.web";  
import { getGepsUnitPricing } from "backend/gepsUnitPricing.web";  
import { getPricingProfile } from "backend/pricingProfiles.web";

/\* \------------------------------------  
   Helpers  
\------------------------------------ \*/  
function n(v) {  
    const x \= Number(v);  
    return isNaN(x) ? 0 : x;  
}

function round(v, decimals \= 2\) {  
    const factor \= Math.pow(10, decimals);  
    return Math.round(n(v) \* factor) / factor;  
}

function sum(obj) {  
    return Object.values(obj).reduce((acc, v) \=\> acc \+ n(v), 0);  
}

function lineTotals(quantity, unitPrice, vatRate) {  
    const q \= n(quantity);  
    const p \= n(unitPrice);  
    const r \= n(vatRate);

    const net \= round(q \* p);  
    const vat \= round(net \* r / 100);  
    const gross \= round(net \+ vat);

    return { net, vat, gross };  
}

/\* \------------------------------------  
   Create Draft Quote from Project  
\------------------------------------ \*/  
export const createDraftQuoteFromProject \= webMethod(  
    Permissions.Admin,  
    async ({ projectId }) \=\> {

        if (\!projectId) throw new Error("Missing projectId");

        /\* \------------------------------------  
           Load Project \+ config \+ settings  
        \------------------------------------ \*/  
        const project \= await wixData.get("Projects", projectId);  
        const gepsConfig \= project.gepsConfig || {};

        const drillingConfig \= await getDrillingConfig();  
        const evacuationConfig \= await getEvacuationConfig();  
        const gepsUnitPricing \= await getGepsUnitPricing();  
        const pricingProfile \= await getPricingProfile();  
        const appSettings \= await getAppSettings();

        const vatRate \= n(appSettings.standardVatRate);  
        const currency \= appSettings.defaultCurrency || pricingProfile.currency || "CHF";

        /\* \------------------------------------  
           Step 1: Normalize inputs (Project)  
        \------------------------------------ \*/  
        const units \= {  
            booster: n(gepsConfig.boostersCount),  
            geps150: n(gepsConfig.geps150Count),  
            geps3m: n(gepsConfig.geps3mCount),  
            geps6m: n(gepsConfig.geps6mCount),  
            geps12m: n(gepsConfig.geps12mCount)  
        };

        // Spreadsheet rule: 6m and 12m are assembled by 3 per drilled hole.  
        const holes \= {  
            booster: units.booster,  
            geps150: units.geps150,  
            geps3m: units.geps3m,  
            geps6m: units.geps6m / 3,  
            geps12m: units.geps12m / 3  
        };

        const distanceKm \= n(gepsConfig.distanceKm || gepsConfig.distance);

        /\* \------------------------------------  
           Step 2: Drilling metrics  
        \------------------------------------ \*/  
        const drillingMarginM \=  
            n(drillingConfig.drillingMarginM) ||  
            (n(drillingConfig.drillingMarginCm) / 100\) ||  
            0;

        const lengthM \= {  
            booster: n(gepsUnitPricing.lengthBoosterM),  
            geps150: n(gepsUnitPricing.length150CmM),  
            geps3m: n(gepsUnitPricing.length3MM),  
            geps6m: n(gepsUnitPricing.length6MM),  
            geps12m: n(gepsUnitPricing.length12MM)  
        };

        const depthPerHoleM \= {  
            booster: lengthM.booster \+ drillingMarginM,  
            geps150: lengthM.geps150 \+ drillingMarginM,  
            geps3m: lengthM.geps3m \+ drillingMarginM,  
            geps6m: lengthM.geps6m \+ drillingMarginM,  
            geps12m: lengthM.geps12m \+ drillingMarginM  
        };

        const productionRate \= {  
            booster: n(drillingConfig.productionRateBooster),  
            geps150: n(drillingConfig.productionRate150Cm),  
            geps3m: n(drillingConfig.productionRate3M),  
            geps6m: n(drillingConfig.productionRate6M),  
            geps12m: n(drillingConfig.productionRate12M)  
        };

        const drilledMeters \= {  
            booster: holes.booster \* depthPerHoleM.booster,  
            geps150: holes.geps150 \* depthPerHoleM.geps150,  
            geps3m: holes.geps3m \* depthPerHoleM.geps3m,  
            geps6m: holes.geps6m \* depthPerHoleM.geps6m,  
            geps12m: holes.geps12m \* depthPerHoleM.geps12m  
        };

        const drillingHours \= {  
            booster: productionRate.booster ? holes.booster / productionRate.booster : 0,  
            geps150: productionRate.geps150 ? holes.geps150 / productionRate.geps150 : 0,  
            geps3m: productionRate.geps3m ? holes.geps3m / productionRate.geps3m : 0,  
            geps6m: productionRate.geps6m ? holes.geps6m / productionRate.geps6m : 0,  
            geps12m: productionRate.geps12m ? holes.geps12m / productionRate.geps12m : 0  
        };

        const totalDrilledMeters \= n(sum(drilledMeters));  
        const totalDrillingHours \= n(sum(drillingHours));

        const drillingCostMachine \= round(totalDrillingHours \* n(drillingConfig.machineHourlyCost));  
        const drillingCostTravel \= round(distanceKm \* n(drillingConfig.kmRate));

        /\* \------------------------------------  
           Step 6: Wear & tool costs  
        \------------------------------------ \*/  
        const wearAuger \= round(  
            totalDrilledMeters \*  
            n(drillingConfig.augerWearCoefficient) \*  
            n(drillingConfig.augerUnitCost)  
        );

        const wearHead \= round(  
            totalDrilledMeters \*  
            n(drillingConfig.headWearCoefficient) \*  
            n(drillingConfig.headUnitCost)  
        );

        const wearTotal \= round(wearAuger \+ wearHead);

        /\* \------------------------------------  
           Step 3: Excavation & evacuation  
        \------------------------------------ \*/  
        const radiusM \= n(evacuationConfig.gepsDiameterMm) / 1000 / 2;

        function volumePerHole(depthM) {  
            return Math.PI \* radiusM \* radiusM \* n(depthM);  
        }

        const volumeTotal \= {  
            booster: volumePerHole(depthPerHoleM.booster) \* holes.booster,  
            geps150: volumePerHole(depthPerHoleM.geps150) \* holes.geps150,  
            geps3m: volumePerHole(depthPerHoleM.geps3m) \* holes.geps3m,  
            geps6m: volumePerHole(depthPerHoleM.geps6m) \* holes.geps6m,  
            geps12m: volumePerHole(depthPerHoleM.geps12m) \* holes.geps12m  
        };

        const swellingFactor \= n(evacuationConfig.swellingFactor);  
        const totalExcavationM3 \= n(sum(volumeTotal)) \* swellingFactor;

        const wheelbarrowVolumeM3 \= n(evacuationConfig.wheelbarrowVolumeL) / 1000;  
        const wheelbarrowCount \= wheelbarrowVolumeM3 ? (totalExcavationM3 / wheelbarrowVolumeM3) : 0;

        const evacuationHours \= (wheelbarrowCount \* n(evacuationConfig.timePerWheelbarrowMin)) / 60;

        const excavationCost \= round(totalExcavationM3 \* n(evacuationConfig.excavationCostPerM3));  
        const backfillCost \= round(totalExcavationM3 \* n(evacuationConfig.backfillCostPerM3));  
        const gravelCost \= round(totalExcavationM3 \* n(evacuationConfig.gravelCostPerM3));

        const pipeCost \= round(  
            n(evacuationConfig.evacuationDistanceM) \*  
            n(evacuationConfig.pipeCostPerMeter)  
        );

        const evacuationLaborCost \= round(evacuationHours \* n(pricingProfile.siteRate));

        /\* \------------------------------------  
           Step 4: GEPS materials  
        \------------------------------------ \*/  
        const unitPrice \= {  
            booster: n(gepsUnitPricing.unitPriceBooster),  
            geps150: n(gepsUnitPricing.unitPrice150Cm),  
            geps3m: n(gepsUnitPricing.unitPrice3M),  
            geps6m: n(gepsUnitPricing.unitPrice6M),  
            geps12m: n(gepsUnitPricing.unitPrice12M),  
            caps: n(gepsUnitPricing.unitPriceCaps)  
        };

        const gepsMaterial \= {  
            booster: round(units.booster \* unitPrice.booster),  
            geps150: round(units.geps150 \* unitPrice.geps150),  
            geps3m: round(units.geps3m \* unitPrice.geps3m),  
            geps6m: round(units.geps6m \* unitPrice.geps6m),  
            geps12m: round(units.geps12m \* unitPrice.geps12m)  
        };

        const totalUnits \= n(sum(units));

        // v1.7: capsCount is derived from total units (as Excel).  
        // Implemented as 1 cap per GEPS unit.  
        const capsCount \= totalUnits;  
        const capsMaterialCost \= round(capsCount \* unitPrice.caps);

        const gepsMaterialTotal \= round(sum(gepsMaterial) \+ capsMaterialCost);

        /\* \------------------------------------  
           Step 7: Internal cost breakdown \+ markup  
\------------------------------------ \*/  
        const internalSiteWork \=  
            drillingCostMachine \+  
            wearTotal \+  
            evacuationLaborCost;

        const internalPrep \=  
            drillingCostTravel \+  
            pipeCost;

        const internalExcavMaterials \=  
            excavationCost \+  
            backfillCost \+  
            gravelCost;

        const internalGepsMaterials \=  
            gepsMaterialTotal;

        const defaultMarkup \= n(pricingProfile.defaultMarkup);  
        const m \= 1 \+ defaultMarkup;

        const sellSiteWork \= round(internalSiteWork \* m);  
        const sellPrep \= round(internalPrep \* m);  
        const sellExcavMaterials \= round(internalExcavMaterials \* m);  
        const sellGepsMaterials \= round(internalGepsMaterials \* m);

        const totalNet \= round(sellSiteWork \+ sellPrep \+ sellExcavMaterials \+ sellGepsMaterials);  
        const totalVat \= round(totalNet \* vatRate / 100);  
        const totalGross \= round(totalNet \+ totalVat);

        /\* \------------------------------------  
           Create Quote (draft-internal-review)  
        \------------------------------------ \*/  
        const now \= new Date();

        const quote \= {  
            project: projectId,  
            client: project.client,  
            pricingProfile: pricingProfile.\_id,

            status: "draft-internal-review",  
            language: "fr",  
            currency,

            discountGroupAmount: 0,  
            discountPromotionAmount: 0,  
            discountGoodwillAmount: 0,  
            customDepositPercent: null,

            totalNet,  
            totalVat,  
            totalGross,

            validUntil: null,

            sentAt: null,  
            acceptedAt: null,  
            rejectedAt: null,  
            acceptanceIp: null,  
            acceptanceUser: null,  
            signatureImageBase64: null,

            createdAt: now,  
            updatedAt: now  
        };

        const insertedQuote \= await wixData.insert("Quotes", quote);

        /\* \------------------------------------  
           Step 9: QuoteLines (client-facing blocks)  
        \------------------------------------ \*/  
        const blocks \= \[  
            { positionIndex: 1, label: "Préparation & logistique", unitPrice: sellPrep },  
            { positionIndex: 2, label: "Travaux sur site (forage, évacuation)", unitPrice: sellSiteWork },  
            { positionIndex: 3, label: "Matériaux excavation (terre, gravier, remblai)", unitPrice: sellExcavMaterials },  
            { positionIndex: 4, label: "Fourniture GEPS & accessoires", unitPrice: sellGepsMaterials }  
        \];

        for (const b of blocks) {  
            const t \= lineTotals(1, b.unitPrice, vatRate);

            await wixData.insert("QuoteLines", {  
                quote: insertedQuote.\_id,  
                pricingItem: null, // linked later if PricingItems are used  
                positionIndex: b.positionIndex,

                label: b.label,

                quantity: 1,  
                unitPrice: round(b.unitPrice),  
                vatRate,

                lineNet: t.net,  
                lineVat: t.vat,  
                lineGross: t.gross  
            });  
        }

        // Guarantee totals match QuoteLines sum (authoritative)  
        const linesRes \= await wixData.query("QuoteLines")  
            .eq("quote", insertedQuote.\_id)  
            .find();

        const lines \= linesRes.items || \[\];  
        const sumNet \= round(lines.reduce((acc, l) \=\> acc \+ n(l.lineNet), 0));  
        const sumVat \= round(lines.reduce((acc, l) \=\> acc \+ n(l.lineVat), 0));  
        const sumGross \= round(lines.reduce((acc, l) \=\> acc \+ n(l.lineGross), 0));

        await wixData.update("Quotes", {  
            \_id: insertedQuote.\_id,  
            totalNet: sumNet,  
            totalVat: sumVat,  
            totalGross: sumGross,  
            updatedAt: new Date()  
        });

        return {  
            ok: true,  
            quoteId: insertedQuote.\_id  
        };  
    }  
);

### Backend file gepsUnitPricing.web.js {#backend-file-gepsunitpricing.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/gepsUnitPricing.web.js  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "GepsUnitPricing";  
const SINGLETON\_KEY \= "default";

async function getGepsUnitPricingInternal() {  
    const { items } \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY)  
        .limit(1)  
        .find();

    return items\[0\];  
}

export const getGepsUnitPricing \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await getGepsUnitPricingInternal();  
    }  
);

export const updateGepsUnitPricing \= webMethod(  
    Permissions.Anyone,  
    async (updates) \=\> {  
        const existing \= await getGepsUnitPricingInternal();

        return await wixData.update(COLLECTION, {  
            ...existing,  
            ...updates,  
            key: SINGLETON\_KEY  
        });  
    }  
);

### Backend file getInvoiceHtml.web.js {#backend-file-getinvoicehtml.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/getInvoiceHtml.web.js  
 \* Installer Engine v1.7.1  
 \* Generate HTML for an invoice for PDF rendering  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";  
import { getAppSettings } from "backend/appSettings.web";

export const getInvoiceHtml \= webMethod(  
  Permissions.Admin,  
  async ({ invoiceId } \= {}) \=\> {  
    if (\!invoiceId) throw new Error("Missing invoiceId");

    const settings \= await safeGetAppSettings();  
    const invoice \= await safeGetById("Invoices", invoiceId);  
    if (\!invoice) throw new Error("Invoice not found");

    const client \= await safeGetClientFromDoc(invoice);  
    const member \= await safeGetMemberFromClientOrDoc(client, invoice);

    const lines \= await loadInvoiceLines(invoice);  
    const money \= makeMoneyFormatter(invoice.currency || settings.currency || "EUR");

    const issueDate \= formatDateFR(invoice.issuedAt || invoice.createdAt || invoice.dateIssued || new Date());  
    const dueDate \= formatDateFR(invoice.dueAt || invoice.dueDate || invoice.dateDue || addDays(new Date(), 30));

    const docNumber \= invoice.number || invoice.invoiceNumber || invoice.sequence || invoiceId;

    const totals \= computeTotals(lines);

    return renderDocumentHtml({  
      settings,  
      documentType: "FACTURE",  
      docNumber,  
      issueDate,  
      dueDate,  
      recipient: buildRecipientBlock({ client, member, quote: invoice }),  
      signatureUrl: "", // invoices: no signature link  
      lines,  
      totals,  
      money  
    });  
  }  
);

/\* \=========================  
   Data loaders (defensive)  
\========================= \*/

async function safeGetAppSettings() {  
  try {  
    const s \= await getAppSettings();  
    return s || {};  
  } catch (e) {  
    return {};  
  }  
}

async function safeGetById(collection, id) {  
  try {  
    return await wixData.get(collection, id);  
  } catch (e) {  
    return null;  
  }  
}

async function safeGetClientFromDoc(doc) {  
  const clientId \=  
    doc.clientId ||  
    doc.client ||  
    doc.clientRef ||  
    (doc.client && typeof doc.client \=== "object" ? doc.client.\_id : null);

  if (\!clientId) return null;  
  return await safeGetById("Clients", clientId);  
}

async function safeGetMemberFromClientOrDoc(client, doc) {  
  const memberId \=  
    client?.memberId ||  
    client?.member ||  
    doc.memberId ||  
    doc.member ||  
    doc.customerMemberId ||  
    null;

  if (\!memberId) return null;

  try {  
    const res \= await wixData.get("PrivateMembersData", memberId);  
    return res || null;  
  } catch (e) {  
    try {  
      const q \= await wixData.query("PrivateMembersData").eq("\_id", memberId).limit(1).find();  
      return q.items?.\[0\] || null;  
    } catch (err) {  
      return null;  
    }  
  }  
}

async function loadInvoiceLines(invoice) {  
  // 1\) embedded  
  const embedded \= invoice.lines || invoice.lineItems || invoice.items;  
  if (Array.isArray(embedded) && embedded.length) return normalizeLines(embedded);

  // 2\) InvoiceLines collection with common foreign keys  
  const invoiceId \= invoice.\_id;  
  const candidates \= \[  
    { collection: "InvoiceLines", field: "invoice", value: invoiceId },  
    { collection: "InvoiceLines", field: "invoiceId", value: invoiceId }  
  \];

  for (const c of candidates) {  
    try {  
      const r \= await wixData.query(c.collection).eq(c.field, c.value).limit(1000).find();  
      if (r.items && r.items.length) return normalizeLines(r.items);  
    } catch (e) {  
      // continue  
    }  
  }

  return \[\];  
}

/\* \=========================  
   Rendering (same as offer)  
\========================= \*/

function renderDocumentHtml(args) {  
  // Reuse identical renderer. Keeping duplicated here to stay copy-paste single-file.  
  // (Exact same output structure as getOfferHtml.web.js)  
  return renderDocumentHtmlInternal(args);  
}

function renderDocumentHtmlInternal({  
  settings,  
  documentType,  
  docNumber,  
  issueDate,  
  dueDate,  
  recipient,  
  signatureUrl,  
  lines,  
  totals,  
  money  
}) {  
  const company \= buildCompanyBlock(settings);

  const rowsHtml \= (lines || \[\])  
    .map((l) \=\> {  
      const descTitle \= escapeHtml(l.label || l.title || l.description || "");  
      const descSub \= escapeHtml(l.unitTypeLabel || l.unitType || l.subLabel || "");

      const unit \= escapeHtml(l.unitLabel || l.unit || "");  
      const qty \= safeNumber(l.quantity, 0);

      const unitPrice \= safeNumber(l.unitPrice, 0);  
      const totalHT \= safeNumber(l.totalHT, unitPrice \* qty);

      const vatRate \= safeNumber(l.vatRate, 0);  
      const vatAmount \= safeNumber(l.vatAmount, (totalHT \* vatRate) / 100);  
      const totalTTC \= safeNumber(l.totalTTC, totalHT \+ vatAmount);

      return \`  
        \<tr class="row"\>  
          \<td class="cell desc"\>  
            \<div class="descTitle"\>${descTitle || "\&nbsp;"}\</div\>  
            \<div class="descSub"\>${descSub || "\&nbsp;"}\</div\>  
          \</td\>  
          \<td class="cell center"\>${unit || "\&nbsp;"}\</td\>  
          \<td class="cell center"\>${formatQty(qty)}\</td\>  
          \<td class="cell right"\>${money(unitPrice)}\</td\>  
          \<td class="cell right"\>${money(totalHT)}\</td\>  
          \<td class="cell right"\>  
            \<div\>${money(vatAmount)}\</div\>  
            \<div class="muted"\>${formatPercent(vatRate)}\</div\>  
          \</td\>  
          \<td class="cell right strong"\>${money(totalTTC)}\</td\>  
        \</tr\>  
      \`;  
    })  
    .join("");

  const signatureHtml \= signatureUrl  
    ? \`  
      \<div class="signatureBlock"\>  
        \<div class="label"\>Signature digitale :\</div\>  
        \<div class="value"\>\<a href="${escapeAttr(signatureUrl)}"\>${escapeHtml(signatureUrl)}\</a\>\</div\>  
      \</div\>  
    \`  
    : "";

  const mentions \= escapeHtml(settings.mentions || "Nous vous remercions pour votre confiance, et restons à votre disposition pour toutes questions.");  
  const conditions \= escapeHtml(settings.paymentTerms || "Paiement net à 30 jours");  
  const iban \= escapeHtml(settings.iban || "");

  const footerLine1 \= escapeHtml(settings.legalLine1 || "DPZ Drilling SAS au capital de EUR 5 000");  
  const footerLine2 \= escapeHtml(settings.legalLine2 || "Inscrite au RCS d’Annecy (74) \- SIRET n° 990086894 00013");  
  const footerLine3 \= escapeHtml(settings.legalLine3 || "TVA intracommunautaire FR 26990086894");

  return \`  
\<\!doctype html\>  
\<html\>  
\<head\>  
  \<meta charset="utf-8"\>  
  \<style\>  
    @page { margin: 18mm; }  
    body { font-family: Arial, sans-serif; color: \#000; font-size: 11pt; }  
    .topRight { text-align: right; }  
    .companyName { font-weight: 700; font-size: 9pt; }  
    .small { font-size: 9pt; }  
    .muted { font-size: 9pt; color: \#000; }  
    .spacer { height: 10pt; }  
    .recipientLabel { font-weight: 700; font-size: 9pt; }  
    .title { font-weight: 700; font-size: 12pt; margin-top: 8pt; }  
    hr { border: 0; border-top: 1px solid \#000; margin: 10pt 0; }  
    table { width: 100%; border-collapse: collapse; font-size: 9pt; }  
    th, td { border: 1px solid \#999; padding: 6pt; vertical-align: middle; }  
    thead th { background: \#d9d9d9; font-weight: 700; }  
    .center { text-align: center; }  
    .right { text-align: right; }  
    .strong { font-weight: 700; }  
    .descTitle { font-weight: 700; }  
    .descSub { font-weight: 400; }  
    .totalsRow td { border-top: 0; }  
    .totalsLabel { background: \#fff; font-weight: 700; text-align: right; }  
    .signatureBlock { margin: 10pt 0 0 0; }  
    .signatureBlock .label { font-weight: 700; font-size: 9pt; }  
    .signatureBlock .value { font-size: 9pt; }  
    a { color: \#000; text-decoration: underline; }  
    .bottom { margin-top: 12pt; }  
    .sectionLabel { font-weight: 700; font-size: 9pt; }  
    .footer { margin-top: 10pt; font-size: 9pt; }  
    .logo { max-width: 180px; max-height: 60px; display: inline-block; vertical-align: middle; }  
  \</style\>  
\</head\>  
\<body\>

  ${company}

  \<div class="spacer"\>\</div\>

  \<div class="recipient"\>  
    \<div class="recipientLabel"\>Destinataire :\</div\>  
    ${recipient}  
  \</div\>

  \<div class="spacer"\>\</div\>

  \<div class="dates"\>  
    \<div\>\<span class="strong small"\>Date d’émission :\</span\>\<span class="small"\> ${escapeHtml(issueDate)}\</span\>\</div\>  
    \<div\>\<span class="strong small"\>Date d’échéance :\</span\>\<span class="small"\> ${escapeHtml(dueDate)}\</span\>\</div\>  
  \</div\>

  \<div class="title"\>${escapeHtml(documentType)} N° ${escapeHtml(String(docNumber))}\</div\>

  ${signatureHtml}

  \<hr /\>

  \<table\>  
    \<thead\>  
      \<tr\>  
        \<th style="width:36%;"\>Description\</th\>  
        \<th style="width:9%;" class="center"\>Unités\</th\>  
        \<th style="width:7%;" class="center"\>Quant.\</th\>  
        \<th style="width:12%;" class="right"\>Prix unitaire\</th\>  
        \<th style="width:12%;" class="right"\>Total HT\</th\>  
        \<th style="width:12%;" class="right"\>TVA\</th\>  
        \<th style="width:12%;" class="right"\>Total TTC\</th\>  
      \</tr\>  
    \</thead\>  
    \<tbody\>  
      ${rowsHtml || ""}  
      \<tr class="totalsRow"\>  
        \<td colspan="4"\>\</td\>  
        \<td colspan="2" class="totalsLabel strong"\>SOUS TOTAL HT\</td\>  
        \<td class="right strong"\>${money(totals.subtotalHT)}\</td\>  
      \</tr\>  
      \<tr class="totalsRow"\>  
        \<td colspan="4"\>\</td\>  
        \<td colspan="2" class="totalsLabel strong"\>GRAND TOTAL TTC\</td\>  
        \<td class="right strong"\>${money(totals.totalTTC)}\</td\>  
      \</tr\>  
    \</tbody\>  
  \</table\>

  \<hr /\>

  \<div class="bottom"\>  
    \<div class="sectionLabel"\>Mentions :\</div\>  
    \<div class="small"\>${mentions}\</div\>

    \<div class="spacer"\>\</div\>

    \<div class="sectionLabel"\>Conditions :\</div\>  
    \<div class="small"\>${conditions}\</div\>  
    ${iban ? \`\<div class="small"\>IBAN ${iban}\</div\>\` : ""}  
  \</div\>

  \<hr /\>

  \<div class="footer"\>  
    \<div\>${footerLine1}\</div\>  
    \<div\>${footerLine2}\</div\>  
    \<div\>${footerLine3}\</div\>  
  \</div\>

\</body\>  
\</html\>  
\`;  
}

function buildCompanyBlock(settings) {  
  const name \= escapeHtml(settings.companyName || "DPZ DRILLING SAS");  
  const addr \= escapeHtml(settings.companyAddress || "150 route de la Bosna, 74310 Servoz, France");  
  const email \= escapeHtml(settings.companyEmail || "info@dpz-drilling.com");  
  const phone \= escapeHtml(settings.companyPhone || "+33 4 50 47 26 12");  
  const logoUrl \= settings.companyLogoUrl || settings.logoUrl || "";

  const logo \= logoUrl  
    ? \`\<img class="logo" src="${escapeAttr(logoUrl)}" alt="Logo" /\>\`  
    : "";

  return \`  
    \<div class="topRight"\>  
      \<div class="companyName"\>${name}\</div\>  
      \<div class="small"\>${addr}\</div\>  
      \<div class="small"\>Email : ${email}\</div\>  
      \<div class="small"\>Téléphone : ${phone} ${logo}\</div\>  
    \</div\>  
  \`;  
}

function buildRecipientBlock({ client, member, quote }) {  
  const companyName \=  
    client?.companyName ||  
    quote.companyName ||  
    quote.customerCompany ||  
    "";

  const firstName \=  
    member?.firstName ||  
    quote.customerFirstName ||  
    client?.firstName ||  
    "";

  const lastName \=  
    member?.lastName ||  
    quote.customerLastName ||  
    client?.lastName ||  
    "";

  const fullName \= \[firstName, lastName\].filter(Boolean).join(" ").trim();

  const address1 \= client?.addressLine1 || quote.addressLine1 || quote.siteAddress || "";  
  const address2 \= client?.addressLine2 || quote.addressLine2 || "";  
  const city \= client?.city || quote.city || "";  
  const zip \= client?.postalCode || quote.postalCode || quote.zip || "";  
  const country \= client?.country || quote.country || "";  
  const vat \= client?.vatNumber || quote.vatNumber || quote.tvaNumber || "";

  const lineCity \= \[zip, city, country\].filter(Boolean).join(", ");

  return \`  
    \<div class="small strong"\>${escapeHtml(companyName || "\&nbsp;")}\</div\>  
    \<div class="small"\>${escapeHtml(fullName || "\&nbsp;")}\</div\>  
    ${address1 ? \`\<div class="small"\>${escapeHtml(address1)}\</div\>\` : ""}  
    ${address2 ? \`\<div class="small"\>${escapeHtml(address2)}\</div\>\` : ""}  
    ${lineCity ? \`\<div class="small"\>${escapeHtml(lineCity)}\</div\>\` : ""}  
    ${vat ? \`\<div class="small"\>N° de TVA: ${escapeHtml(vat)}\</div\>\` : ""}  
  \`;  
}

/\* \=========================  
   Totals \+ formatting  
\========================= \*/

function normalizeLines(raw) {  
  return raw.map((x) \=\> ({  
    label: x.label || x.title || x.description || "",  
    unitTypeLabel: x.unitTypeLabel || x.unitType || x.subLabel || "",  
    unitLabel: x.unitLabel || x.unit || x.units || "",  
    quantity: safeNumber(x.quantity ?? x.qty ?? 0, 0),  
    unitPrice: safeNumber(x.unitPrice ?? x.price ?? 0, 0),  
    totalHT: safeNumber(x.totalHT ?? x.totalHt ?? x.lineTotalHT ?? x.total ?? 0, 0),  
    vatRate: safeNumber(x.vatRate ?? x.tvaRate ?? x.taxRate ?? 0, 0),  
    vatAmount: safeNumber(x.vatAmount ?? x.tvaAmount ?? x.taxAmount ?? 0, 0),  
    totalTTC: safeNumber(x.totalTTC ?? x.totalTtc ?? x.lineTotalTTC ?? 0, 0\)  
  }));  
}

function computeTotals(lines) {  
  let subtotalHT \= 0;  
  let totalTTC \= 0;

  for (const l of lines || \[\]) {  
    const ht \= safeNumber(l.totalHT, safeNumber(l.unitPrice, 0\) \* safeNumber(l.quantity, 0));  
    const vat \= safeNumber(l.vatAmount, (ht \* safeNumber(l.vatRate, 0)) / 100);  
    const ttc \= safeNumber(l.totalTTC, ht \+ vat);

    subtotalHT \+= ht;  
    totalTTC \+= ttc;  
  }

  return { subtotalHT, totalTTC };  
}

function makeMoneyFormatter(currency) {  
  const curr \= String(currency || "EUR").toUpperCase();  
  return (value) \=\> {  
    const n \= safeNumber(value, 0);  
    const fixed \= n.toFixed(2);  
    const parts \= fixed.split(".");  
    parts\[0\] \= parts\[0\].replace(/\\B(?=(\\d{3})+(?\!\\d))/g, " ");  
    return \`${curr} ${parts.join(".")}\`;  
  };  
}

function formatDateFR(d) {  
  const date \= d instanceof Date ? d : new Date(d);  
  if (Number.isNaN(date.getTime())) return "";  
  const months \= \[  
    "janvier", "février", "mars", "avril", "mai", "juin",  
    "juillet", "août", "septembre", "octobre", "novembre", "décembre"  
  \];  
  return \`${date.getDate()} ${months\[date.getMonth()\]} ${date.getFullYear()}\`;  
}

function formatPercent(rate) {  
  const n \= safeNumber(rate, 0);  
  if (Number.isInteger(n)) return \`${n}%\`;  
  return \`${n.toFixed(2)}%\`;  
}

function formatQty(qty) {  
  const n \= safeNumber(qty, 0);  
  return Number.isInteger(n) ? String(n) : String(n);  
}

function addDays(d, days) {  
  const date \= d instanceof Date ? new Date(d.getTime()) : new Date(d);  
  date.setDate(date.getDate() \+ (Number(days) || 0));  
  return date;  
}

function safeNumber(v, fallback \= 0\) {  
  const n \= Number(v);  
  return Number.isFinite(n) ? n : fallback;  
}

function escapeHtml(s) {  
  return String(s ?? "")  
    .replace(/&/g, "\&amp;")  
    .replace(/\</g, "\&lt;")  
    .replace(/\>/g, "\&gt;")  
    .replace(/"/g, "\&quot;")  
    .replace(/'/g, "&\#039;");  
}

function escapeAttr(s) {  
  return escapeHtml(s).replace(/\`/g, "&\#096;");  
}

### Backend file getOfferHtml.web.js {#backend-file-getofferhtml.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/getOfferHtml.web.js  
 \* Installer Engine v1.7.1  
 \* Generate HTML for a quote (offer) for PDF rendering  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";  
import { getAppSettings } from "backend/appSettings.web";

export const getOfferHtml \= webMethod(  
  Permissions.Admin,  
  async ({ quoteId, origin } \= {}) \=\> {  
    if (\!quoteId) throw new Error("Missing quoteId");

    const settings \= await safeGetAppSettings();  
    const quote \= await safeGetById("Quotes", quoteId);  
    if (\!quote) throw new Error("Quote not found");

    const client \= await safeGetClientFromDoc(quote);  
    const member \= await safeGetMemberFromClientOrDoc(client, quote);

    const lines \= await loadQuoteLines(quote);  
    const money \= makeMoneyFormatter(quote.currency || settings.currency || "EUR");

    const issueDate \= formatDateFR(quote.issuedAt || quote.createdAt || quote.dateIssued || new Date());  
    const dueDate \= formatDateFR(quote.dueAt || quote.dueDate || quote.dateDue || addDays(new Date(), 30));

    const docNumber \= quote.number || quote.quoteNumber || quote.sequence || quoteId;

    // Signature link (quote only)  
    const signatureUrl \= buildQuoteSignatureUrl({ quote, origin, settings });

    const totals \= computeTotals(lines);

    return renderDocumentHtml({  
      settings,  
      documentType: "DEVIS",  
      docNumber,  
      issueDate,  
      dueDate,  
      recipient: buildRecipientBlock({ client, member, quote }),  
      signatureUrl,  
      lines,  
      totals,  
      money  
    });  
  }  
);

/\* \=========================  
   Data loaders (defensive)  
\========================= \*/

async function safeGetAppSettings() {  
  try {  
    const s \= await getAppSettings();  
    return s || {};  
  } catch (e) {  
    return {};  
  }  
}

async function safeGetById(collection, id) {  
  try {  
    return await wixData.get(collection, id);  
  } catch (e) {  
    return null;  
  }  
}

async function safeGetClientFromDoc(doc) {  
  const clientId \=  
    doc.clientId ||  
    doc.client ||  
    doc.clientRef ||  
    (doc.client && typeof doc.client \=== "object" ? doc.client.\_id : null);

  if (\!clientId) return null;  
  return await safeGetById("Clients", clientId);  
}

async function safeGetMemberFromClientOrDoc(client, doc) {  
  const memberId \=  
    client?.memberId ||  
    client?.member ||  
    doc.memberId ||  
    doc.member ||  
    doc.customerMemberId ||  
    null;

  if (\!memberId) return null;

  // PrivateMembersData \_id is usually the memberId in Wix  
  try {  
    const res \= await wixData.get("PrivateMembersData", memberId);  
    return res || null;  
  } catch (e) {  
    // fallback: query by \_id  
    try {  
      const q \= await wixData.query("PrivateMembersData").eq("\_id", memberId).limit(1).find();  
      return q.items?.\[0\] || null;  
    } catch (err) {  
      return null;  
    }  
  }  
}

async function loadQuoteLines(quote) {  
  // 1\) If already embedded  
  const embedded \= quote.lines || quote.lineItems || quote.items;  
  if (Array.isArray(embedded) && embedded.length) return normalizeLines(embedded);

  // 2\) Try QuoteLines collection with common foreign keys  
  const quoteId \= quote.\_id;  
  const candidates \= \[  
    { collection: "QuoteLines", field: "quote", value: quoteId },  
    { collection: "QuoteLines", field: "quoteId", value: quoteId }  
  \];

  for (const c of candidates) {  
    try {  
      const r \= await wixData.query(c.collection).eq(c.field, c.value).limit(1000).find();  
      if (r.items && r.items.length) return normalizeLines(r.items);  
    } catch (e) {  
      // continue  
    }  
  }

  return \[\];  
}

/\* \=========================  
   Rendering  
\========================= \*/

function renderDocumentHtml({  
  settings,  
  documentType,  
  docNumber,  
  issueDate,  
  dueDate,  
  recipient,  
  signatureUrl,  
  lines,  
  totals,  
  money  
}) {  
  const company \= buildCompanyBlock(settings);

  const rowsHtml \= (lines || \[\])  
    .map((l) \=\> {  
      const descTitle \= escapeHtml(l.label || l.title || l.description || "");  
      const descSub \= escapeHtml(l.unitTypeLabel || l.unitType || l.subLabel || "");

      const unit \= escapeHtml(l.unitLabel || l.unit || "");  
      const qty \= safeNumber(l.quantity, 0);

      const unitPrice \= safeNumber(l.unitPrice, 0);  
      const totalHT \= safeNumber(l.totalHT, unitPrice \* qty);

      const vatRate \= safeNumber(l.vatRate, 0);  
      const vatAmount \= safeNumber(l.vatAmount, (totalHT \* vatRate) / 100);  
      const totalTTC \= safeNumber(l.totalTTC, totalHT \+ vatAmount);

      return \`  
        \<tr class="row"\>  
          \<td class="cell desc"\>  
            \<div class="descTitle"\>${descTitle || "\&nbsp;"}\</div\>  
            \<div class="descSub"\>${descSub || "\&nbsp;"}\</div\>  
          \</td\>  
          \<td class="cell center"\>${unit || "\&nbsp;"}\</td\>  
          \<td class="cell center"\>${formatQty(qty)}\</td\>  
          \<td class="cell right"\>${money(unitPrice)}\</td\>  
          \<td class="cell right"\>${money(totalHT)}\</td\>  
          \<td class="cell right"\>  
            \<div\>${money(vatAmount)}\</div\>  
            \<div class="muted"\>${formatPercent(vatRate)}\</div\>  
          \</td\>  
          \<td class="cell right strong"\>${money(totalTTC)}\</td\>  
        \</tr\>  
      \`;  
    })  
    .join("");

  const signatureHtml \= signatureUrl  
    ? \`  
      \<div class="signatureBlock"\>  
        \<div class="label"\>Signature digitale :\</div\>  
        \<div class="value"\>\<a href="${escapeAttr(signatureUrl)}"\>${escapeHtml(signatureUrl)}\</a\>\</div\>  
      \</div\>  
    \`  
    : "";

  const mentions \= escapeHtml(settings.mentions || "Nous vous remercions pour votre confiance, et restons à votre disposition pour toutes questions.");  
  const conditions \= escapeHtml(settings.paymentTerms || "Paiement net à 30 jours");  
  const iban \= escapeHtml(settings.iban || "");

  const footerLine1 \= escapeHtml(settings.legalLine1 || "DPZ Drilling SAS au capital de EUR 5 000");  
  const footerLine2 \= escapeHtml(settings.legalLine2 || "Inscrite au RCS d’Annecy (74) \- SIRET n° 990086894 00013");  
  const footerLine3 \= escapeHtml(settings.legalLine3 || "TVA intracommunautaire FR 26990086894");

  return \`  
\<\!doctype html\>  
\<html\>  
\<head\>  
  \<meta charset="utf-8"\>  
  \<style\>  
    @page { margin: 18mm; }  
    body { font-family: Arial, sans-serif; color: \#000; font-size: 11pt; }  
    .topRight { text-align: right; }  
    .companyName { font-weight: 700; font-size: 9pt; }  
    .small { font-size: 9pt; }  
    .muted { font-size: 9pt; color: \#000; }  
    .spacer { height: 10pt; }  
    .recipientLabel { font-weight: 700; font-size: 9pt; }  
    .title { font-weight: 700; font-size: 12pt; margin-top: 8pt; }  
    hr { border: 0; border-top: 1px solid \#000; margin: 10pt 0; }  
    table { width: 100%; border-collapse: collapse; font-size: 9pt; }  
    th, td { border: 1px solid \#999; padding: 6pt; vertical-align: middle; }  
    thead th { background: \#d9d9d9; font-weight: 700; }  
    .center { text-align: center; }  
    .right { text-align: right; }  
    .strong { font-weight: 700; }  
    .descTitle { font-weight: 700; }  
    .descSub { font-weight: 400; }  
    .totalsRow td { border-top: 0; }  
    .totalsLabel { background: \#fff; font-weight: 700; text-align: right; }  
    .signatureBlock { margin: 10pt 0 0 0; }  
    .signatureBlock .label { font-weight: 700; font-size: 9pt; }  
    .signatureBlock .value { font-size: 9pt; }  
    a { color: \#000; text-decoration: underline; }  
    .bottom { margin-top: 12pt; }  
    .sectionLabel { font-weight: 700; font-size: 9pt; }  
    .footer { margin-top: 10pt; font-size: 9pt; }  
    .logo { max-width: 180px; max-height: 60px; display: inline-block; vertical-align: middle; }  
  \</style\>  
\</head\>  
\<body\>

  ${company}

  \<div class="spacer"\>\</div\>

  \<div class="recipient"\>  
    \<div class="recipientLabel"\>Destinataire :\</div\>  
    ${recipient}  
  \</div\>

  \<div class="spacer"\>\</div\>

  \<div class="dates"\>  
    \<div\>\<span class="strong small"\>Date d’émission :\</span\>\<span class="small"\> ${escapeHtml(issueDate)}\</span\>\</div\>  
    \<div\>\<span class="strong small"\>Date d’échéance :\</span\>\<span class="small"\> ${escapeHtml(dueDate)}\</span\>\</div\>  
  \</div\>

  \<div class="title"\>${escapeHtml(documentType)} N° ${escapeHtml(String(docNumber))}\</div\>

  ${signatureHtml}

  \<hr /\>

  \<table\>  
    \<thead\>  
      \<tr\>  
        \<th style="width:36%;"\>Description\</th\>  
        \<th style="width:9%;" class="center"\>Unités\</th\>  
        \<th style="width:7%;" class="center"\>Quant.\</th\>  
        \<th style="width:12%;" class="right"\>Prix unitaire\</th\>  
        \<th style="width:12%;" class="right"\>Total HT\</th\>  
        \<th style="width:12%;" class="right"\>TVA\</th\>  
        \<th style="width:12%;" class="right"\>Total TTC\</th\>  
      \</tr\>  
    \</thead\>  
    \<tbody\>  
      ${rowsHtml || ""}  
      \<tr class="totalsRow"\>  
        \<td colspan="4"\>\</td\>  
        \<td colspan="2" class="totalsLabel strong"\>SOUS TOTAL HT\</td\>  
        \<td class="right strong"\>${money(totals.subtotalHT)}\</td\>  
      \</tr\>  
      \<tr class="totalsRow"\>  
        \<td colspan="4"\>\</td\>  
        \<td colspan="2" class="totalsLabel strong"\>GRAND TOTAL TTC\</td\>  
        \<td class="right strong"\>${money(totals.totalTTC)}\</td\>  
      \</tr\>  
    \</tbody\>  
  \</table\>

  \<hr /\>

  \<div class="bottom"\>  
    \<div class="sectionLabel"\>Mentions :\</div\>  
    \<div class="small"\>${mentions}\</div\>

    \<div class="spacer"\>\</div\>

    \<div class="sectionLabel"\>Conditions :\</div\>  
    \<div class="small"\>${conditions}\</div\>  
    ${iban ? \`\<div class="small"\>IBAN ${iban}\</div\>\` : ""}  
  \</div\>

  \<hr /\>

  \<div class="footer"\>  
    \<div\>${footerLine1}\</div\>  
    \<div\>${footerLine2}\</div\>  
    \<div\>${footerLine3}\</div\>  
  \</div\>

\</body\>  
\</html\>  
\`;  
}

function buildCompanyBlock(settings) {  
  const name \= escapeHtml(settings.companyName || "DPZ DRILLING SAS");  
  const addr \= escapeHtml(settings.companyAddress || "150 route de la Bosna, 74310 Servoz, France");  
  const email \= escapeHtml(settings.companyEmail || "info@dpz-drilling.com");  
  const phone \= escapeHtml(settings.companyPhone || "+33 4 50 47 26 12");  
  const logoUrl \= settings.companyLogoUrl || settings.logoUrl || "";

  const logo \= logoUrl  
    ? \`\<img class="logo" src="${escapeAttr(logoUrl)}" alt="Logo" /\>\`  
    : "";

  return \`  
    \<div class="topRight"\>  
      \<div class="companyName"\>${name}\</div\>  
      \<div class="small"\>${addr}\</div\>  
      \<div class="small"\>Email : ${email}\</div\>  
      \<div class="small"\>Téléphone : ${phone} ${logo}\</div\>  
    \</div\>  
  \`;  
}

function buildRecipientBlock({ client, member, quote }) {  
  const companyName \=  
    client?.companyName ||  
    quote.companyName ||  
    quote.customerCompany ||  
    "";

  const firstName \=  
    member?.firstName ||  
    quote.customerFirstName ||  
    client?.firstName ||  
    "";

  const lastName \=  
    member?.lastName ||  
    quote.customerLastName ||  
    client?.lastName ||  
    "";

  const fullName \= \[firstName, lastName\].filter(Boolean).join(" ").trim();

  const address1 \= client?.addressLine1 || quote.addressLine1 || quote.siteAddress || "";  
  const address2 \= client?.addressLine2 || quote.addressLine2 || "";  
  const city \= client?.city || quote.city || "";  
  const zip \= client?.postalCode || quote.postalCode || quote.zip || "";  
  const country \= client?.country || quote.country || "";  
  const vat \= client?.vatNumber || quote.vatNumber || quote.tvaNumber || "";

  const lineCity \= \[zip, city, country\].filter(Boolean).join(", ");

  return \`  
    \<div class="small strong"\>${escapeHtml(companyName || "\&nbsp;")}\</div\>  
    \<div class="small"\>${escapeHtml(fullName || "\&nbsp;")}\</div\>  
    ${address1 ? \`\<div class="small"\>${escapeHtml(address1)}\</div\>\` : ""}  
    ${address2 ? \`\<div class="small"\>${escapeHtml(address2)}\</div\>\` : ""}  
    ${lineCity ? \`\<div class="small"\>${escapeHtml(lineCity)}\</div\>\` : ""}  
    ${vat ? \`\<div class="small"\>N° de TVA: ${escapeHtml(vat)}\</div\>\` : ""}  
  \`;  
}

function buildQuoteSignatureUrl({ quote, origin, settings }) {  
  // Prefer explicit public origin if passed from caller, else settings.baseUrl.  
  const base \= (origin || settings.baseUrl || "").replace(/\\/+$/, "");  
  if (\!base) return "";

  // Token can be stored on quote (common pattern: signatureToken / signToken)  
  const token \= quote.signatureToken || quote.signToken || quote.token || "";  
  const quoteId \= quote.\_id;

  // If you have a dedicated signing page, keep this route aligned with your app:  
  // Example: /sign-offer?quoteId=...\&token=...  
  if (token) return \`${base}/sign-offer?quoteId=${encodeURIComponent(quoteId)}\&token=${encodeURIComponent(token)}\`;

  // Fallback: still link to the quote page if token missing  
  return \`${base}/back-office/quote?quoteId=${encodeURIComponent(quoteId)}\`;  
}

/\* \=========================  
   Totals \+ formatting  
\========================= \*/

function normalizeLines(raw) {  
  return raw.map((x) \=\> ({  
    label: x.label || x.title || x.description || "",  
    unitTypeLabel: x.unitTypeLabel || x.unitType || x.subLabel || "",  
    unitLabel: x.unitLabel || x.unit || x.units || "",  
    quantity: safeNumber(x.quantity ?? x.qty ?? 0, 0),  
    unitPrice: safeNumber(x.unitPrice ?? x.price ?? 0, 0),  
    totalHT: safeNumber(x.totalHT ?? x.totalHt ?? x.lineTotalHT ?? x.total ?? 0, 0),  
    vatRate: safeNumber(x.vatRate ?? x.tvaRate ?? x.taxRate ?? 0, 0),  
    vatAmount: safeNumber(x.vatAmount ?? x.tvaAmount ?? x.taxAmount ?? 0, 0),  
    totalTTC: safeNumber(x.totalTTC ?? x.totalTtc ?? x.lineTotalTTC ?? 0, 0\)  
  }));  
}

function computeTotals(lines) {  
  let subtotalHT \= 0;  
  let totalTTC \= 0;

  for (const l of lines || \[\]) {  
    const ht \= safeNumber(l.totalHT, safeNumber(l.unitPrice, 0\) \* safeNumber(l.quantity, 0));  
    const vat \= safeNumber(l.vatAmount, (ht \* safeNumber(l.vatRate, 0)) / 100);  
    const ttc \= safeNumber(l.totalTTC, ht \+ vat);

    subtotalHT \+= ht;  
    totalTTC \+= ttc;  
  }

  return { subtotalHT, totalTTC };  
}

function makeMoneyFormatter(currency) {  
  const curr \= String(currency || "EUR").toUpperCase();  
  return (value) \=\> {  
    const n \= safeNumber(value, 0);  
    // format like: "EUR 9 000.00"  
    const fixed \= n.toFixed(2);  
    const parts \= fixed.split(".");  
    parts\[0\] \= parts\[0\].replace(/\\B(?=(\\d{3})+(?\!\\d))/g, " ");  
    return \`${curr} ${parts.join(".")}\`;  
  };  
}

function formatDateFR(d) {  
  const date \= d instanceof Date ? d : new Date(d);  
  if (Number.isNaN(date.getTime())) return "";  
  const months \= \[  
    "janvier", "février", "mars", "avril", "mai", "juin",  
    "juillet", "août", "septembre", "octobre", "novembre", "décembre"  
  \];  
  return \`${date.getDate()} ${months\[date.getMonth()\]} ${date.getFullYear()}\`;  
}

function formatPercent(rate) {  
  const n \= safeNumber(rate, 0);  
  // keep "0%" style  
  if (Number.isInteger(n)) return \`${n}%\`;  
  return \`${n.toFixed(2)}%\`;  
}

function formatQty(qty) {  
  const n \= safeNumber(qty, 0);  
  return Number.isInteger(n) ? String(n) : String(n);  
}

function addDays(d, days) {  
  const date \= d instanceof Date ? new Date(d.getTime()) : new Date(d);  
  date.setDate(date.getDate() \+ (Number(days) || 0));  
  return date;  
}

function safeNumber(v, fallback \= 0\) {  
  const n \= Number(v);  
  return Number.isFinite(n) ? n : fallback;  
}

function escapeHtml(s) {  
  return String(s ?? "")  
    .replace(/&/g, "\&amp;")  
    .replace(/\</g, "\&lt;")  
    .replace(/\>/g, "\&gt;")  
    .replace(/"/g, "\&quot;")  
    .replace(/'/g, "&\#039;");  
}

function escapeAttr(s) {  
  return escapeHtml(s).replace(/\`/g, "&\#096;");  
}

### Backend file invoices.web.js {#backend-file-invoices.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/invoices.web.js  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import wixData from "wix-data";  
import { Permissions, webMethod } from "wix-web-module";

/\* \------------------------------------  
   Create invoice from signed quote  
\------------------------------------ \*/  
export const createInvoiceFromQuote \= webMethod(  
    Permissions.Admin,  
    async ({ quoteId }) \=\> {

        if (\!quoteId) {  
            throw new Error("Missing quoteId");  
        }

        /\* \------------------------------------  
           Load and validate quote  
        \------------------------------------ \*/  
        const quote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        if (\!quote) {  
            throw new Error("Quote not found");  
        }

        if (quote.status \!== "signed") {  
            throw new Error("Only signed quotes can generate invoices");  
        }

        if (\!quote.project || \!quote.client) {  
            throw new Error("Quote is not properly scoped");  
        }

        /\* \------------------------------------  
           Enforce idempotency  
        \------------------------------------ \*/  
        const existingInvoice \= await wixData.query("Invoices")  
            .eq("quote", quote.\_id)  
            .limit(1)  
            .find();

        if (existingInvoice.items.length) {  
            throw new Error("An invoice already exists for this quote");  
        }

        /\* \------------------------------------  
           Validate project \+ client consistency  
        \------------------------------------ \*/  
        const project \= await wixData.get("Projects", quote.project).catch(() \=\> null);  
        if (\!project) {  
            throw new Error("Project not found");  
        }

        if (project.client \!== quote.client) {  
            throw new Error("Quote / project client mismatch");  
        }

        /\* \------------------------------------  
           Load quote lines (snapshot source)  
        \------------------------------------ \*/  
        const quoteLinesRes \= await wixData.query("QuoteLines")  
            .eq("quote", quote.\_id)  
            .ascending("positionIndex")  
            .find();

        if (\!quoteLinesRes.items.length) {  
            throw new Error("Cannot create invoice without quote lines");  
        }

        const now \= new Date();

        /\* \------------------------------------  
           Create invoice snapshot  
        \------------------------------------ \*/  
        const invoice \= {  
            quote: quote.\_id,  
            project: quote.project,  
            client: quote.client,

            status: "issued",  
            issuedAt: now,  
            dueDate: quote.dueDate || null,

            totalNet: quote.totalNet,  
            totalVat: quote.totalVat,  
            totalGross: quote.totalGross,

            reminderLevel: 0,  
            createdAt: now  
        };

        const savedInvoice \= await wixData.insert("Invoices", invoice);

        /\* \------------------------------------  
           Clone QuoteLines → InvoiceLines  
        \------------------------------------ \*/  
        for (const ql of quoteLinesRes.items) {  
            await wixData.insert("InvoiceLines", {  
                invoice: savedInvoice.\_id,  
                positionIndex: ql.positionIndex,

                label: ql.label,

                quantity: ql.quantity,  
                unitPrice: ql.unitPrice,  
                vatRate: ql.vatRate,

                lineNet: ql.lineNet,  
                lineVat: ql.lineVat,  
                lineGross: ql.lineGross  
            });  
        }

        /\* \------------------------------------  
           Transition quote state  
        \------------------------------------ \*/  
        quote.status \= "invoiced";  
        quote.invoicedAt \= now;

        await wixData.update("Quotes", quote);

        return {  
            ok: true,  
            invoiceId: savedInvoice.\_id  
        };  
    }  
);

### Backend file markInvoiceAsPaid.web.js {#backend-file-markinvoiceaspaid.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/markInvoiceAsPaid.web.js  
 \* Installer Engine v1.7.1  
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

        if (\!invoiceId) {  
            throw new Error("Missing invoiceId");  
        }

        const invoice \= await wixData.get("Invoices", invoiceId).catch(() \=\> null);  
        if (\!invoice) {  
            throw new Error("Invoice not found");  
        }

        /\* \------------------------------------  
           Enforce lifecycle  
        \------------------------------------ \*/  
        if (invoice.status \=== "paid") {  
            return { ok: true, invoiceId: invoice.\_id };  
        }

        if (invoice.status \!== "issued") {  
            throw new Error("Only issued invoices can be marked as paid");  
        }

        if (\!invoice.quote) {  
            throw new Error("Invoice is not linked to a quote");  
        }

        const quote \= await wixData.get("Quotes", invoice.quote).catch(() \=\> null);  
        if (\!quote) {  
            throw new Error("Linked quote not found");  
        }

        const now \= paidAt ? new Date(paidAt) : new Date();

        /\* \------------------------------------  
           Update invoice  
        \------------------------------------ \*/  
        invoice.status \= "paid";  
        invoice.paidAt \= now;

        const updatedInvoice \= await wixData.update("Invoices", invoice);

        /\* \------------------------------------  
           Update quote (terminal state)  
        \------------------------------------ \*/  
        quote.status \= "paid";  
        quote.paidAt \= now;

        await wixData.update("Quotes", quote);

        const settings \= await getAppSettings();

        /\* \------------------------------------  
           Notify client  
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
           Notify admin  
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
 \* Singleton pricing profile  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { webMethod, Permissions } from "wix-web-module";  
import wixData from "wix-data";

const COLLECTION \= "PricingProfiles";  
const SINGLETON\_KEY \= "default";

async function getPricingProfileInternal() {  
    const { items } \= await wixData  
        .query(COLLECTION)  
        .eq("key", SINGLETON\_KEY)  
        .limit(1)  
        .find();

    return items\[0\];  
}

export const getPricingProfile \= webMethod(  
    Permissions.Anyone,  
    async () \=\> {  
        return await getPricingProfileInternal();  
    }  
);

export const updatePricingProfile \= webMethod(  
    Permissions.Anyone,  
    async (updates) \=\> {  
        const existing \= await getPricingProfileInternal();

        return await wixData.update(COLLECTION, {  
            ...existing,  
            ...updates,  
            key: SINGLETON\_KEY  
        });  
    }  
);

### Backend file quotes.web.js {#backend-file-quotes.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* backend/quotes.web.js  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import { Permissions, webMethod } from "wix-web-module";  
import wixData from "wix-data";

import { getAppSettings } from "backend/appSettings.web";  
import { sendEmailByKey } from "backend/emailDispatcher.web";  
import { round } from "backend/utils";

/\* \-------------------------------------------------  
   UPDATE QUOTE DRAFT (internal only)  
\---------------------------------------------------\*/  
export const updateQuoteDraft \= webMethod(  
    Permissions.Admin,  
    async ({ quoteId, lines }) \=\> {

        if (\!quoteId) throw new Error("Missing quoteId");  
        if (\!Array.isArray(lines)) throw new Error("Lines must be an array");

        const quote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        if (\!quote) throw new Error("Quote not found");

        if (quote.status \!== "draft-internal-review") {  
            throw new Error("Quote not in editable draft state");  
        }

        let totalNet \= 0;  
        let totalVat \= 0;  
        let totalGross \= 0;

        for (const line of lines) {  
            const { lineId, quantity, unitPrice, vatRate } \= line;  
            if (\!lineId) continue;

            const ql \= await wixData.get("QuoteLines", lineId).catch(() \=\> null);  
            if (\!ql) continue;

            if (ql.quote \!== quoteId) {  
                throw new Error("Quote line does not belong to this quote");  
            }

            ql.quantity  \= Number(quantity)  || 0;  
            ql.unitPrice \= Number(unitPrice) || 0;  
            ql.vatRate   \= Number(vatRate)   || 0;

            const net   \= round(ql.quantity \* ql.unitPrice);  
            const vat   \= round(net \* (ql.vatRate / 100));  
            const gross \= round(net \+ vat);

            ql.lineNet   \= net;  
            ql.lineVat   \= vat;  
            ql.lineGross \= gross;

            await wixData.update("QuoteLines", ql);

            totalNet   \+= net;  
            totalVat   \+= vat;  
            totalGross \+= gross;  
        }

        quote.totalNet   \= round(totalNet);  
        quote.totalVat   \= round(totalVat);  
        quote.totalGross \= round(totalGross);  
        quote.updatedAt  \= new Date();

        await wixData.update("Quotes", quote);

        return {  
            totalNet: quote.totalNet,  
            totalVat: quote.totalVat,  
            totalGross: quote.totalGross  
        };  
    }  
);

/\* \-------------------------------------------------  
   SEND QUOTE TO CUSTOMER (legal boundary)  
\---------------------------------------------------\*/  
export const sendQuoteToCustomer \= webMethod(  
    Permissions.Admin,  
    async ({ quoteId }) \=\> {

        if (\!quoteId) throw new Error("Missing quoteId");

        const quote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        if (\!quote) throw new Error("Quote not found");

        if (quote.status \!== "draft-approved") {  
            throw new Error("Quote not approved for customer sending");  
        }

        if (\!quote.project) {  
            throw new Error("Quote is not linked to a project");  
        }

        /\* \-------------------------------------------------  
           Enforce project readiness  
        \---------------------------------------------------\*/  
        const project \= await wixData.get("Projects", quote.project).catch(() \=\> null);  
        if (\!project) throw new Error("Project not found");

        if (project.status \!== "ready-for-quote") {  
            throw new Error("Project is not ready for quoting");  
        }

        /\* \-------------------------------------------------  
           Enforce client scope  
        \---------------------------------------------------\*/  
        if (\!project.client || project.client \!== quote.client) {  
            throw new Error("Quote / project client mismatch");  
        }

        /\* \-------------------------------------------------  
           Validity \+ URLs  
        \---------------------------------------------------\*/  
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
        quote.updatedAt \= now;

        const updatedQuote \= await wixData.update("Quotes", quote);

        /\* \-------------------------------------------------  
           Signature token (single-use)  
        \---------------------------------------------------\*/  
        const signature \= await wixData.insert("Signatures", {  
            quote: quoteId,  
            used: false,  
            expiresAt: validUntil  
        });

        const token \= signature.\_id;

        const signUrl  \= \`${baseUrl}/sign-offer?token=${token}\`;  
        const adminUrl \= \`${baseUrl}/quote-admin?quoteId=${quoteId}\`;

        /\* \-------------------------------------------------  
           Email — customer  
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
           Email — admin  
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
           Email — first commercial contact  
        \---------------------------------------------------\*/  
        if (firstTimeSent) {  
            await sendEmailByKey(  
                "emailIdFirstQuoteSent",  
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
 \* Invoice overdue reminder scheduler (v1.7.1)  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixData from "wix-data";  
import { getAppSettings } from "backend/appSettings.web";  
import { sendEmailByKey } from "backend/emailDispatcher.web";

/\* \------------------------------------  
   Utilities  
\------------------------------------ \*/  
function subtractDays(date, days) {  
    const d \= new Date(date.getTime());  
    d.setDate(d.getDate() \- days);  
    return d;  
}

/\*\*  
 \* Resolve memberId from Client  
 \*/  
async function resolveMemberIdFromClientId(clientId) {  
    if (\!clientId) return null;

    const client \= await wixData.get("Clients", clientId).catch(() \=\> null);  
    if (\!client || \!client.primaryUser) return null;

    return client.primaryUser;  
}

/\* \------------------------------------  
   Main scheduled job  
\------------------------------------ \*/  
export async function runInvoiceReminders() {  
    const settings \= await getAppSettings();  
    const now \= new Date();

    const firstDelay \= Number(settings.invoiceReminderDays) || 0;  
    const lateDelay \= Number(settings.lateReminderDelayDays) || 0;  
    const interval  \= Number(settings.lateReminderIntervalDays) || 0;

    const baseUrl \= (settings.companyWebsite || "").replace(/\\/$/, "");

    if (firstDelay \> 0\) {  
        await processLevel(1, firstDelay, now, baseUrl);  
    }

    if (lateDelay \> 0\) {  
        await processLevel(2, lateDelay, now, baseUrl);  
    }

    if (interval \> 0 && lateDelay \> 0\) {  
        await processLevel(3, lateDelay \+ interval, now, baseUrl);  
    }  
}

/\* \------------------------------------  
   Process one reminder level  
\------------------------------------ \*/  
async function processLevel(level, delayDays, now, baseUrl) {  
    const threshold \= subtractDays(now, delayDays);

    const res \= await wixData.query("Invoices")  
        .eq("status", "issued")  
        .eq("reminderLevel", level \- 1\)  
        .isNotEmpty("dueDate")  
        .lt("dueDate", threshold)  
        .find();

    for (const inv of res.items) {

        // Safety: enforce strict progression  
        if (inv.reminderLevel \!== level \- 1\) {  
            continue;  
        }

        const memberId \= await resolveMemberIdFromClientId(inv.client);  
        if (\!memberId) {  
            console.error(  
                "runInvoiceReminders: cannot resolve memberId",  
                inv.\_id,  
                inv.client  
            );  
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
                invoiceNumber: inv.number || inv.\_id,  
                invoiceAmount: inv.totalGross,  
                dueDate: inv.dueDate,  
                invoicePdfUrl: pdfUrl  
            }  
        );

        // Progress reminder level (single mutation allowed)  
        inv.reminderLevel \= level;  
        await wixData.update("Invoices", inv);  
    }  
}

### Backend file signQuote.web.js {#backend-file-signquote.web.js}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
  backend/signQuote.web.js  
  Installer Engine v1.7.1  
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
    return await wixData.get(SIG\_COLLECTION, token).catch(() \=\> null);  
}

function isSigAlreadySigned(sig) {  
    return sig?.status \=== "signed" || \!\!sig?.signedAt;  
}

function isSignatureExpired(sig) {  
    if (\!sig?.expiresAt) return false;  
    return new Date(sig.expiresAt) \< new Date();  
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

        if (isSignatureExpired(sig)) {  
            throw new Error("This signature link has expired");  
        }

        const quote \= await wixData.get(QUOTE\_COLLECTION, sig.quote).catch(() \=\> null);  
        if (\!quote) throw new Error("Quote not found");

        if (quote.status \!== "pending-customer") {  
            throw new Error("This quote cannot be signed");  
        }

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

        /\* \---------------------------------------------  
           Load signature  
        \----------------------------------------------\*/  
        const sig \= await getSignatureByToken(token);  
        if (\!sig) throw new Error("Invalid signature link");

        if (isSigAlreadySigned(sig)) {  
            throw new Error("This link has already been used");  
        }

        if (isSignatureExpired(sig)) {  
            throw new Error("This signature link has expired");  
        }

        /\* \---------------------------------------------  
           Load quote  
        \----------------------------------------------\*/  
        const quote \= await wixData.get(QUOTE\_COLLECTION, sig.quote).catch(() \=\> null);  
        if (\!quote) throw new Error("Quote not found");

        if (quote.status \!== "pending-customer") {  
            throw new Error("This quote cannot be signed");  
        }

        if (isQuoteExpired(quote)) {  
            throw new Error("This quote has expired");  
        }

        if (\!quote.client) {  
            throw new Error("Quote has no client");  
        }

        /\* \---------------------------------------------  
           Resolve client \+ member identity (canonical)  
        \----------------------------------------------\*/  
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

        /\* \---------------------------------------------  
           Persist signature (first write)  
        \----------------------------------------------\*/  
        const now \= new Date();

        sig.status \= "signed";  
        sig.signedAt \= now;  
        sig.signerName \= canonicalSignerName;  
        sig.signerEmail \= canonicalSignerEmail;  
        sig.ipAddress \= ipAddress || null;  
        sig.userAgent \= userAgent || null;  
        sig.signatureImageBase64 \= signatureImage;

        await wixData.update(SIG\_COLLECTION, sig);

        /\* \---------------------------------------------  
           Update quote  
        \----------------------------------------------\*/  
        quote.status \= "signed";  
        quote.acceptedAt \= now;  
        quote.acceptanceIp \= ipAddress || null;  
        quote.acceptanceUser \= userAgent || null;  
        quote.signatureImageBase64 \= signatureImage;

        const updatedQuote \= await wixData.update(QUOTE\_COLLECTION, quote);

        /\* \---------------------------------------------  
           Emails  
        \----------------------------------------------\*/  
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
    safeShow("\#btnOpenDrilling"); safeHide("\#btnCloseDrilling"); safeCollapse("\#sectionDrilling");  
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
    $w("\#unitPrice150Cm").value \= safeStr(gepsUnitPricing.unitPrice150Cm);  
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
    pricingProfile \= await getPricingProfile({});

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
        unitPrice150Cm: num($w("\#unitPrice150Cm").value),  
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
$w.onReady(async () \=\> {  
    // Bind repeater renderers ONCE (critical: avoid stacking handlers on refresh/sort)  
    $w("\#repeaterQuotes").onItemReady(renderQuoteItem);  
    $w("\#repeaterSignedQuotes").onItemReady(renderSignedQuoteItem);  
    $w("\#repeaterInvoices").onItemReady(renderInvoiceItem);

    // Bind sort dropdowns  
    $w("\#dropdownQuotesSort").onChange(() \=\> loadQuotes());  
    $w("\#dropdownSignedQuotesSort").onChange(() \=\> loadSignedQuotes());  
    $w("\#dropdownInvoicesSort").onChange(() \=\> loadInvoices());

    // Initial loads  
    await Promise.all(\[  
        loadQuotes(),  
        loadSignedQuotes(),  
        loadInvoices()  
    \]);  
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
        if (client?.primaryUser) {  
            try {  
                const res \= await wixData.query("Members/FullData")  
                    .eq("\_id", client.primaryUser)  
                    .limit(1)  
                    .find();

                const memberName \= res.items?.\[0\]?.name;  
                if (memberName) {  
                    clientCache\[clientId\] \= memberName;  
                    return memberName;  
                }  
            } catch (\_) {  
                // fallback below  
            }  
        }

        const fullName \= \`${client?.firstName || ""} ${client?.lastName || ""}\`.trim();  
        const result \= fullName || client?.companyName || client?.email || "";  
        clientCache\[clientId\] \= result;  
        return result;  
    } catch (\_) {  
        return "";  
    }  
}

/\* \---------------------------------  
   A. LOAD QUOTES (not signed)  
\-----------------------------------\*/  
async function loadQuotes() {  
    try {  
        const sortValue \= $w("\#dropdownQuotesSort").value;

        let query \= wixData.query("Quotes").ne("status", "signed");

        query \= applySorting(query, sortValue, {  
            amountField: "totalGross",  
            dateField: "\_createdDate"  
        });

        const results \= await query.find();  
        $w("\#repeaterQuotes").data \= results.items || \[\];  
    } catch (err) {  
        console.error("Failed to load quotes:", err);  
        $w("\#repeaterQuotes").data \= \[\];  
    }  
}

/\* \---------------------------------  
   B. LOAD SIGNED QUOTES  
\-----------------------------------\*/  
async function loadSignedQuotes() {  
    try {  
        const sortValue \= $w("\#dropdownSignedQuotesSort").value;

        let query \= wixData.query("Quotes").eq("status", "signed");

        query \= applySorting(query, sortValue, {  
            amountField: "totalGross",  
            dateField: "signedAt"  
        });

        const results \= await query.find();  
        $w("\#repeaterSignedQuotes").data \= results.items || \[\];  
    } catch (err) {  
        console.error("Failed to load signed quotes:", err);  
        $w("\#repeaterSignedQuotes").data \= \[\];  
    }  
}

/\* \---------------------------------  
   C. LOAD INVOICES  
\-----------------------------------\*/  
async function loadInvoices() {  
    try {  
        const sortValue \= $w("\#dropdownInvoicesSort").value;

        let query \= wixData.query("Invoices");

        query \= applySorting(query, sortValue, {  
            amountField: "totalGross",  
            dateField: "issueDate"  
        });

        const results \= await query.find();  
        $w("\#repeaterInvoices").data \= results.items || \[\];  
    } catch (err) {  
        console.error("Failed to load invoices:", err);  
        $w("\#repeaterInvoices").data \= \[\];  
    }  
}

/\* \---------------------------------  
   REPEATER RENDERERS (bind once)  
\-----------------------------------\*/  
function renderQuoteItem($item, item) {  
    $item("\#textQuoteId").text \= item.quoteNumber || item.\_id || "";  
    $item("\#textQuoteClientName").text \= "";  
    $item("\#textQuoteAmount").text \= formatAmount(item.totalGross);  
    $item("\#textQuoteStatus").text \= item.status || "";

    if (item.client) {  
        getClientDisplayName(item.client).then((name) \=\> {  
            $item("\#textQuoteClientName").text \= name || "";  
        });  
    }

    $item("\#btnOpenQuote").onClick(() \=\> {  
        if (\!item?.\_id) return;  
        wixLocation.to(\`/pdf-offer?quoteId=${item.\_id}\`);  
    });  
}

function renderSignedQuoteItem($item, item) {  
    $item("\#textSignedOfferId").text \= item.quoteNumber || item.\_id || "";  
    $item("\#textSignedOfferClientName").text \= "";  
    $item("\#textSignedOfferDate").text \= formatDate(item.signedAt);

    if (item.client) {  
        getClientDisplayName(item.client).then((name) \=\> {  
            $item("\#textSignedOfferClientName").text \= name || "";  
        });  
    }

    $item("\#btnOpenSignedPdf").onClick(() \=\> {  
        if (\!item?.\_id) return;  
        wixLocation.to(\`/pdf-offer?quoteId=${item.\_id}\`);  
    });

    $item("\#btnOpenSignedDetails").onClick(() \=\> {  
        if (\!item?.\_id) return;  
        wixLocation.to(\`/quotes-and-invoices?quoteId=${item.\_id}\`);  
    });  
}

function renderInvoiceItem($item, item) {  
    $item("\#textInvoiceId").text \= item.number || item.\_id || "";  
    $item("\#textInvoiceClient").text \= "";  
    $item("\#textInvoiceAmount").text \= formatAmount(item.totalGross);  
    $item("\#textInvoiceStatus").text \= item.status || "";

    const clientId \= item.client;  
    if (clientId) {  
        getClientDisplayName(clientId).then((name) \=\> {  
            $item("\#textInvoiceClient").text \= name || "";  
        });  
    }

    $item("\#btnOpenInvoicePdf").onClick(() \=\> {  
        if (\!item?.\_id) return;  
        wixLocation.to(\`/pdf-invoice?invoiceId=${item.\_id}\`);  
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
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import wixLocation from "wix-location";  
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
let isInvoiceView \= false;

/\* \---------------------------------------------------  
   ON READY  
\-----------------------------------------------------\*/  
$w.onReady(async () \=\> {

    quoteId \= wixLocation.query.quoteId || null;  
    invoiceId \= wixLocation.query.invoiceId || null;

    if (\!quoteId && \!invoiceId) return;

    appSettings \= await getAppSettings();

    if (invoiceId) {  
        currentInvoice \= await wixData.get("Invoices", invoiceId).catch(() \=\> null);  
        if (\!currentInvoice) return;

        quoteId \= currentInvoice.quote;  
        currentQuote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        if (\!currentQuote) return;

        isInvoiceView \= true;  
    } else {  
        currentQuote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
        if (\!currentQuote) return;  
    }

    client \= await wixData.get("Clients", currentQuote.client).catch(() \=\> null);  
    if (\!client) return;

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
    return isNaN(n) ? "-" : n.toFixed(2);  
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

    if (isInvoiceView) {  
        $w("\#repQuoteLines").collapse();  
        return;  
    }

    const res \= await wixData.query("QuoteLines")  
        .eq("quote", quoteId)  
        .ascending("lineOrder")  
        .find();

    const editable \= currentQuote.status \=== "draft-internal-review";

    $w("\#repQuoteLines").data \= res.items;

    $w("\#repQuoteLines").onItemReady(($item, line) \=\> {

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

    const canEditQuote \=  
        \!isInvoiceView &&  
        currentQuote.status \=== "draft-internal-review";

    if (canEditQuote) {  
        $w("\#btnSaveDraft").show();  
        $w("\#btnSendToClient").show();  
        $w("\#btnSaveDraft").onClick(onSaveDraftClick);  
        $w("\#btnSendToClient").onClick(onSendToClientClick);  
    } else {  
        $w("\#btnSaveDraft").hide();  
        $w("\#btnSendToClient").hide();  
    }

    const canMarkPaid \=  
        isInvoiceView &&  
        currentInvoice.status \!== "paid";

    if (canMarkPaid) {  
        $w("\#btnMarkAsPaid").show();  
        $w("\#btnMarkAsPaid").onClick(onMarkAsPaidClick);  
    } else {  
        $w("\#btnMarkAsPaid").hide();  
    }  
}

/\* \---------------------------------------------------  
   SAVE QUOTE DRAFT  
\-----------------------------------------------------\*/  
async function onSaveDraftClick() {

    if (isInvoiceView) return;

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

    if (isInvoiceView) return;

    await onSaveDraftClick();  
    await sendEmailByKey("quote-to-customer", { quoteId });

    wixWindow.openLightbox("Quote sent");  
}

/\* \---------------------------------------------------  
   MARK INVOICE AS PAID  
\-----------------------------------------------------\*/  
async function onMarkAsPaidClick() {

    if (\!isInvoiceView) return;

    await markInvoiceAsPaid({ invoiceId });

    wixWindow.openLightbox("Invoice marked as paid");  
}

### Frontend Dashboard /client {#frontend-dashboard-/client}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Back office  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixData from "wix-data";  
import wixLocation from "wix-location";

/\* \---------------------------------  
   STATE / CACHE  
\-----------------------------------\*/  
const clientCache \= {};  
const memberCache \= {};

/\* \---------------------------------  
   ON READY  
\-----------------------------------\*/  
$w.onReady(async () \=\> {

    /\* Bind repeaters ONCE \*/  
    $w("\#repeaterQuotes").onItemReady(renderQuoteItem);  
    $w("\#repeaterSignedQuotes").onItemReady(renderSignedQuoteItem);  
    $w("\#repeaterInvoices").onItemReady(renderInvoiceItem);  
    $w("\#repeaterClients").onItemReady(renderClientItem);

    /\* Bind sort dropdowns \*/  
    $w("\#dropdownQuotesSort").onChange(loadQuotes);  
    $w("\#dropdownSignedQuotesSort").onChange(loadSignedQuotes);  
    $w("\#dropdownInvoicesSort").onChange(loadInvoices);

    /\* Initial loads \*/  
    await Promise.all(\[  
        loadQuotes(),  
        loadSignedQuotes(),  
        loadInvoices(),  
        loadClients()  
    \]);  
});

/\* \---------------------------------  
   LOAD CLIENTS  
\-----------------------------------\*/  
async function loadClients() {  
    try {  
        const res \= await wixData.query("Clients")  
            .descending("\_createdDate")  
            .find();

        $w("\#repeaterClients").data \= res.items || \[\];  
    } catch (err) {  
        console.error("Failed to load clients", err);  
        $w("\#repeaterClients").data \= \[\];  
    }  
}

/\* \---------------------------------  
   CLIENT REPEATER RENDERER  
\-----------------------------------\*/  
async function renderClientItem($item, client) {

    $item("\#textClientCompany").text \= client.companyName || "";

    $item("\#textClientFirstName").text \= "";  
    $item("\#textClientLastName").text \= "";  
    $item("\#textClientPhone").text \= "";  
    $item("\#textClientEmail2").text \= "";

    if (client.primaryUser) {  
        const member \= await getMember(client.primaryUser);

        $item("\#textClientFirstName").text \= member.firstName || "";  
        $item("\#textClientLastName").text \= member.lastName || "";  
        $item("\#textClientPhone").text \= member.phone || "";  
        $item("\#textClientEmail2").text \=  
            member.loginEmail || member.email || "";  
    }

    $item("\#btnClientHistory").onClick(() \=\> {  
        if (\!client?.\_id) return;  
        wixLocation.to(\`/client?clientId=${client.\_id}\`);  
    });  
}

/\* \---------------------------------  
   MEMBER RESOLVER (PrivateMembersData)  
\-----------------------------------\*/  
async function getMember(memberId) {  
    if (memberCache\[memberId\]) return memberCache\[memberId\];

    try {  
        const res \= await wixData.query("Members/PrivateMembersData")  
            .eq("\_id", memberId)  
            .limit(1)  
            .find();

        const member \= res.items?.\[0\] || {};  
        memberCache\[memberId\] \= member;  
        return member;  
    } catch (\_) {  
        return {};  
    }  
}

/\* \---------------------------------  
   CLIENT DISPLAY NAME (shared helper)  
\-----------------------------------\*/  
async function getClientDisplayName(clientId) {  
    if (\!clientId) return "";  
    if (clientCache\[clientId\]) return clientCache\[clientId\];

    try {  
        const client \= await wixData.get("Clients", clientId);

        if (client?.primaryUser) {  
            const member \= await getMember(client.primaryUser);  
            const fullName \= \`${member.firstName || ""} ${member.lastName || ""}\`.trim();  
            if (fullName) {  
                clientCache\[clientId\] \= fullName;  
                return fullName;  
            }  
        }

        const fallback \=  
            client.companyName ||  
            client.email ||  
            "";

        clientCache\[clientId\] \= fallback;  
        return fallback;

    } catch (\_) {  
        return "";  
    }  
}

/\* \---------------------------------  
   LOAD QUOTES (NOT SIGNED)  
\-----------------------------------\*/  
async function loadQuotes() {  
    try {  
        let query \= wixData.query("Quotes").ne("status", "signed");  
        query \= applySorting(query, $w("\#dropdownQuotesSort").value, {  
            amountField: "totalGross",  
            dateField: "\_createdDate"  
        });

        const res \= await query.find();  
        $w("\#repeaterQuotes").data \= res.items || \[\];  
    } catch (err) {  
        console.error("Failed to load quotes", err);  
        $w("\#repeaterQuotes").data \= \[\];  
    }  
}

/\* \---------------------------------  
   LOAD SIGNED QUOTES  
\-----------------------------------\*/  
async function loadSignedQuotes() {  
    try {  
        let query \= wixData.query("Quotes").eq("status", "signed");  
        query \= applySorting(query, $w("\#dropdownSignedQuotesSort").value, {  
            amountField: "totalGross",  
            dateField: "signedAt"  
        });

        const res \= await query.find();  
        $w("\#repeaterSignedQuotes").data \= res.items || \[\];  
    } catch (err) {  
        console.error("Failed to load signed quotes", err);  
        $w("\#repeaterSignedQuotes").data \= \[\];  
    }  
}

/\* \---------------------------------  
   LOAD INVOICES  
\-----------------------------------\*/  
async function loadInvoices() {  
    try {  
        let query \= wixData.query("Invoices");  
        query \= applySorting(query, $w("\#dropdownInvoicesSort").value, {  
            amountField: "totalGross",  
            dateField: "issueDate"  
        });

        const res \= await query.find();  
        $w("\#repeaterInvoices").data \= res.items || \[\];  
    } catch (err) {  
        console.error("Failed to load invoices", err);  
        $w("\#repeaterInvoices").data \= \[\];  
    }  
}

/\* \---------------------------------  
   REPEATER RENDERERS  
\-----------------------------------\*/  
function renderQuoteItem($item, item) {  
    $item("\#textQuoteId").text \= item.quoteNumber || item.\_id || "";  
    $item("\#textQuoteAmount").text \= formatAmount(item.totalGross);  
    $item("\#textQuoteStatus").text \= item.status || "";  
    $item("\#textQuoteClientName").text \= "";

    if (item.client) {  
        getClientDisplayName(item.client)  
            .then(name \=\> $item("\#textQuoteClientName").text \= name);  
    }

    $item("\#btnOpenQuote").onClick(() \=\> {  
        if (\!item?.\_id) return;  
        wixLocation.to(\`/pdf-offer?quoteId=${item.\_id}\`);  
    });  
}

function renderSignedQuoteItem($item, item) {  
    $item("\#textSignedOfferId").text \= item.quoteNumber || item.\_id || "";  
    $item("\#textSignedOfferDate").text \= formatDate(item.signedAt);  
    $item("\#textSignedOfferClientName").text \= "";

    if (item.client) {  
        getClientDisplayName(item.client)  
            .then(name \=\> $item("\#textSignedOfferClientName").text \= name);  
    }

    $item("\#btnOpenSignedPdf").onClick(() \=\> {  
        if (\!item?.\_id) return;  
        wixLocation.to(\`/pdf-offer?quoteId=${item.\_id}\`);  
    });

    $item("\#btnOpenSignedDetails").onClick(() \=\> {  
        if (\!item?.\_id) return;  
        wixLocation.to(\`/quotes-and-invoices?quoteId=${item.\_id}\`);  
    });  
}

function renderInvoiceItem($item, item) {  
    $item("\#textInvoiceId").text \= item.number || item.\_id || "";  
    $item("\#textInvoiceAmount").text \= formatAmount(item.totalGross);  
    $item("\#textInvoiceStatus").text \= item.status || "";  
    $item("\#textInvoiceClient").text \= "";

    if (item.client) {  
        getClientDisplayName(item.client)  
            .then(name \=\> $item("\#textInvoiceClient").text \= name);  
    }

    $item("\#btnOpenInvoicePdf").onClick(() \=\> {  
        if (\!item?.\_id) return;  
        wixLocation.to(\`/pdf-invoice?invoiceId=${item.\_id}\`);  
    });  
}

/\* \---------------------------------  
   SORTING  
\-----------------------------------\*/  
function applySorting(query, sortValue, { amountField, dateField }) {  
    switch (sortValue) {  
        case "amount-asc": return query.ascending(amountField);  
        case "amount-desc": return query.descending(amountField);  
        case "date-asc": return query.ascending(dateField);  
        case "date-desc":  
        default:  
            return query.descending(dateField);  
    }  
}

/\* \---------------------------------  
   HELPERS  
\-----------------------------------\*/  
function formatAmount(v) {  
    const n \= Number(v);  
    return isNaN(n) ? "" : \`${n.toFixed(2)} CHF\`;  
}

function formatDate(v) {  
    if (\!v) return "";  
    return new Date(v).toLocaleDateString("fr-CH");  
}

### Frontend /my-documents {#frontend-/my-documents}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: My documents  
 \* Installer Engine v1.7.1  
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

    const clientName \= await getMemberDisplayName(client.primaryUser);  
    $w("\#textClientFirstName").text \= clientName || "";

    const \[pendingQuotes, invoices, signedOffers\] \= await Promise.all(\[  
        loadPendingQuotes(client.\_id),  
        loadInvoices(client.\_id),  
        loadSignedOffers(client.\_id)  
    \]);

    fillQuotes(pendingQuotes);  
    fillInvoices(invoices);  
    fillSignedDocs(signedOffers);  
});

/\* \------------------------------------------  
   CLIENT RESOLUTION  
\-------------------------------------------\*/  
async function getClientForMember(memberId) {  
    if (\!memberId) return null;

    const byPrimary \= await wixData.query("Clients")  
        .eq("primaryUser", memberId)  
        .limit(1)  
        .find();

    if (byPrimary.items.length) return byPrimary.items\[0\];

    const byOther \= await wixData.query("Clients")  
        .hasSome("otherUsers", \[memberId\])  
        .limit(1)  
        .find();

    return byOther.items\[0\] || null;  
}

/\* \------------------------------------------  
   MEMBER DISPLAY NAME  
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
async function loadPendingQuotes(clientId) {  
    const res \= await wixData.query("Quotes")  
        .eq("client", clientId)  
        .eq("status", "pending-customer")  
        .descending("sentAt")  
        .find();

    return res.items || \[\];  
}

async function loadSignedOffers(clientId) {  
    const res \= await wixData.query("Quotes")  
        .eq("client", clientId)  
        .hasSome("status", \["signed", "invoiced", "paid"\])  
        .descending("acceptedAt")  
        .find();

    return res.items || \[\];  
}

async function loadInvoices(clientId) {  
    const res \= await wixData.query("Invoices")  
        .eq("client", clientId)  
        .descending("issuedAt")  
        .find();

    return res.items || \[\];  
}

/\* \------------------------------------------  
   FILL — PENDING QUOTES  
\-------------------------------------------\*/  
function fillQuotes(items) {  
    $w("\#repeaterQuotes").data \= items;

    $w("\#repeaterQuotes").onItemReady(($item, q) \=\> {  
        $item("\#textQuoteNumber").text \= q.quoteNumber || q.\_id;  
        $item("\#textQuoteAmount").text \= formatAmount(q.totalGross);  
        $item("\#textQuoteDate").text \= formatDate(q.sentAt);

        $item("\#btnOpenQuotePdf").onClick(() \=\>  
            wixLocation.to(\`/pdf-offer?quoteId=${q.\_id}\`)  
        );  
    });  
}

/\* \------------------------------------------  
   FILL — INVOICES  
\-------------------------------------------\*/  
function fillInvoices(items) {  
    $w("\#repeaterInvoices").data \= items;

    $w("\#repeaterInvoices").onItemReady(($item, inv) \=\> {  
        $item("\#textInvoiceNumber").text \= inv.number || inv.\_id;  
        $item("\#textInvoiceAmount").text \= formatAmount(inv.totalGross);  
        $item("\#textInvoiceStatus").text \= inv.status || "";  
        $item("\#textInvoiceDate").text \= formatDate(inv.issuedAt);

        $item("\#btnOpenInvoicePdf").onClick(() \=\>  
            wixLocation.to(\`/pdf-invoice?invoiceId=${inv.\_id}\`)  
        );  
    });  
}

/\* \------------------------------------------  
   FILL — SIGNED OFFERS  
\-------------------------------------------\*/  
function fillSignedDocs(items) {  
    $w("\#repeaterSignedDocs").data \= items;

    $w("\#repeaterSignedDocs").onItemReady(($item, doc) \=\> {  
        $item("\#textSignedDocName").text \= doc.quoteNumber || doc.\_id;  
        $item("\#textSignedDocDate").text \= formatDate(doc.acceptedAt);

        $item("\#btnOpenSignedDoc").onClick(() \=\>  
            wixLocation.to(\`/pdf-offer?quoteId=${doc.\_id}\`)  
        );  
    });  
}

/\* \------------------------------------------  
   FORMATTERS  
\-------------------------------------------\*/  
function formatAmount(v) {  
    const n \= Number(v);  
    return isNaN(n) ? "" : \`${n.toFixed(2)} CHF\`;  
}

function formatDate(v) {  
    return v ? new Date(v).toLocaleDateString("fr-CH") : "";  
}

### Frontend /request-quote {#frontend-/request-quote}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Request quote  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import wixLocation from "wix-location";  
import wixData from "wix-data";  
import { currentMember } from "wix-members";

let isProcessing \= false;

/\* \------------------------------------------  
   ON READY  
\-------------------------------------------\*/  
$w.onReady(async () \=\> {  
    const member \= await currentMember.getMember({ fieldsets: \["FULL"\] })  
        .catch(() \=\> null);

    if (\!member) {  
        wixLocation.to("/login");  
        return;  
    }

    const client \= await resolveClientForMember(member.\_id);  
    if (\!client) {  
        console.error("Request quote: no client linked to member", member.\_id);  
        // optional: redirect to support or show error state  
        return;  
    }

    // Optional: you can display confirmation UI here if needed  
    // e.g. $w("\#textConfirmation").expand();  
});

/\* \------------------------------------------  
   CTA HANDLER  
\-------------------------------------------\*/  
export function btnStart\_click() {  
    if (isProcessing) return;  
    isProcessing \= true;

    wixLocation.to("/geps-calculator?source=signup");  
}

/\* \------------------------------------------  
   CLIENT RESOLUTION  
   Canonical v1.7.1 logic  
\-------------------------------------------\*/  
async function resolveClientForMember(memberId) {  
    if (\!memberId) return null;

    // 1\) primaryUser  
    const byPrimary \= await wixData.query("Clients")  
        .eq("primaryUser", memberId)  
        .limit(1)  
        .find();

    if (byPrimary.items.length) {  
        return byPrimary.items\[0\];  
    }

    // 2\) otherUsers (reference list)  
    const byOther \= await wixData.query("Clients")  
        .hasSome("otherUsers", \[memberId\])  
        .limit(1)  
        .find();

    return byOther.items\[0\] || null;  
}

### Frontend /geps-calculator {#frontend-/geps-calculator}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: GEPS Calculator  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import wixLocation from "wix-location";  
import wixData from "wix-data";  
import { currentMember } from "wix-members";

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
            btn.disable();

            /\* \------------------------------------------  
               0\. Resolve member context  
            \-------------------------------------------\*/  
            const member \= await currentMember.getMember({ fieldsets: \["FULL"\] });  
            if (\!member) {  
                wixLocation.to("/login");  
                return;  
            }

            /\* \------------------------------------------  
               1\. Resolve client (must already exist)  
            \-------------------------------------------\*/  
            const client \= await resolveClientForMember(member.\_id);  
            if (\!client) {  
                throw new Error("No client linked to this member");  
            }

            /\* \------------------------------------------  
               2\. Save GEPS configuration → Project  
            \-------------------------------------------\*/  
            const saveRes \= await saveGepsConfig({  
                clientId: client.\_id,  
                calculation: data.calculation  
            });

            if (\!saveRes || saveRes.success \!== true || \!saveRes.projectId) {  
                throw new Error(saveRes?.error || "GEPS configuration save failed");  
            }

            /\* \------------------------------------------  
               3\. Redirect to client record  
            \-------------------------------------------\*/  
            wixLocation.to(\`/client-record?projectId=${saveRes.projectId}\`);

        } catch (err) {  
            console.error("GEPS calculator error:", err);

            if ($w("\#textConfirmation")) {  
                $w("\#textConfirmation").text \=  
                    "An error occurred. Please try again or contact support.";  
                $w("\#textConfirmation").show();  
            }

        } finally {  
            btn.enable();  
        }  
    });

    btn.onClick(() \=\> {  
        html.postMessage({ request: "SEND\_DATA" });  
    });  
});

/\* \------------------------------------------  
   CLIENT RESOLUTION (canonical)  
\-------------------------------------------\*/  
async function resolveClientForMember(memberId) {  
    if (\!memberId) return null;

    const byPrimary \= await wixData.query("Clients")  
        .eq("primaryUser", memberId)  
        .limit(1)  
        .find();

    if (byPrimary.items.length) {  
        return byPrimary.items\[0\];  
    }

    const byOther \= await wixData.query("Clients")  
        .hasSome("otherUsers", \[memberId\])  
        .limit(1)  
        .find();

    return byOther.items\[0\] || null;  
}

### Frontend /client-record {#frontend-/client-record}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Client record  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import wixLocation from "wix-location";  
import { currentMember } from "wix-members";  
import { updateProjectCustomerInfo } from "backend/projects.web";

let projectId \= null;  
let isSubmitting \= false;

/\* \------------------------------------------  
   ON READY  
\-------------------------------------------\*/  
$w.onReady(async () \=\> {  
    projectId \= wixLocation.query.projectId || null;  
    if (\!projectId) {  
        console.error("Client record: missing projectId");  
        return;  
    }

    if ($w("\#textConfirmation")) {  
        $w("\#textConfirmation").hide();  
    }

    /\* \------------------------------------------  
       Resolve member (UI-level only)  
    \-------------------------------------------\*/  
    const member \= await currentMember.getMember({ fieldsets: \["BASIC"\] })  
        .catch(() \=\> null);

    if (\!member) {  
        // backend will enforce anyway, but no reason to proceed  
        wixLocation.to("/login");  
        return;  
    }

    // Optional UX only: prefill email if field exists  
    if ($w("\#inputEmail") && member.loginEmail) {  
        $w("\#inputEmail").value \= member.loginEmail;  
        $w("\#inputEmail").readOnly \= true;  
    }  
});

/\* \------------------------------------------  
   SUBMIT CUSTOMER INFO  
\-------------------------------------------\*/  
export async function btnSubmitClientInfo\_click() {  
    if (\!projectId || isSubmitting) return;  
    isSubmitting \= true;

    if ($w("\#textConfirmation")) {  
        $w("\#textConfirmation").hide();  
    }

    const customerInfo \= {  
        isCompany: \!\!$w("\#checkboxIsCompany")?.checked,

        address: $w("\#inputAddress")?.value || "",  
        postalCode: $w("\#inputPostalCode")?.value || "",  
        city: $w("\#inputCity")?.value || "",

        companyName: $w("\#inputCompanyName")?.value || "",  
        vat: $w("\#inputCompanyVat")?.value || "",  
        regNumber: $w("\#inputCompanyReg")?.value || ""  
    };

    try {  
        const res \= await updateProjectCustomerInfo({  
            projectId,  
            customerInfo  
        });

        if (\!res || res.success \!== true) {  
            throw new Error(res?.error || "Customer info update failed");  
        }

        if ($w("\#textConfirmation")) {  
            $w("\#textConfirmation").text \=  
                "Thank you. Your request has been submitted for review.";  
            $w("\#textConfirmation").show();  
        }

        if ($w("\#btnSubmitClientInfo")) {  
            $w("\#btnSubmitClientInfo").disable();  
        }

    } catch (err) {  
        console.error("Client record submit error:", err);

        if ($w("\#textConfirmation")) {  
            $w("\#textConfirmation").text \=  
                "An error occurred. Please try again.";  
            $w("\#textConfirmation").show();  
        }

        isSubmitting \= false;  
    }  
}

### Frontend /sign-offer {#frontend-/sign-offer}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Sign offer  
 \* Installer Engine v1.7.1  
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
    const n \= Number(v);  
    return isNaN(n) ? "" : n.toFixed(2);  
}

function fmtDate(v) {  
    return v ? new Date(v).toLocaleDateString("fr-CH") : "";  
}

function showError(msg) {  
    if ($w("\#textMainError")) {  
        $w("\#textMainError").text \= msg;  
        $w("\#textMainError").expand();  
    }  
}

/\* \------------------------------------------  
   STATE  
\-------------------------------------------\*/  
let alreadySigned \= false;

/\* \------------------------------------------  
   ON READY  
\-------------------------------------------\*/  
$w.onReady(async () \=\> {  
    $w("\#textMainError")?.collapse();  
    $w("\#boxSignedMessage")?.collapse();

    const token \= wixLocation.query.token;  
    if (\!token) {  
        showError("Lien de signature invalide.");  
        return;  
    }

    try {  
        const validation \= await validateSignatureToken(token);  
        if (\!validation?.ok || \!validation.quoteId) {  
            throw new Error("invalid");  
        }

        await loadOffer(validation.quoteId, token);  
    } catch (e) {  
        showError("Lien de signature invalide ou expiré.");  
    }  
});

/\* \------------------------------------------  
   LOAD OFFER  
\-------------------------------------------\*/  
async function loadOffer(quoteId, token) {  
    const quote \= await wixData.get("Quotes", quoteId).catch(() \=\> null);  
    if (\!quote || quote.status \!== "pending-customer") {  
        showError("Cette offre ne peut plus être signée.");  
        return;  
    }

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
        .ascending("positionIndex")  
        .find();

    fillUI(quote, client, clientName, clientEmail, linesRes.items || \[\]);  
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
    \].filter(Boolean).join(", ");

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

        if (alreadySigned) return;

        const signatureImage \= $w("\#signatureInput").value;  
        if (\!signatureImage) {  
            showError("Veuillez ajouter votre signature.");  
            return;  
        }

        alreadySigned \= true;  
        $w("\#btnSignOffer").disable();  
        $w("\#btnSignOffer").label \= "Signature en cours…";

        try {  
            const res \= await signQuote({  
                token,  
                signerName: clientName,  
                signerEmail: clientEmail,  
                signatureImage  
            });

            if (res?.ok) {  
                $w("\#btnSignOffer").collapse();  
                $w("\#boxSignedMessage")?.expand();  
                return;  
            }

            throw new Error("sign-failed");  
        } catch (e) {  
            alreadySigned \= false;  
            showError("Cette offre ne peut plus être signée.");  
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
        const html \= await getInvoiceHtml({ invoiceId });

        $w("\#htmlComponent").src \=  
            "data:text/html;charset=utf-8," \+ encodeURIComponent(html);

    } catch (err) {  
        console.error("Failed to load invoice HTML:", err);  
    }  
});

### Frontend /pdf-offer {#frontend-/pdf-offer}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: PDF Offer  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/  
import wixLocation from "wix-location";  
import { getOfferHtml } from "backend/getOfferHtml.web";

$w.onReady(async () \=\> {  
    const quoteId \= wixLocation.query.quoteId;  
    if (\!quoteId) return;

    try {  
        const html \= await getOfferHtml({  
            quoteId,  
            origin: wixLocation.baseUrl  
        });

        $w("\#htmlComponent").src \=  
            "data:text/html;charset=utf-8," \+ encodeURIComponent(html);

    } catch (err) {  
        console.error("Failed to load offer HTML:", err);  
    }  
});

### Frontend custom signup page {#frontend-custom-signup-page}

/\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*  
 \* Page: Custom signup  
 \* Installer Engine v1.7.1  
 \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*/

import wixLocation from "wix-location";  
import wixUsers from "wix-users";  
import { createClientRecord } from "backend/clientsCreate.web";

$w.onReady(() \=\> {

    wixUsers.onLogin(async (user) \=\> {  
        try {  
            const memberId \= user.id;  
            if (\!memberId) {  
                console.error("Signup: missing memberId");  
                return;  
            }

            /\* \------------------------------------------  
               Ensure Client exists (signup-only)  
            \-------------------------------------------\*/  
            const res \= await createClientRecord({ memberId });  
            if (\!res || res.success \!== true) {  
                console.error("Signup: client creation failed", res);  
                return;  
            }

            /\* \------------------------------------------  
               Redirect to request quote confirmation  
            \-------------------------------------------\*/  
            wixLocation.to("/request-quote");

        } catch (err) {  
            console.error("Signup error:", err);  
        }  
    });

});

