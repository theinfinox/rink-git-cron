# RINK Portal — Non-Tech Data Entry & Proofreading SOP
**For:** Junior Data Entry Staff, Interns, Proofreaders & Content Coordinators  
**Portals Covered:** RINK Instruments Portal & RINK Services Portal  

---

## 1. Quick Bookmarks (Open Directly From Here)

Keep these links bookmarked—you never need to touch code:

| Resource | Direct Link | When You Use It |
|---|---|---|
| **Live Website (Instruments)** | https://instruments.startupmission.in *(Staging: https://rink-inst.vercel.app)* | Check how published instruments look |
| **Live Website (Services)** | https://instruments.startupmission.in/services *(Staging: https://rink-inst.vercel.app/services)* | Check how published startup services look |
| **Master Sheet → `Main Data`** | https://docs.google.com/spreadsheets/d/1DMW9DfaLEMvNoL29Yvj7HR4e1SIGpn_QXvEhPdI4U8k/edit#gid=5695880 | Proofread/edit existing instruments |
| **Master Sheet → `Instituitiion list`** | https://docs.google.com/spreadsheets/d/1DMW9DfaLEMvNoL29Yvj7HR4e1SIGpn_QXvEhPdI4U8k/edit#gid=1583764603 | Add new research institutes, logos, GPS & type |
| **Master Sheet → `Subsidized`** | https://docs.google.com/spreadsheets/d/1DMW9DfaLEMvNoL29Yvj7HR4e1SIGpn_QXvEhPdI4U8k/edit#gid=641457189 | Update KSUM MoU concession rates & rate PDFs |
| **Instruments Intake Sheet (`Sheet1`)** | https://docs.google.com/spreadsheets/d/1yECxIL-BGmUiIIfLFeZWVT1Ot_qxaeE4clITiIugHE8/edit#gid=0 | Review/add new form-submitted instruments |
| **Services Sheet (`main_services`)** | https://docs.google.com/spreadsheets/d/1E9Pk8ZvWxlVju4H-rJ9KtbrbWKwuSZnreDhuezXbnoE/edit#gid=0 | Add, approve (`Approved`), or edit startup services |
| **Subsidized Rates Drive Folder** | https://drive.google.com/drive/folders/1YwKnovndm_3RioRpqURcs7lVgAEh9VOK | Upload or check subsidized fee-rate PDFs |
| **Public Intake Forms (Labs / Startups)** | *Managed by KSUM Program Coordinator* | Request current form links if sending to external labs or startups |
| **Uploaded Images / Logos (Drive)** | Individual Drive links live inside sheet columns | Open link in the cell and confirm sharing is **Anyone with the link → Viewer** |
| **Publish / Force Sync Button** | https://github.com/theinfinox/rink-git-cron/actions/workflows/cron-sync.yml | Click **Run workflow** for immediate sync |
| **Backend Live Status / JSON Index** | https://rink-git-cron.vercel.app/ | View synced row counts & endpoints |

---

## 2. How Everything Works (Visual Map)

You only ever edit **Google Sheets**. An automated robot wakes up every day at **5:30 AM IST** (or whenever you click **Run workflow**), downloads your approved rows + public images, and updates the website safely:

```mermaid
flowchart LR
    Edit["1. You Edit Google Sheets\n(Add / Proofread / Approve)"] --> Sync["2. Automated Sync Robot\n(5:30 AM IST Daily or Manual Run)"]
    Sync --> Safety["3. Automatic Safety Check\n(Blocks Drafts & Broken Links)"]
    Safety --> Live["4. Live on RINK Website\n(Refreshes Automatically)"]
```

---

## 3. Decision Guide: Which Sheet Tab Do I Open?

Follow the arrows before adding or editing any row:

```mermaid
flowchart TD
    Start["What do you need to update?"] --> Q1{"Startup Service\nor Research Instrument?"}

    Q1 -- "Startup Service" --> Svc["Open Services Sheet\nTab: main_services"]
    Q1 -- "Research Instrument" --> Q2{"New submission or\nmaster catalog edit?"}

    Q2 -- "New Lab / Startup Submission\n(Easiest)" --> Intake["Open Intake Sheet\nTab: Sheet1 (Auto ID & Auto Map)"]
    Q2 -- "Proofread Existing Catalog" --> Main["Open Master Sheet\nTab: Main Data"]

    Main --> Q3{"Is the Host Institute\nalready in Instituitiion list?"}
    Q3 -- "Yes (Exact Same Name)" --> Done["Done! Edit Main Data Only"]
    Q3 -- "No (Brand New Institute)" --> Inst["Add 1 Row in Instituitiion list\n(Logo, District, GPS) +\nSubsidized Tab (if MoU)"]
```

> [!IMPORTANT]
> **Two Completely Different Designs—Keep This in Mind:**
> - **Services (`main_services`) is 1 single flat table:** Startup name, service details, logo, photo, and contact all go in the **same row**.
> - **Instruments (`Main Data`) connects to `Instituitiion list`:** Machine details go in `Main Data`, while the college/institute's **official logo, GPS pin, and MoU status** come from `Instituitiion list`.

---

## 4. The 6 Golden Rules (Read Once Before Entering Data)

1. **Always Set Drive Images to "Anyone with the link can view"**  
   Right-click image in Google Drive → **Share** → **General access** → **Anyone with the link (Viewer)**.  
   *Test in an Incognito browser window: if it asks you to sign in, the portal cannot show the image.*

2. **Images Must Be Direct Image Files Only**  
   Paste single `.png`, `.jpg`, `.jpeg`, or `.webp` Google Drive file links (`drive.google.com/file/d/.../view`).  
   **NEVER paste** Google Drive folder links, PDF files, or company website links inside image/logo columns.  
   *(PDFs only go in `Subsidized` → `fee_rate_url`.)*

3. **Services Publish Gatekeeper: Use `Approved`, `Pending`, or `No`**  
   In `main_services`, **ONLY rows marked `Approved`** (or `Yes`) go live on the website.  
   If an entry still needs proofreading, set `approved` to **`Pending`** or **`No`**—it stays safely hidden until you change it to `Approved`.

4. **Repeat Startup Info on EVERY Services Row (No Blank Startup Cells!)**  
   If one startup offers 4 services across 4 rows, copy-paste `startup_name`, `district`, `address`, email, phone, logo link, and `approved` on **all 4 rows**.  
   *Why?* If startup cells are left blank on rows 2–4 and someone later sorts the sheet A→Z, those services will attach to the wrong company!

5. **Keep Startup & Institution Names 100% Identical**  
   `"Acme Bio Pvt Ltd"` and `"Acme Bio"` create **two duplicate cards** on the website. Copy-paste the exact existing name every time.

6. **Never Delete Column Headers or Switch Sheet Sharing to "Restricted"**  
   Never rename Row 1 headers or set a spreadsheet to Private/Restricted. *(The pipeline detects HTML login screens and stops safely without wiping the website, but updates will pause until sharing is restored.)*

---

## 5. How Your Links & Images Behave (Safety Flow)

Don't worry about crashing the website if a startup gives you a broken URL:

```mermaid
flowchart TD
    Img["Image / Booking Link in Sheet"] --> CheckImg{"Is Drive Image Public\n& Valid Image File?"}
    CheckImg -- "Yes" --> Fast["Converted to Fast WebP Image\n(Shown on Portal)"]
    CheckImg -- "No / Restricted / PDF / 404" --> SafeFallback["Safely Ignored (No Error!)\nShows Clean Sector Artwork / Initials"]

    Book["Instrument Booking Link"] --> Cascade{"Has Booking URL?"}
    Cascade -- "Yes" --> Btn1["Shows 'Booking link'"]
    Cascade -- "No" --> Step2{"Has Website?"}
    Step2 -- "Yes" --> Btn2["Shows 'Visit Website'"]
    Step2 -- "No" --> Step3{"Has Email or Phone?"}
    Step3 -- "Yes" --> Btn3["Shows 'Contact Institution'\nor 'Call Facility'"]
    Step3 -- "No" --> Hide["Hides Button Cleanly"]
```

---

## 6. Column Reference Cheat Sheets

### A. Services Sheet (`main_services`)

| Sheet Column | Need? | What to Enter | Watch Out For |
|---|:---:|---|---|
| `approved` | **YES** | `Approved` (publish) / `Pending` or `No` (hide) | **Only `Approved` (or `Yes`) goes live** |
| `Startup Name` | **YES** | Official startup name (repeat on every row) | Keep spelling identical across all rows |
| `KSUM UID` | Optional | Startup's KSUM unique ID (`KSUM-XXXX`) | Hidden/internal or badge display |
| `District` | **YES** | Pick from the 14 Kerala Districts (Section 7) | Avoid short forms like `TVM`, `Cochin` |
| `Booking link or official website` | Optional | Full link (`https://...`) | Leave blank if none (no `N/A`) |
| `Enquiry e-mail address` | **YES** | Valid contact email | One clean email address |
| `Enquiry phone number` | Optional | Valid phone / mobile number | Numbers only or `+91 ...` |
| `Upload the startup logo (PNG format)` | **High** | Public Drive link to **startup logo** | Must be *"Anyone with the link"* |
| `image_link` *(if added later)* | Optional | Photo of machine/lab | Needs `imageColumns` update by tech lead |
| `Sector/ Domain` | **YES** | Industry vertical (e.g. `Biotechnology & Life Sciences`) | Controls illustration theme |
| `Services Details` | **YES** | Service category (e.g. `Molecular Diagnostics`) | Put category name here |
| `column_12` *(Service Name)* | **YES** | Clear name of the service offered | Do not type `"Service Name"` here |
| `column_13` *(Service Description)* | **YES** | Plain description of what they test/deliver | Leave clean, avoid gibberish |
| `column_14` *(Equipment Used)* | Optional | Comma-separated instruments (`qPCR, ELISA`) | Separated cleanly by commas |
| `column_15` *(Certifications)* | Optional | e.g. `ISO 13485`, `NABL`, `GLP` | Leave blank if none (not `"Nil"`) |
| `column_16` *(Infrastructure)* | Optional | e.g. `In-house Laboratory`, `Clean Room` | Short label |
| `Address` | Optional | Physical startup / lab address | Repeat on every row |

---

### B. Instruments Master Sheet (`Main Data`, `Instituitiion list`, `Subsidized`)

#### Tab 1: `Main Data` (Equipment Catalog)
| Column | Need? | What to Enter | Notes |
|---|:---:|---|---|
| `id` | **YES** | Follow sequence (`inst_100869`...) | If left blank, system auto-assigns `inst_102000+` |
| `instruments` | **YES** | Clean official instrument name | e.g. `Scanning Electron Microscope` |
| `acronym` | Helpful | Short uppercase code (`SEM`, `XRD`, `HPLC`) | Leave blank if none (avoid dots `S.E.M.`) |
| `image_link` | **High** | Public Drive link to machine photo | Anyone with link = Viewer |
| `standardized_district` | **YES** | Exact 14 Kerala district name | Used directly by District filter menu |
| `name_of_facility` | Optional | Lab/centre name (`STIC`, `CIF`, etc.) | Shown as subtitle/detail |
| `institution_name` | **YES** | Full official university/institute name | Must match `Instituitiion list` |
| `institution_id` | **YES** | Matching ID (`INSTITUTE-100001` etc.) | Links logo, GPS coordinates & MoU |
| `website_booking_link` | **High** | Direct booking form/portal URL | Falls back automatically to site/email/phone |
| `website_booking_link_fallback` | Optional | Backup facility webpage URL | Used if primary booking link is empty |
| `enquiry_mail` / `enquiry_contact_number` | Helpful | Facility contact email & phone | Used when booking URL is missing |
| `tag` | *(Locked)* | **Intentionally excluded from website** | Keep untouched; do not expect tags on UI |

#### Tab 2: `Instituitiion list` (Logos, Maps & Institution Types)
| Column | Need? | What to Enter |
|---|:---:|---|
| `institution_id` | **YES** | Matches `Main Data` (`INSTITUTE-100XXX`) |
| `institution_name` | **YES** | Official institution display name |
| `logo_link` | **High** | Public Google Drive link to official emblem |
| `reason_classification` | **YES** | Institution category (e.g. `Kerala State Public University`) — comma-separated if multiple |
| `correct_provider_key` | **YES** | Short snake_case key matching classification (`state_univ`, `ini_iit`) |
| `latitude` / `longitude` | Helpful | Decimal coordinates (`10.0436`, `76.3248`) for Google Maps pin |

#### Tab 3: `Subsidized` (KSUM MoU Concessions)
| Column | Need? | What to Enter |
|---|:---:|---|
| `institution_id` | **YES** | Exact `INSTITUTE-100XXX` matching `Instituitiion list` |
| `ksum_mou_status` & `verification_status` | **YES** | `Yes` + `Verified` to show green **KSUM MoU Partner** badge & concession card |
| `discount_or_rate` / `eligibility` / `application_method` | **YES** | Clear discount summary, eligibility (`KSUM UID`), and how startups claim it |
| `source_url` / `fee_rate_url` | Optional | Official circular webpage or public Google Drive PDF fee chart |

---

### C. Instruments Intake Sheet (`1yECxIL...` → `Sheet1`)
Every approved row here automatically merges into **Main Data** with ID `inst_form_200001+`:
- Mapped columns: `instrumentation_details` → `instruments`, `institution_or_startup_name` → `institution_name`, `are_you_an_institution_startup` → `institution_type`, `district`, `address`, `enquiry_contact_number`, `enquiry_mail`, `website_booking_link`, `upload_logo_png_format` → `logo_link`, `column_12` → `tag`, `column_13` → `image_link`, `column_14` → `specifications`, `name_of_facility`.
- Just verify the submitted **Drive links (`column_13` image & `upload_logo_png_format` logo)** are public and clean up typos in the equipment/startup name.

---

## 7. Official 14 Kerala District Spellings (Use Exact Spelling)

| Zone | Exact Spellings to Use | Avoid These Variations |
|---|---|---|
| **South** | `Thiruvananthapuram`, `Kollam`, `Pathanamthitta` | `Trivandrum`, `TVM`, `Quilon` |
| **Central** | `Alappuzha`, `Kottayam`, `Idukki`, `Ernakulam`, `Thrissur` | `Alleppey`, `Cochin`, `Kochi`, `Trichur` |
| **North-Central** | `Palakkad`, `Malappuram` | `Palghat` |
| **North** | `Kozhikode`, `Wayanad`, `Kannur`, `Kasaragod` | `Calicut`, `Cannanore`, `Kasargod` |

*(Setup Tip for Leads: In Google Sheets, select the column → **Data → Data validation → Dropdown** and lock `approved` to `Approved, Pending, No` and districts to the 14 names above so juniors cannot mistype them.)*

---

## 8. 30-Second Proofreader Checklist & Troubleshooting

```text
BEFORE FINISHING YOUR BATCH:
[ ] 1. Test Drive links in an Incognito tab -> image loads without Google sign-in.
[ ] 2. Services sheet: 'approved' column says 'Approved' on every ready row.
[ ] 3. Services sheet: Startup Name, District, Email, and Logo are filled on EVERY row (no blank child rows).
[ ] 4. New institute added to Main Data? -> Added matching row in 'Instituitiion list'.
[ ] 5. Empty fields are actually blank (delete words like "NA", "None", "Nil", "-").
[ ] 6. Wait for 5:30 AM IST sync, OR click GitHub Actions -> 'Run workflow'.
```

### Quick Troubleshooting
- **"My new Service row didn't show up!"**  
  Check `approved` column: is it spelled exactly **`Approved`** (or **`Yes`**)? Blank, `Pending`, `Hold`, and `No` stay hidden.
- **"An instrument or startup shows initials/illustration instead of the photo/logo."**  
  The Google Drive file link is either **Restricted**, **404 deleted**, or points to a **Drive folder / PDF** instead of an image file. Fix the sharing permission to *"Anyone with the link"*, then click **Run workflow** in GitHub Actions.
- **"I edited the sheet 10 minutes ago—why isn't the website updated yet?"**  
  Sheets sync automatically once daily at **5:30 AM IST**. To update right away, click **Run workflow** on [GitHub Actions](https://github.com/theinfinox/rink-git-cron/actions/workflows/cron-sync.yml), wait ~1 minute for the green checkmark, then refresh the website after ~60 seconds.
