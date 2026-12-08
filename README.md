# Banking Wallah — Daily Current Affairs Bilingual PDF Studio (EN & HI)

An interactive web app to select **any exact date on a Calendar**, search news across **Banking, RBI, SEBI, Economy, PIB, MoUs, Appointments, Defence & Sports topics**, build **draft sub-pointers (`❖`)** and **Static GK facts (`❖`)** in both **English** and **Hindi (`हिंदी`)**, upload or generate custom banners, and export both A4 PDFs with exact Page 1 Test-Pass promotional banners.

## ✨ New Features in v3 (Calendar + Exact-Date Topic Search)
1. **100% Exact-Date Enforcement**:
   - **26th Oct 2026 Edition**: Strictly 10 verified items dated **26 October 2026** (RBI Variable Rate Repo VRR Auction, EAAA India ₹1,200 Cr IPO Opening & Jio IPO Allotment, PSU Banks Q2 Focus, 12th BRICS Parliamentary Forum at Parliament House, Indian Navy Swavlamban 2026 & Swavlamban 5.0 release, 13th ADMM-Plus & SIMBEX-2026 Sea Phase conclusion, Telangana Aerospace & Defence Policy 2.0, NITI Aayog 25-Year Infrastructure Assessment, Lucknow Shram Samvad & Vigilance Awareness Week Integrity Pledge, and Maharishi Valmiki Jayanti & J&K Accession Day).
   - **25th Oct 2026 Edition**: 10 items dated **25 October 2026** (PM Modi inaugurates RBI Tier-IV Data Centre & Cybersecurity Training Institute in Bhubaneswar, RBI Money Market Operations & CCIL Forex Reporting review, Arvind Limited Garment Facility in Varanasi, National Urban Conclave 2026 conclusion in Bhubaneswar, India–Russia Bilateral Parliamentary Dialogue in New Delhi, INS Trishul PASSEX in Civitavecchia Italy, IAF Aerial Display-2026 at Namo Ghat Varanasi, and PM Modi's tribute to India's record 114 medals at Asian Para Games 2026, the Swavlamban 2026 curtain-raiser, and a Banking & Corporate Digest).
   - **24th Oct 2026 Edition**: Strictly 8 verified items dated **24 October 2026** (SEBI MAC/IP Trading Terminal Safeguards & AI Rules, RBI $721B Forex & $105.8B Gold Reserves + Jio ₹30,213 Cr IPO completion, NICDC BIMCGL Gaya & Bihar 100-Point Bank Performance Index topped by IDFC FIRST Bank, Parliamentary Standing Committee 46 Economic Subjects & NSO PLFS reform, 11 Crore Digital Farmer IDs under AgriStack, CBC 3rd Sādhana Shrinkhla in Lucknow & AATAL Lab in Delhi, J&K Chief Secretary Dr. Sajjan Singh Yadav & Prof. Ashoke Sen's Oskar Klein Medal, and P.V. Sindhu French Open Semifinal + 81st UN Day / World Polio Day / 64th ITBP Day).
   - **23rd Oct 2026 Edition**: Exact 10 reference articles from the attached 23rd Oct English & Hindi PDFs + RBI's 23 Oct Basel III Leverage Ratio Amendment Directions.
2. **Interactive Calendar & Topic Search**:
   - Pick any date on the visual month calendar or `<input type="date">`.
   - Toggle between **Exact Selected Date Only (00:00–23:59)** and **Previous Day's News (Morning Digest Mode)**.
   - Filter by 10 exam topic checkboxes or enter custom keywords, and fetch live date-bounded news via Google News RSS (`after:`/`before:`) & GDELT 2.0 API.

## 📄 Upload your own news file
Click **Upload News File** and choose a `.docx` or text-based `.pdf` (old `.doc` and scanned PDFs are not supported). Layout expected:
1. Date near the top, e.g. `8 December 2026`
2. Category heading, e.g. `Banking and Finance`
3. Numbered headline, e.g. `1. Headline`
4. One image, then bulleted pointers
5. A line reading `Static GK Facts`, then its bullets

Your English text is used as written. Hindi is machine translated, so proofread it. Bold inside pointers is not carried over.

## ⚠️ Before you publish a PDF
- Live search results are **unverified drafts**. They are filtered by publication date (IST), which may differ from the event date.
- If nothing is found, the app says so and keeps your previous draft.
- `[NEEDS REVIEW]` means pointers must be written by hand. `[अनुवाद बाकी]` means translation failed.
- Static GK in live and imported items reflects 8 December 2026 and does not update itself. Re-check office-holders and rates, especially for older dates.

## 🚀 How to Publish on GitHub Pages
1. Create a new GitHub repository (Public) and upload the extracted files from this ZIP (`index.html`, `README.md`, `.nojekyll`).
2. Go to **Settings → Pages → Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
3. Your live team link will be ready at `https://<your-username>.github.io/<repo-name>/` in ~60 seconds.
