# German Commercial Register (`handelsregister.de`) — HTTP Protocol, Policies & Benchmark Brief

Self-contained technical specification for upgrading a `handelsregister.de` document downloader from Selenium to pure HTTP (`requests` + `lxml`), including official portal rules, JSF/PrimeFaces request formats, benchmark timings, and recommended DB-diff architecture.

---

## 1. Official Portals, APIs & Legal Restrictions

No free official public REST API exists for downloading German corporate filings (such as Articles of Association / *Satzung* or List of shareholders / *Gesellschafterliste*) from any of the three official portals:

### `handelsregister.de` (*Gemeinsames Registerportal der Länder*)
- Operated by **Land Nordrhein-Westfalen** on behalf of all state justice administrations (*Landesjustizverwaltungen*); administered by **Amtsgericht Hagen — Servicestelle Registerportal** (Heinitzstr. 42, 58097 Hagen | `+49 (0)2331 985 112` | `service@handelsregister.de`).
- **`bundesAPI/handelsregister`** (GitHub) is unofficial and **only implements search** via `mechanize` (DK document download is an unimplemented `# TODO`).
- **Official *Nutzungsordnung* (`https://www.handelsregister.de/rp_web/information/welcome.xhtml`):**
  - **Ziffer 2:** Governed by § 9 HGB, §§ 52/53 HRV, § 156 GenG, § 5 PartGG, §§ 79/707b BGB, §§ 33/36 VRV.
  - **Ziffer 3:** Access is allowed through *individual lookups* (*"einzelne Abrufe"*); systematic retrieval to build, expand, or update parallel full/partial registers is prohibited.
  - **Ziffer 5:** *"Es ist unzulässig, mehr als 60 Suchen oder Aufrufe von Rechtsträgern pro Stunde im Registerportal vorzunehmen."* Applies equally to manual browsers, Selenium, and HTTP scripts.
  - **Ziffer 6:** Portal terminates sessions and blocks IPs on suspected violations or overload.
  - **Ziffer 7:** Higher legitimate volume requires a **Whitelist-IP** application to the *Servicestelle Registerportal beim AG Hagen* (stating scope and purpose).
- **Exact counting ambiguity:** Ziffer 5 does not publish the server's exact counter formula. Independent IHK guidance (`ihk.de`) treats individual document retrievals (*Abrufe*) as counted against 60/hour and confirms bulk/package downloads are disallowed. Use conservative counting (`search` + `dk_open` + `doc_download` = 1 slot each) unless written clarification from AG Hagen states otherwise.

### `unternehmensregister.de` (Bundesanzeiger Verlag GmbH)
- No free public read API. Its *Webschnittstelle* (§ 8 Abs. 3) is for B2B *submissions* in XML/XBRL/iXBRL under separate contracts.
- Per its official terms (`D061_UReg_nutz_0118_de.pdf`):
  - **§ 3 Abs. 6:** Routes commercial register originals (`AOA`/`LOS`, § 8b Abs. 2 Nr. 1–3, 11–12 HGB) into the **same state judiciary backend** (*Landesjustizverwaltungen* / `handelsregister.de`).
  - **§ 6 Abs. 2:** Logs all retrievals for 6 months to detect and block abuse.
  - **§ 7 Abs. 3:** Prohibits using retrieved data to build or maintain a parallel register.

### `e-justice.europa.eu` (BRIS)
- Exposes basic live company metadata (name, legal form, EUID, status, registered office) for free.
- Does **not** expose German `Gesellschafterliste` as structured data or provide an open bulk REST API for German `AOA`/`LOS` PDFs; it bridges back to national registers.

---

## 2. Pure-HTTP Protocol for `handelsregister.de` DK Filings (No Browser Required)

The portal uses **JSF / PrimeFaces** with server-side `javax.faces.ViewState` and `JSESSIONID`. All `DK` document listing and downloading works directly with `requests` + `lxml`.

### Critical HTTP Rules
- **Always send `Connection: close`.** The server (`Apache-Coyote/1.1`) sends `Connection: close`; reusing keep-alive sockets causes `RemoteDisconnected` errors.
- Maintain a `requests.Session` (stores `JSESSIONID`), send `Origin: https://www.handelsregister.de`, `Referer: <previous_page_url>`, and a standard browser `User-Agent`.
- Set `Accept-Language: en-US,en;q=0.9,de;q=0.8` for English labels (keep both English and German category keywords as fallback).
- Extract and carry forward the latest `javax.faces.ViewState` from every full HTML response **and** every AJAX XML `<partial-response>`.
- Extract action URLs (`<form action="...">`) and PrimeFaces button IDs (e.g., Download button `name`) dynamically — never hardcode generated `j_idt*` IDs.
- Preserve any existing environment proxy / CA certificate settings in your HTTP session.

### Step-by-Step Request Sequence

1. **Initialize session:**
   - `GET https://www.handelsregister.de/rp_web/welcome.xhtml`
   - Capture `JSESSIONID`, `javax.faces.ViewState`, and `naviForm` action URL.
   - *(Do not treat homepage news-banner text mentioning BY/NI outages as a request failure.)*

2. **Open Extended Search:**
   - `POST <naviForm action>` with:
     - `naviForm=naviForm`
     - `naviForm:erweiterteSucheLink=naviForm:erweiterteSucheLink`
     - `javax.faces.ViewState=<vs>`
   - Lands on `/rp_web/erweitertesuche/welcome.xhtml`.
   - Parse `<select name="form:registergericht_input">` once per session (~150 options mapping court name → internal code, e.g., `R1101` = Düsseldorf). Normalize aliases such as `Berlin (Charlottenburg)` / `Charlottenburg (Berlin)` and `Bad Homburg v.d.H.`.

3. **Search by exact register ID:**
   - `POST <form action>` with:
     - `form=form`
     - `suchTyp=e`
     - `form:schlagwoerter=""`
     - `form:schlagwortOptionen=1`
     - `form:NiederlassungSitz=""`
     - `form:registerArt_input=<HRB|HRA|...>`
     - `form:registerNummer=<number>`
     - `form:registergericht_input=<court_code>`
     - `form:rechtsform_input=""`
     - `form:staat_input=""`
     - `form:postleitzahl=""`
     - `form:ort=""`
     - `form:strasse=""`
     - `form:ergebnisseProSeite_input=10`
     - `form:btnSuche=""`
     - `javax.faces.ViewState=<vs>`
     - *(Optional: `form:auchGeloeschte_input=on` to include closed/deleted register sheets.)*
   - Parse rows from `//table[@role="grid"]//tr[@data-ri]`; grab the `id` of the `<a>` whose text is `DK` (other links: `AD`, `CD`, `HD`, `UT`, `VÖ`, `SI`).

4. **Open `DK` page:**
   - `POST <ergebnissForm action>` with:
     - `ergebnissForm=ergebnissForm`
     - `<dk_link_id>=<dk_link_id>`
     - `javax.faces.ViewState=<vs>`
   - **Overload check:** if redirected to `/rp_web/documents/error.xhtml?cid=...` (or response mentions *"Überlastung"* / *"begrenzte Anzahl an Abrufen"*), mark as transient court/portal overload, skip, and queue for retry.

5. **Expand the lazy-loaded `DK` tree (PrimeFaces AJAX):**
   - The `DK` widget (`dk_form:dktree`) uses `dynamic: true, cache: true`. The initial `DK` HTML **only contains collapsed root nodes** (`0`, `0_0` = *Documents on register number*, `0_1` = *Documents accepted from Amtsgericht ...*). Individual filings and dates are **not** present in that initial response — each folder expansion sends an AJAX `POST` to `<dk_form action>` (the same URL, which is why the browser address bar does not change in Selenium).
   - **AJAX headers:**
     - `Faces-Request: partial/ajax`
     - `X-Requested-With: XMLHttpRequest`
     - `Referer: <dk_url>`
     - `Origin: https://www.handelsregister.de`
   - **Expand node body:**
     - `javax.faces.partial.ajax=true`
     - `javax.faces.source=dk_form:dktree`
     - `javax.faces.partial.execute=dk_form:dktree`
     - `javax.faces.partial.render=dk_form:dktree`
     - `dk_form=dk_form`
     - `dk_form:dktree_scrollState=0,0`
     - `dk_form:dktree_expandNode=<rowkey>`
     - `javax.faces.ViewState=<vs>`
   - Response is XML `<partial-response>` containing `<update id="dk_form:dktree"><![CDATA[...]]></update>` and `<update id="...javax.faces.ViewState..."><![CDATA[<new_vs>]]></update>`.
   - Expand `0_0` → read category folders (`0_0_0`, `0_0_1`, ...) → expand **only the categories you need** (e.g., `Articles of Association` / `Gesellschaftsvertrag` / `Satzung` and `List of shareholders` / `Gesellschafterliste`). Handle 1 extra nested subfolder level if a category has non-leaf children (skip `Other deeds` entirely when you do not need `LOE` / *Übernehmerliste*).

6. **DB-diff check (before downloading anything):**
   - Parse every leaf `<li data-rowkey="...">` label and date (`DD/MM/YYYY`, `DD.MM.YYYY`, or `YYYY-MM-DD`). Note that some filings are undated (`<Date of admission unknown>`).
   - Compare `(category, leaf_label, doc_date)` against your existing database.
   - **If unchanged:** stop right here — **zero `select` or `doc_download` calls**, record `NO_NEW_FILINGS`.

7. **Select leaf & download (only for new filings):**
   - **AJAX select `POST`** to `<dk_form action>` with the same AJAX headers plus:
     - `javax.faces.partial.render=dk_form:detailsNodePanelGrid dk_form:dktree dk_formInfobox`
     - `javax.faces.behavior.event=select`
     - `javax.faces.partial.event=select`
     - `dk_form:dktree_instantSelection=<leaf_rk>`
     - `dk_form:dktree_selection=<leaf_rk>`
   - Parse the dynamic Download button `name` from the returned `dk_form:detailsNodePanelGrid` HTML.
   - **Download `POST`** to `<dk_form action>` with:
     - `dk_form=dk_form`
     - `dk_form:dktree_selection=<leaf_rk>`
     - `dk_form:dktree_scrollState=0,0`
     - `dk_form:radio_dkbuttons=true` (or `false`)
     - `<download_btn_name>=""`
     - `javax.faces.ViewState=<vs>`
   - Read filename from `Content-Disposition` (`filename*=` / `filename=`). Validate magic bytes:
     - `%PDF-` → PDF
     - `PK\x03\x04` → ZIP (typically wraps `.pdf`, `.tif`, or `.tiff`)
     - `II*\x00` / `MM\x00*` → TIFF
   - Reject `0`-byte or HTML responses (session expired / error page) and re-sync `ViewState` if HTML is returned.

8. **Move to next company:**
   - `POST <naviForm action>` with:
     - `naviForm=naviForm`
     - `naviForm:erweiterteSucheLink=naviForm:erweiterteSucheLink`
     - `javax.faces.ViewState=<vs>`
   - Reuses the session cleanly — no cookie wipe needed unless a session-expired notice occurs.

### Request Count per Company (`AOA + LOS` via Pure HTTP)
- **DB-diff check only (no new filings):** `5` lightweight POSTs (`search` + `dk_open` + expand `0_0` + expand `AOA` + expand `LOS`) ≈ **`6–7 s` total**.
- **Per genuinely new filing downloaded:** `+1` AJAX `select` (`~0.64 s`) + `+1` `doc_download` (`~12–23 s` server-side).
- **Avoid duplicate folders:** `Notification after registration` and `Notification after receipt` can return the exact same document ID (observed on Robert Bosch GmbH: identical `249,174 B` ZIP / doc `46934355`).

---

## 3. Live Benchmark Numbers: Pure HTTP vs. Selenium

Measured directly against `handelsregister.de` strictly below the 60/hour cap (`0` IP blocks / rate-limit events across all runs):

| Step / Metric | Pure HTTP (`requests` + `lxml`) | Selenium (`Chrome`, `0.4–1.0 s` click gap, kept session) |
| :--- | :--- | :--- |
| `search` | **`1.24 s` median** (`1.22–1.31 s`) | `2.95 s` median (`2.10–9.29 s`) + ~`15–20 s` UI setup |
| `dk_open` | **`3.16 s` median** (`2.13–3.26 s`) | `4.13 s` median (`3.00–73.66 s` spike on Frankfurt) |
| Tree expand / `tree_read` | **`0.59 s` per AJAX expand (~`2–4 s`/company)** | **`36.3 s` median (`25.6–49.5 s`/company)** |
| `doc_download` | **`13.6 s` median** (`12.1–23.5 s`) | `15.5 s` median (`2.8–35.8 s`) |
| `company_total` (`AOA + LOS` on Bosch) | **~`34.5 s`** *(projected from step logs)* | **`116.4 s`** (`1m 56s`) |
| File integrity (Bosch `AOA` & `LOS`) | `978,151 B` & `91,608 B` ZIP (valid PDF/TIF) | Identical `978,151 B` & `91,608 B` ZIP |
| Request overhead | Low (no browser RAM, no stale elements) | High (DOM flakiness, root-not-found skips) |

### Key Trade-offs & Observations
- **Server-side download latency (~`12–23 s` floor) dominates actual file downloads** in *both* HTTP and Selenium (even a `41 KB` ZIP took `12.1 s` from Stuttgart; smaller Berlin/Dresden files downloaded faster at `2.8–7.5 s`).
- **Selenium's main extra cost is `tree_read` (~`10×–20×` slower than HTTP AJAX)** — especially when expanding `Other deeds` subfolders — plus form-fill/page-load overhead and brittle DOM waits.
- **Court outages are intermittent and state-dependent, not permanent:**
  - `München / BY`: returned `error.xhtml` overload in one run, then succeeded (`AOA` `1.09 MB` + `LOS` `56.9 KB`) in the next.
  - `Hannover / NI`: returned `error.xhtml` in `3.5 s` (skip & retry later).
  - `Frankfurt am Main / HE`: succeeded cleanly in one run, stalled `73.7 s` and missed the tree root in another.
  - `Stuttgart / BW`, `Berlin (Charlottenburg) / BE`, `Dresden / SN`: fast and reliable.
  - Official live `Statushinweise` also flag `SI` (XML) outages in **Bayern** and **Niedersachsen**, and partial `SI` degradation in BW, HE, NW, SN, ST, MV.

---

## 4. Delays, Pacing & Compliant Throughput Rules

### Settings to Adjust (Within the `≤ 60/hour` Ceiling)
- **Reserve only what a company needs** (e.g., `2` slots for a DB-diff check, `4` slots for `AOA + LOS` download) instead of reserving `10` slots upfront (which causes long premature sleeps near the end of each hour).
- **Reuse the session across companies** (navigate back to extended search) instead of opening fresh tabs and clearing cookies on every row; reset only on explicit session-expired / `ViewExpiredException` responses.
- **Skip `Other deeds` subfolders** unless you specifically need `LOE` (*Übernehmerliste*).
- **Use short request spacing (`0.5–1.5 s`)** between pure-HTTP requests while enforcing the **rolling 3,600 s cap (`≤ 60` portal actions/hour)**; avoid stacking `1–4 s` sleeps on every UI click plus long `10–15 min` breaks on top of the hourly limiter.
- **Auto-skip overloaded courts (`error.xhtml` / 5xx / timeout)** after `1–2` failures into a retry queue so one degraded court never blocks healthy courts.
- **Detect stop/block keywords immediately** (HTTP `403`/`429`, `ip address is blocked`, `ip-adresse ist gesperrt`, `zugriff verweigert`, `too many requests`, `mehr als 60`, `zu viele abfragen`, `captcha`) and halt cleanly with full CSV/JSONL logging.
- **Make the hourly limit configurable** via CLI flag (default `≤ 60/hour`; adjustable only if operating under an approved Ziffer 7 Whitelist-IP).

### Expected Compliant Hourly Volume (Pure HTTP, `AOA + LOS`, Conservative Counting)
Counting `search` + `dk_open` + `doc_download` as 1 slot each:
- **Pure DB-diff (0 new filings):** `2` actions/company → **~`30` companies/hour checked** (~`3.5 min` active runtime/hour).
- **1 new filing (`AOA` or `LOS`):** `3` actions/company → **~`20` companies/hour**.
- **2 new filings (`AOA` + `LOS`):** `4` actions/company → **~`15` companies/hour**.
- **Mixed watchlist (~15% updated):** **~`26–28` companies/hour** (~`3.5–4 hours` for `100` companies, unattended).

---

## 5. Implementation Checklist for Updating the Downloader

1. Add a **pure-HTTP backend** implementing the 8-step JSF/PrimeFaces flow (`requests` + `lxml`, `Connection: close`, dynamic `ViewState` & button IDs, AJAX tree expansion, existing env proxy/CA preserved).
2. Add a **`--categories AOA,LOS`** filter and a **DB-diff manifest check** (`--known-filings`) comparing `(category, leaf_label, doc_date)` right after expanding the `AOA`/`LOS` folders — emitting `NO_NEW_FILINGS`, `NEW_FILING_DOWNLOADED`, or `COURT_OVERLOAD_RETRY` per company.
3. Add **ZIP extraction + magic-byte validation** (handling `.pdf`, `.tif`, `.tiff`) and **per-request JSONL/CSV logging** (`action`, `company`, `court`, `state`, `elapsed_ms`, `http_status`, `bytes`, `category`, `doc_date`, `outage_hit`, `rate_limit_hit`, `error`).
4. Replace large company reserves, per-row cookie wipes, and fixed multi-minute breaks with a **configurable rolling 3,600 s limiter** (default `55–60/hour`) and a **retry queue for transient `error.xhtml` courts**.



Currently we have the German downloader, Germany processor, Qura uploader, and one thing for valuations and cap tables. And we have advanced lookup function by pulling metabase data and creating cap tables currently. But what we are going to tune is there are lots and lots of files. There are lots and lots of dependent files. There are duplicate files and primarily it has one major problem. And a few other problems including, say for example, if I download a few filings partly or some registry is not been able to access and a few are processed by the Captable, you didn't process the Captable due to many issues in between each layer. The reason being is not just any single point of thing which is going wrong, but there is been like things going different of in between many of these processes. And if I rerun it again, so for example, if some filing download is been like failed, if I redownload, then it becomes again a duplicate log or something there. I want to capture those data, say for example, each stage wherever it is filed, and with a single command, I want to rerun it because once I export the data from Jira for processing, say for example, if it is 150 companies, okay, and those data has to be processed. What currently happening right now is there is a lots and lots of duplicates has been happening over there. Means currently it uses And prepare cap table and valuation for whatever the company which I've been providing. Say for example, in Jira ticket, it has been like raised for deal ID and in Jira for cap tables, it is for per cap table, not for deal. A company may have two deals and a company might have only one new cap table which has to be looked upon. And on top of that, if we go and look into it for the same filing company three times, we were like hitting our download limit on the registry site first of all, and we are using the compute and kind of re-running the same files and processing it over and over again. Sometimes it is becoming really, really complicated to process as well. So for now, we clearly going to separate two input fields. One is valuation list and another one is cap table list, and we going to process them separately. How and why? The why is, as we know, for to reduce these filing rates and things. And on top of that, to making sure that we are not hitting the registry's limits, we want to be within that limit. And instead of going and manually checking and downloading each file, what we will be doing? We already have the filing which is available in our database. Okay? What we are going to do is we will check whether the filing is been tagged with any cap table or any valuation. If in case it is a valuation, any valuation. If the filing is not there and it is not tagged to any cap table, okay, and the new date is available in Qura. Say for example, if 11/11/2026 is available in our database, but the cap table is not prepared for that. In that case, we should say filing already available with no cap table. For this, the process has to prepare a new cap table by using already existing file and the documents. Okay? But if say for example, if there is a new filing, mostly in case of cap tables, it won't happen. Whenever a filing is uploaded into that company's profile, most probably cap table will be prepared and tagged to it. This mainly applies for valuation as it depends on multiple LOEs for processing. So with the current input what I will be feeding you is in and out of an portfolio and all the deals associated with it. I will share the map and the connection of a HTML as well. You can refer it. And once everything is been like done, we will build a comprehensive model and input file, how the output has to look like, how the error has to look like. Say for example, if a registry is not been able to access, if something is been like failing, how it has to be processed? Because like each and every single time, say for example, the row number two has failed, the row number seven from the input file has failed. We can give in ranges, but I cannot just like 10, seven and from the run report redoing is a very hectic task. So we will find a way to process it because whenever there is a file here, it is in a batch. Okay. Say for example, 150 eradicate, I will say it as a batch one. Okay. Then next we will be processing the batch two. Okay. But if I want to check only the batch one failures, I want to I was able to do it. That is the sort of a build which we have to develop. And also we have to make sure From the downloader point of view registry, instead of going and opening and hitting the HTTP limit, we can keep it as simple as possible. By sending an HTTP request, we we will be checking the document available there and in our database. If the new document is available, then only we'll download. By this way, we will be saving a lot of HTTP calls and we will be able to process even more volume of data. And the one hour within that one hour limit, we will be able to do furthermore. So for example, instead of taking an hour to complete download of 15 20 profile, we will be able to do it in three, four minutes or five minutes maximum. And then the reset time will be even faster. So we will be benefited in this way as well. So this is the one use case.
