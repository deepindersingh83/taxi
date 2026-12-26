# Taxi Peninsula — WordPress theme

A WordPress theme for a Melbourne wheelchair taxi service. It includes online bookings, a bookings manager, driver job sheets, SMS and payment integrations, and a blog.

- **Phone:** 0468 323 211 · **Email:** support@taxipeninsula.com.au
- **Theme folder:** [`taxi-peninsula/`](taxi-peninsula)
- **Requires:** WordPress 6.3+ and PHP 7.4+. Tested on WordPress 7.1 and PHP 8.4.

## Features

### v2.16.2 — fixes from Search Console
- **Duplicate pages removed:** running "Add the new pages" twice at the same time had made copies such as `/places/foxeys-hangout-2/`.
  - On update, each copy goes to the bin and its address redirects permanently to the original.
  - The import now runs only once at a time, and the button locks after one click.
- **No more pointless route pages** such as "Avalon Airport to Avalon Airport" or "Frankston Station to Frankston": a place under 2 km from a suburb gets no route page from it. Those addresses redirect to the place page.
- **Addresses with "?" in them are kept out of Google's index** (Google can still follow their links). That covers language switches (`?lang=zh`), pre-filled booking links and junk codes such as `?z=4905046229`. The plain page keeps its ranking.
- **The removed blog post** `/mornington-peninsulas-trusted-ndis-transport-services/`, which Google still showed, now redirects to the NDIS & aged care page.

### v2.16.1 — live Google reviews: clear errors and a fallback
- **Test & troubleshoot shows Google's own reason** when reviews can't be loaded, with what to change. The causes it recognises:
  - the key is restricted to websites or to other IP addresses;
  - Places API (New) is not enabled for the key;
  - the project has no billing account;
  - the key is wrong;
  - the Place ID is wrong.
- **Older Places API as a fallback:** if Places API (New) isn't switched on for your key, the theme tries the older Places API.
- **New optional "Google key for reviews"** for sites whose Maps key only works in browsers.
- **"Find your Google Place ID"** now shows Google's error instead of "No matches".

### New in v2.16 — office-only SMS and a quick booking form
**SMS: office alerts only** (Settings → SMS)
- **New "Office alerts only" option:** only your office mobile(s) get texts.
  - Customers and drivers get no SMS at all: no codes, confirmations, reminders or "on my way" texts. Codes and updates go by email instead.
  - This keeps SMS costs down.
- **Several office numbers:** separate them with commas, e.g. you and a dispatcher.
- **More detail in the new-booking text:** wheelchairs, passengers, vehicle, the fare estimate and the first part of the notes. For example: `New booking TP-ABC123: Thu 26 Nov 10:30am, Ann Smith (0433 221 199). 2 Bay St, Frankston → Frankston Hospital. 1 wheelchair, WAT. Est $38–$48. Notes: Ward 4 West`.

**Quick booking form** (Settings → Quick booking form)
- **Everything on one short screen:** pick-up, drop-off, date and time, "wheelchair? yes / no", name, mobile, and one tick to accept the terms. Put `[tp_quick_booking]` on any page, e.g. an ad landing page, a hotel page or the sidebar.
- **Per page** you can change the heading and fill in an address: `[tp_quick_booking heading="Airport transfer" dropoff="Melbourne Airport"]`.
- **Edit the form in Settings:**
  - the heading, the text under it and the button;
  - whether email, passengers, return time, flight number and notes are hidden, optional or required;
  - the vehicle to use when the wheelchair question is hidden;
  - up to **three questions of your own** (e.g. "Ward or clinic?"), optional or required. The answers are added to the booking notes.
- **Bookings from it are normal bookings:** the same checks, office SMS, emails, dispatch and reports.

### New in v2.15 — fare and route guides, Link partners
**24 written fare and route guides for the blog** (added with the Dashboard's "Add the new pages" button)
- **Trips:**
  - Airports: Rye, Sorrento, Rosebud, Mornington, Frankston and RACV Cape Schanck to Melbourne Airport; the Peninsula to Avalon.
  - Places: Peninsula Hot Springs, a Red Hill winery day, Arthurs Seat Eagle, the Sorrento–Queenscliff and Stony Point ferries.
  - Hospitals: Frankston Hospital, cataract surgery at the Eye and Ear, Peter Mac, Monash Medical Centre.
  - Events: race day at Mornington, footy at the MCG, cruises from Station Pier.
- **Guides:** going home from hospital, MPTP explained, wheelchair taxi or standard taxi, maxi taxis for groups, late-night taxis home.
- **Schedule:** four are published straight away, then one every week at 9am, so the blog keeps getting fresh posts. They go in a new "Fare & route guides" category; change any dates under Posts.
- **Trip-facts box:** each trip guide has a box with the distance, drive time and a **fare estimate from your own rates** (Bookings → Settings → Fares), plus a "Book this trip" button with both addresses filled in. The numbers update when your rates change.
  - Use it anywhere: `[tp_trip_facts from="Rye" to="Melbourne Airport"]`. `from` and `to` can be a suburb or a place page name.

**Marketing → Link partners**
- **Every hotel, winery, venue and ferry page** in one list, with:
  - a ready-written email asking them to link to their page as "Getting here by taxi" (**Open email** opens your email app, or **Copy email**);
  - the link code to paste on their site;
  - a status (not asked, asked, follow up, linked, declined) and notes;
  - **Check**, which looks for your link on their page and marks it as linked.
- **Nothing is sent from the website:** you send the emails yourself.

### New in v2.14 — clearer page addresses, 150+ new pages and legal pages (v2.14.1)
**One folder for each kind of page.** Old addresses redirect permanently (301) in one step, so rankings, shared links and printed QR codes keep working.

| Page | Old address | New address |
|---|---|---|
| Suburb | `/wheelchair-taxi/sorrento/` | `/locations/sorrento/` |
| Suburb + service | `/wheelchair-taxi/sorrento/airport-transfers/` | `/locations/sorrento/airport-transfers/` |
| Council area | `/council/frankston-city/` | `/locations/council/frankston-city/` |
| Hospital, airport, hotel… | `/wheelchair-taxi-to/frankston-hospital/` | `/places/frankston-hospital/` |
| Route | `/wheelchair-taxi-to/frankston-hospital/from-rye/` | `/routes/rye-to-frankston-hospital/` |
| Lists | `/our-services/`, `/places-we-go/` | `/services/`, `/places/` |

- **Old links in your posts, pages and menus** are rewritten as the page is shown; nothing in the database changes.
- **Test & troubleshoot** (Marketing & SEO) counts posts and menu links that still use an old address.

**Content pack: pages written for your site**
- **Dashboard → "Add the new pages"** (also on the Areas, Place pages and Services screens) publishes them in one click.
- **43 suburbs and towns**, including every Southern Peninsula and Western Port town (Capel Sound, McCrae, Blairgowrie, Red Hill, Main Ridge, Flinders, Balnarring, Crib Point…). Each has about 300 words of local introduction, getting-around notes, places people travel to and three local questions. Your existing 16 suburb pages get the same, wherever they were still empty.
- **Places:** public and private hospitals across the Peninsula and Melbourne (Royal Victorian Eye and Ear, Peter Mac, The Alfred, Monash…), airports (Melbourne, Avalon, Moorabbin, Essendon Fields), ferry terminals and Station Pier, stations, shopping centres, hotels and resorts, wineries and breweries, and venues (Peninsula Hot Springs, MCG, Flemington…).
- **Services:** richer pages for the six existing services, plus Local taxi service, Winery tours, Hotel & resort transfers and Weddings. Parcel delivery and Pet transport are added as drafts — publish them only if you offer them.
- **Nothing you wrote is overwritten.** Existing pages only get the parts that are still empty. Place drafts that still have [CONFIRM] notes from the old suggestions are filled in and published.
- **No near-duplicate pages:** new suburbs and services don't get combined "service from suburb" pages. Route pages are made only for hospitals, clinics, airports, stations and shopping centres.

**Legal pages, ready to publish** (added with the same button)
- **Terms & Conditions** (`/terms-and-conditions/`), **Privacy Policy**, **Cancellation Policy** (`/cancellation-policy/`), **Accessibility Statement** (`/accessibility/`) and **Complaints & Feedback** (`/complaints/`).
- **Always match your settings:** fees, free-cancellation hours, free waiting time and ways to pay come from Bookings → Settings rather than being typed into the text.
- **Booking form:** once the terms page is published, customers tick "I accept the terms" when they book.
- **Your drafts and pages:**
  - Starter drafts that still have [CONFIRM] notes, and WordPress's sample privacy page, are replaced and published.
  - Pages you published yourself are left alone.
- **Footer:** links to all five pages.

**Titles and headings people search for**
- **Headings:**
  - The home page says "Mornington Peninsula taxi & wheelchair taxi, 24/7" (if you haven't changed it).
  - Suburb pages say "Taxi & wheelchair taxi in Sorrento".
  - Place pages say "Taxi & wheelchair taxi to Frankston Hospital" or "Taxi to Montalto".
- **Titles in Google:**
  - "Frankston Hospital Taxi & Wheelchair Taxi"
  - "Melbourne Airport Taxi & Transfers from the Peninsula"
  - "Montalto Taxi – Winery Transfers & Tours"
  - "Airport transfers – Mornington Peninsula & Melbourne"
- **Descriptions** end with "Call 0468 323 211." when it fits.
- **Share picture:** with Rank Math or Yoast active, pages without a picture use your hero image or logo when shared on Facebook, WhatsApp or LinkedIn.

### v2.13.1 — working properly with Rank Math and Yoast SEO
When an SEO plugin such as Rank Math is active, it writes the titles, descriptions, canonical links and the sitemap, and WordPress's own sitemap is switched off. It didn't know the pages this theme builds itself. On a site running Rank Math:
- **Suburb + service pages** (e.g. /locations/frankston/airport-transfers/) were titled "Blog" and told Google they were a copy of /blog/.
- **Route pages** pointed to their place page.
- **None of these pages were in the sitemap.**
- The home page was titled "Home" and suburb pages just "Frankston".

Now:
- **The theme gives the SEO plugin the right details:** each generated page gets its own canonical link, title and description.
  - The home page, suburbs, places and services use the theme's keyword titles and descriptions, unless you wrote your own in the plugin.
- **Sitemap of generated pages:** `/tp-sitemap.xml` is added to the plugin's sitemap index (Rank Math and Yoast).
- **Address rules** are rebuilt only after every plugin has added its own. If the plugin's sitemap address goes missing ("Page not found" at /sitemap_index.xml), it is repaired automatically.
- **New title settings** (Settings → Marketing & SEO → Search engines & AI):
  - **Home page title:** default "Taxi & Wheelchair Accessible Taxi — Mornington Peninsula & Melbourne".
  - **Suburb page title:** default "%s Taxi & Wheelchair Accessible Taxi", e.g. "Frankston Taxi & Wheelchair Accessible Taxi". Many more people search "Frankston taxi" than "wheelchair taxi Frankston".
- **Test & troubleshoot** (Marketing & SEO) now shows which SEO plugin is active and whether the sitemap works, with how to fix it.

### New in v2.13 — shorter booking form, more leads, route pages
**Booking form: 2 short steps instead of one long page**
- **Step 1, your trip:** pick-up, drop-off, date, time, and "Is anyone travelling in a wheelchair or scooter? Yes / No". Then **Next**.
- **Step 2, your details:** name, mobile and email. **Email is now optional**: the mobile gets the confirmation, and an email that is typed is still checked.
- Everything else is folded into **More options**: return trip, regular trips, flight, vehicle, passengers, notes, payment and promo code. It opens by itself when something in it is filled in or needs fixing.
- On a phone, step 1 shows 7 fields instead of 24.
- **Saved draft:** if a visitor leaves halfway, what they typed is back when they return (same browser, for one day), with a "Start again" button. It is cleared once the booking is sent.
- "Ask us to call you back" carries over the name and mobile already typed.
- **In the first screen on phones:**
  - Booking page: the form comes before the "how it works" steps.
  - Home page: the quick-book card sits straight under the heading.

**Where people stop** (Reports → Leads & calls)
- A funnel shows how many visitors started the form, finished step 1, sent it, and how many bookings were saved.
- Each step is also sent to Google Analytics, when it is on, as `booking_form_start`, `booking_form_step` and `booking_form_submit`.

**More leads**
- **Text us your booking:** a button under the booking form, on the booking page and on the contact page. It opens the visitor's messages app with a short template, already filled in with what they typed. It uses your main number when that is a mobile (Settings → Marketing & SEO → Leads & follow-up).
- **Quick price + "Text me this quote":**
  - Visitors type two addresses and see a price straight away, with "Book this trip".
  - "Text me" sends the price and a booking link to their mobile.
  - The number appears in Leads & calls, marked if that mobile has not booked yet, so it is worth a call.
  - It's a home page section, and the `[tp_text_quote]` shortcode. Limits: 3 texts per number per day, and 4 per connection per hour.
- **Phone taps to follow up:** when someone taps your number but no booking comes from the same browser within 30 minutes, the tap is listed with its time, page and source, and the menu shows a count. Match it with missed calls on the phone and call back.

**SEO**
- **Route pages**, such as `/routes/mornington-to-frankston-hospital/` ("Taxi from Mornington to Frankston Hospital"):
  - Every place page that has a map position gets one for each of its 8 nearest suburbs.
  - Each has its own travel time, distance and usual fare from your rates, the drop-off details, a booking card, questions (with FAQ data for Google), a "going home" section for hospitals, and links to other routes.
  - They are in the XML sitemap and linked from the place page's travel times and from each suburb page ("Popular trips from …").
  - They can be switched off in Settings → Local pages.
- **More place suggestions:** 19 more hospitals, rehab centres, stations and Avalon Airport, added as drafts with [CONFIRM] notes. Check each one on site before publishing.
- **Faster images:**
  - New uploads are saved as AVIF when the server supports it (about a quarter smaller than WebP), otherwise WebP.
  - The photo on a place page is fetched first.
- **Reports → Site speed:** Google's real-visitor Core Web Vitals (LCP, INP, CLS) on phones for the home and booking pages, with the lab score and what to do about anything not "Good". It uses the free PageSpeed Insights API; a key is optional.

### New in v2.12 — confirmed accounts, hospital pages, Google Ads conversions, refer a friend
**Confirm new accounts** (Settings → Spam & security → "Confirm new accounts")
- When someone makes an account:
  - a 6-digit code is texted to them, if SMS is set up and the number is a mobile
  - a confirm link is always emailed to them
  - either one confirms the account
- Customers can book straight away. Until they confirm, My Account shows a "Please confirm your account" box, where they can type the code, get a new code or link, or fix their number.
- Their bookings carry a mark on the dispatch card, the booking list and the booking screen:
  - **Unverified customer**: they haven't confirmed yet
  - **Phone not confirmed**: they confirmed by email only
  - **✓ Phone confirmed**: they confirmed their mobile by text
- Confirming updates the marks on trips that haven't happened yet. A number confirmed by text isn't asked for the booking code again.
- Changing the mobile in My details asks for the new number to be confirmed.
- Accounts made before you turn this on count as confirmed.

**Hospital and clinic pages** (Website content → Place pages)
- New fields: **Accessibility**, **Pick-up point for the trip home** and **Discharge tips** (one per line).
- Hospital, clinic and aged-care pages get a "Going home from …" section with:
  - the pick-up point
  - discharge tips (general ones are shown until you add your own)
  - **Book the trip home — pick up when ready**, which opens the booking form with the hospital as the pick-up and "I don't know the exact time yet" ticked
  - **Ready now? Call us**

**Google Ads conversions** (Settings → Marketing & SEO → Google Ads conversions, then Reports → Google Ads conversions)
- Google Ads is told which ad clicks turned into **completed** trips, with the fare as the value, so it learns from real bookings.
- Online bookings keep the Google click ID for 90 days.
- For phone bookings, staff choose **"How did they find us?"** on the booking screen. Trips marked "Google Ads (saw an ad)" are matched by the customer's email and phone, sent only as SHA-256 hashes.
- The report page gives a private link to a file in Google Ads' import format, plus steps to make Google Ads fetch it daily (Goals → Uploads → Schedules → HTTPS). Cancelled and fake trips are never included.

**Refer a friend: "Give $10, get $10"** (Settings → Marketing & SEO → Refer a friend)
- Each customer gets their own code in **My Account → Refer a friend**, with buttons to share it by WhatsApp, text or email, and to copy the code or link.
- A friend gets $10 off their first trip (new customers only). The link `/?ref=CODE` fills the code in for them.
- When the friend's first trip is completed, the customer is emailed (and texted) a single-use $10 thank-you code. It works only on their own account and lasts 12 months.
- One thank-you per friend. Customers can't use their own code. All amounts can be changed.
- Referral codes stay out of the Promo codes list; see **Reports → Referrals**.

### New in v2.11 — wrong or fake contact details
**Catching mistakes while booking**
- **Email typo catcher:** on every form, `gmial.com`, `bigpond.con`, `outlok.com` and similar show "Did you mean jo@gmail.com?", and one tap fixes it. It never blocks the form.
- **Fix-it link:** for 30 minutes after booking, the confirmation screen has "Wrong phone number or email? Fix it now".
  - The customer corrects the details themselves, and the confirmation email or text is sent again to the corrected details.
  - The office gets a short "Contact details corrected" email, and the change is written to the booking's history.
- **Text code for first-time customers** (optional): Settings → SMS → "Confirm first-time customers' mobile numbers with a text code".
  - It only works when SMS is set up.
  - Before a first booking is sent, the customer types in a 4-digit code that was texted to them. They can ask for a new code or change the number.
  - Returning customers aren't asked again. Each code costs one text message.
  - If texts aren't going out, the booking is taken anyway rather than turning the customer away.

**Cancelling with a reason** (booking screen and a new "Cancel…" option on each dispatch card)
- The reasons are:
  - Customer asked
  - Wrong contact details (couldn't reach the customer)
  - Fake or spam booking
  - Duplicate booking
  - No vehicle available
  - Other (a note is needed)
- The badge then reads, for example, "Cancelled · Wrong details".
- Bookings the customer cancels themselves are recorded as "Customer asked".
- **Fake or spam:**
  - the customer isn't messaged
  - the trip is left out of the owner dashboard and partner numbers
  - ticking **Block** adds the phone number, email and device to **Bookings → Blocked contacts**
- **How blocking works:**
  - A blocked phone or email can't book online. They see a polite "please call us" message.
  - A blocked device only marks bookings as suspicious, because several people can share one internet connection. Device blocks end after 30 days.
  - You can remove entries, or add a phone number or email by hand.

**"Looks suspicious"**: an orange flag on the dispatch card, the booking list and the booking screen, plus a warning at the top of the office's new-booking email. It appears for:
- a throwaway email address
- a made-up looking number (0400 000 000, 0412 345 678, or the numbers set aside for TV and films)
- a name like "test" or "asdf"
- several bookings from the same device within 10 minutes (signed-in coordinators are ignored)
- a match with the blocked list

Staff decide what to do. Tick "Checked — it's genuine" to remove the flag.

### v2.10.1 — WhatsApp button always visible
- **Cookie banner:** while it's open, it no longer covers the WhatsApp button (or the back-to-top button). They move up above the banner and drop back once the visitor chooses.
- **Settings check:** Settings → Marketing & SEO → Test & troubleshoot now shows whether the WhatsApp button is showing. If it isn't, it says why:
  - no number set
  - the number is too short
  - the button is switched off in Appearance → Customize → Taxi Peninsula → Contact details

### New in v2.10 — partner sections
Two matching sections, each with a heading, two numbers, one button and two rows of logos gliding in opposite directions. The logos pause when someone hovers over them or tabs into them, there's a "Pause logos" button, and they stay still for visitors who turn off motion. They work on phones, in dark mode and in Arabic.
- **Travel partners** (light): "Trusted by local hospitals, care homes and businesses".
  - Numbers: partner organisations, and partner trips this year (counted from completed trips booked through partner pages).
  - The **Become a partner** button opens the contact form with "Become a partner" selected.
- **NDIS & funding partners** (navy): "Use your NDIS plan or funding — we handle the paperwork".
  - Numbers: funding schemes accepted, and plan managers & coordinators.
  - The **Check your funding** button opens the call-back form with "NDIS, aged care or business account" selected. There's also an "NDIS transport guide" link.
  - It also shows at the top of your NDIS & aged-care page. Use `[tp_funding_partners]` to place it anywhere else.
- **Adding logos:** Website content → Partners.
  - For each partner, choose **Show in** (Travel partners, or NDIS & funding partners) and a **Type**: Funding scheme, Plan manager, Support coordinator, Accreditation, Hospital, Aged care, and so on.
  - Nothing shows until "We have written permission to show this logo" is ticked.
  - An NDIS & funding partner without a logo shows as a neat text tile (e.g. "NDIS · Funding scheme"). That suits schemes whose official logos you aren't licensed to use.
  - Partner pages (Bookings → Partner pages) have a "Show their logo in the Travel partners section" tick. That uses their featured image and links to their booking page.
- **Wording:** edit the headings and intros in Customizer → Home page. Put square brackets around words to highlight them, e.g. `Trusted by [local hospitals]…`.
- **Numbers and links:** in Settings → Marketing & SEO → Partner sections, type in your own numbers or leave them empty to count automatically, and set the "How partnering works" and "NDIS transport guide" links.
- **Your existing partner logos** move into the Travel partners section automatically. The old slim logo strip is replaced.
- Text is translated into Vietnamese, Chinese, Greek, Italian and Arabic.

### New in v2.9
- **NDIS invoices to plan managers.** Turn on in Settings → Payments & invoices ("Bill NDIS trips on NDIS invoices"), and add your support item number (e.g. `04_590_0125_6_1`) and NDIS registration number.
  - One tax invoice per participant per month (N-00001…) with what plan managers check:
    - provider name, ABN and NDIS registration number
    - invoice and due dates
    - participant name and NDIS number
    - one line per trip: date of support, support item, quantity, price and amount
    - GST-free or GST-inclusive (your choice)
    - BPAY, PayID and bank details
  - Emailed to the plan manager with a **PDF** and a **bulk-claim CSV** in the NDIA bulk payment layout, plus an online copy.
  - Send them from Invoices → NDIS trip log: one at a time, "Email all unsent", or automatically on the 1st.
  - NDIS trips then come off the monthly statement, so nothing is billed twice. No-shows appear as cancellation lines (CANC / NSDO).
- **Partner leaderboard (Reports → Partner leaderboard).** Hospitals, aged-care homes and providers are ranked each quarter by completed trips from their partner page, QR poster or portal, with the change on last quarter.
  - One click emails a thank-you to the partner contact.
  - Each partner has a printable A4 **certificate of appreciation**, with "Our top partner" for the top three.
  - At the start of each quarter, the office is emailed the top five.
- **Australian phone numbers are checked and tidied** on every form (booking, sign-up, account details, contact, call-back, careers, SMS sign-up).
  - **Accepted:** mobiles (0412 345 678), landlines with an area code ((03) 9123 4567), 13 / 1300 / 1800 numbers, and +61 numbers.
  - **Melbourne numbers without an area code:** 03 is added.
  - **Overseas numbers:** accepted when they start with +.
  - **Refused:** anything else, with a clear message as soon as the customer leaves the field. The server checks again.
  - **Landlines on the booking form:** customers see "we will call you instead of texting".
  - **Driver and careers mobiles** must start with 04.
- **Faster pages:**
  - The CSS needed for the top of each page is now inline, and the full stylesheet loads without holding up the page.
  - The patterns and animations stylesheets are merged into the main one, so there's one stylesheet request instead of three.
  - In a throttled phone test, pages showed in about 0.8 s instead of 1.9–2.4 s, with no layout shift.
  - The critical CSS was checked page by page: each page renders identically with only the critical CSS.
- **The Search Console key is stored encrypted.** The encryption key comes from your wp-config.php security keys. Keys saved earlier are converted automatically.

**For developers**
- After changing CSS, run `node tools/build.js`, then `NODE_PATH_PW=$(npm root -g)/playwright node tools/critical.js http://your-test-site`. This visits every page type from the sitemap, on phone and desktop.
- The theme only uses a critical file made from the current stylesheet, so a forgotten step costs speed, never looks.

### v2.8.1 — Search performance without the Google setup
Reports → Search performance now offers three ways to get your Google Search Console data, simplest first:
1. **Upload the export:**
   - In Search Console, go to Performance → Export → Download CSV and upload the zip (or the CSV files inside it).
   - No Google Cloud setup is needed. Repeat it whenever you want fresh numbers.
   - You get totals, top searches, top pages and the "almost on page 1" list.
2. **Paste a service-account key** for automatic weekly updates:
   - Create a key once in Google Cloud.
   - Add its email as a Restricted user in Search Console.
   - Upload the JSON file.
   - No OAuth client or consent screen is needed.
3. **Sign in with Google**, as before. This is only useful if you already set up Google profile posts.

### New in v2.8
**For customers**
- **"Pick up when ready" (hospital discharge):** tick "I don't know the time yet — I'll call or tap when ready" on the booking form.
  - On the day, the booking page shows an **I'm ready** button. Tapping it tells the office (email and SMS) and the assigned driver (SMS), and sets the pick-up time to now.
  - Staff can mark a trip ready from the booking screen. The dispatch board shows a **Pick up when ready — today** list, with WAITING / READY flags.
- **Regular trips (My Account → Regular trips):** save a trip such as "Dialysis, Mon/Wed/Fri 7:30am, with return".
  - With "Book automatically" on, the trips are booked a week ahead every night. The customer gets the normal email for each one and can cancel any of them.
  - Automatic booking can be paused until a date. There is also a one-tap "Book" link for the next date.
- **Where is my driver?** While the driver is on the way, the booking page shows a map with the driver's position and an arrival estimate, updated every 20 seconds.
  - Drivers tap **Share my location** once on their job card.
  - Positions are deleted once the trip moves on, and nothing is shared at other times.
  - Turn it off under Settings → Bookings & fees.
- **Feedback goes to the complaint register:** any of these is added to Incidents & complaints automatically, linked to the trip, driver and vehicle, with a follow-up date:
  - a rating of 1–2 stars
  - a comment that mentions a problem (late, rude, unsafe, hurt…)
  - ticking "please contact me"

  Safety concerns and contact requests also email the office straight away. An optional SMS after each completed trip asks "How was your trip?" (Settings → SMS).
- **Status emails now respect the "Email customers" switch** (they were sent even when it was off).
- **Translations:** about 375 more customer-facing phrases are now in Vietnamese, Chinese, Greek, Italian and Arabic. This covers booking steps, the booking page, My Account, regular trips, emails and texts. Have a native speaker check them before going live.

**For the office**
- **Monthly statements (Invoices → Monthly statements):** one statement per account customer (grouped by invoice email), listing the month's completed and no-show trips, with paid amounts and the balance.
  - Statements are numbered S-00001…, include BPAY/bank details, and have a printable web link.
  - Send them one at a time or all at once. You can also have them emailed automatically on the 1st of each month.
- **Google reviews (Marketing → Google reviews):** see every review, filter to unanswered or 1–3 stars, and reply or edit/delete a reply without leaving WordPress.
  - A suggested reply is filled in for you. Needs the Google Business Profile connection.
- **Automatic Google posts:** new blog posts and seasonal guides are posted to your Google Business Profile when published. Tick "Don't post this one to Google" on a post to skip it, or turn auto-posting off under Settings → Google reviews.
- **Faster admin:** reports, the owner dashboard, the finance list and statements now read a dedicated trip table (`wp_tp_trips`) instead of searching thousands of booking fields. It fills itself in the background after updating.

**Safety net: Taxi Peninsula Core plugin**
- Install `taxi-peninsula-core.zip` (Plugins → Add New → Upload) and activate it.
- If the theme is ever switched off, bookings, invoices, fleet, incidents and every other record stay visible under **Taxi data** in the admin, read-only. Nothing is lost.
- **Tools → Taxi data export** downloads any record type as a spreadsheet (CSV) at any time.

**Speed and accessibility**
- Pages load the minified CSS/JS, the script no longer blocks the page, fonts are inlined, and the WordPress emoji script is gone.
  - On a mid-range phone on a slow connection, pages appear about 11–15% sooner, with two fewer requests and about 75 KB less to download.
  - Splitting the CSS per page was tested and left out: it saved only about 4 KB compressed and risked unstyled pages.
  - **Hosting tip:** make sure your host has gzip/Brotli compression and browser caching turned on (most do; WP Rocket, LiteSpeed Cache or W3 Total Cache handle it if not).
- WCAG 2.2 AA check:
  - focused fields can no longer hide behind the sticky header or the phone bottom bar (2.4.11)
  - the WhatsApp button now sits in its own labelled region
  - tap targets and contrast passed

**For developers**
- `tools/build.js` builds the `.min` files and the right-to-left (Arabic) stylesheets. Run `npm ci --prefix tools && node tools/build.js` after editing CSS/JS. Set `SCRIPT_DEBUG` to load the unminified files.
- GitHub Actions (`.github/workflows/ci.yml`) runs on every push:
  - PHP 7.4–8.4 syntax checks
  - a check that built files are up to date
  - a WordPress smoke test: install, load the main pages, save a booking through all statuses, check the trip index, and check the plugin keeps data visible without the theme

### v2.7.6 — settings split into tabs, each with tests and troubleshooting
- **Taxi settings → Settings** is now split into tabs: Overview, SMS, Email, Payments & invoices, Bookings & fees, Maps & addresses, Google reviews, Spam & security, Privacy, Marketing & SEO.
- Each tab saves only its own settings. A red **!** or amber **•** on a tab means something there needs attention.
- **Overview** shows every area at a glance, with the most important problem in each.
- Every tab has a **Test & troubleshoot** box: plain-English checks of what's set up and what to do about anything missing, plus live tests:
  - **SMS:**
    - "Check login" (shows the ClickSend balance) and "Send a test text"
    - a list of recent texts with errors
    - sender-name rules (1–11 letters or numbers)
    - tips for when texts don't arrive
  - **Email:** links to Email check.
  - **Payments:** "Check Stripe", test-key and webhook warnings, missing ABN, BPAY/bank details that won't show, and a preview of the invoice payment box.
  - **Bookings & fees:**
    - "Check flight data" and "Check weather now"
    - whether the terms page is published
    - a preview of the cancellation box customers see
  - **Maps & addresses:** "Test address suggestions" and "Test a fare estimate" (Frankston → Melbourne Airport).
  - **Google reviews:** "Fetch reviews now", plus the Place ID finder.
  - **Spam & security, Privacy, Marketing:** status checks.
- Every text message is now logged (last 30 days), like emails.

### v2.7.5 — footer logo follows the header logo
- New **"Logo in the footer"** choice in Appearance → Customize → Site Identity:
  - **Same as the header logo, unless I upload a footer logo** (default): changing the logo now changes the footer too.
  - **Always the header logo.**
  - **A different logo:** use the "Footer logo" image, e.g. a white version for the dark footer.
  - **No logo:** shows the business name.
- The header logo is shown on a small white panel in the footer so it stays readable on the dark background.

### v2.7.4 — Email check reads WP Mail SMTP
- Shows the WP Mail SMTP mailer, server and login it uses.
- Warns when its Mailer is still "Default (none)", which means it isn't really using SMTP.
- Warns when the mailbox it logs into is on a different domain from the "from" address (e.g. logs in as admin@syberinfo.com.au but sends as support@taxipeninsula.com.au). Gmail and Outlook junk or drop that mail.
- Warns when "Force From Email" overrides the theme's "Send emails from".
- Points to cPanel → Email → Track Delivery for emails the server accepted but never delivered.

### v2.7.3 — Email check (why customers aren't getting emails)
- **Taxi settings → Email check:**
  - checks whether customer emails are switched on, whether an SMTP plugin is sending your mail, the "from" address, and your domain's SPF and DMARC records
  - sends a test that looks like a real "booking received" email
  - lists every email the site sent in the last 30 days, and whether the mail server accepted it (with the error if not)
- Each booking's history now says whether its confirmation email went, or why not.
- The Dashboard warns when emails have failed in the last 2 days.
- **New setting:** Taxi settings → Settings → Email sending → "Send emails from". Use an address at your own domain (e.g. bookings@taxipeninsula.com.au) instead of WordPress's default wordpress@…, which spam filters distrust.
- **The usual fix:** install the free WP Mail SMTP or FluentSMTP plugin, connect it to the mailbox you already use (Microsoft 365, Google Workspace or your host), and add SPF, DKIM and DMARC records for your domain.

### v2.7.2 — area pages editable in WordPress
- Area pages (Website content → Areas) now open in the classic editor, so the page text, Details (places people travel to, local travel notes, local questions), Quick answer, Council area, Excerpt and Featured image are all on one screen. Before, the boxes were tucked away in a collapsed panel at the bottom of the block editor.
- The text box starts with the automatic introduction, so you can see and change it. Areas you haven't edited still show the same text as before.
- A note at the top of the screen says which parts of the page you can change and which are filled in automatically.

### v2.7.1 — payment options
- **BPAY on/off:** tick or untick "Accept BPAY" in Taxi settings → Settings → Payments & invoicing. When it's off, BPAY doesn't appear on invoices, quotes, emails or the website.
- **Bank transfer on/off:** "Accept bank transfer" shows your BSB, account number, account name and (optionally) bank on invoices, quotes and emails.
- **Payment details on the website** (switch: "Show payment details on the website"):
  - a new "How to Pay" starter page, linked in the footer
  - on the booking form when "Account / invoice" is chosen
  - on Manage My Booking for unpaid account trips, with the trip's own reference
  - Only the methods that are switched on are shown.

### New in v2.7
**More pages that rank**
- **Place pages:**
  - "Going to" pages for hospitals, clinics, airports, hotels, wineries and venues at `/places/{place}/`, for searches like "taxi to Frankston Hospital"
  - "Picking up from" pages for railway stations and shopping centres, also at `/places/{place}/`
  - Each page has the accessible entrance, the exact drop-off or pick-up spot, parking, driver tips, a booking card with the address filled in, travel times from nearby suburbs, questions and answers, reviews and business data for Google.
  - Manage them under Website content → Place pages. One click adds suggested hospitals, stations and shopping centres as drafts, or drafts from Popular destinations.
  - A page with [CONFIRM] notes stays a draft until you remove them.
  - `[tp_places]` lists them on the "Places We Go" starter page. Suburb pages and the footer link to them.
- **Glossary** at `/glossary/`: short answers to terms such as MPTP, WAT, maxi taxi, NDIS transport funding, plan manager, four-point restraint, ramp vs hoist and CPVV.
  - One click adds 14 starter terms as drafts.
  - Each term is marked up for Google as a defined term.
  - The first mention of a term in your blog posts and pages links to it automatically.
- **Seasonal content plan** (Marketing → Content plan) lists the next date for each Victorian event and season: Australian Open, Moomba, Easter, ANZAC Day, Mother's Day, the AFL Grand Final, the Royal Melbourne Show, Melbourne Cup, Christmas and more.
  - "Create draft guide" starts a blog post with question headings ready to fill in.
  - The Dashboard reminds you 6 weeks ahead.

**Real photos**
- **Website content → Photo checklist** shows every service, suburb, vehicle, driver, partner, place page and blog post still without a photo. It also has a shot list and consent guidance.
- Real photos can replace the illustrated pick-up and airport scenes.
- Suburb and place pages now show their featured photo. Service pages that have a photo no longer show the illustrated scene as well.

**Bookings and payments**
- **Australian address suggestions from Addressfinder:** under Taxi settings → Settings → Maps, addresses & fare estimates, choose Google, Addressfinder or both. Addressfinder handles unit numbers and new estates better; Google also finds places by name.
- **BPAY, PayID and bank transfer details** on account invoices (receipts with money owing), in quote emails and in `[tp_pay_options]`.
  - Set them in Taxi settings → Settings → Payments & invoicing.
  - Each trip or quote gets its own BPAY reference number with a check digit.
- **Clear cancellation and no-show fees:**
  - shown above the terms on the booking form, on active bookings and in booking and quote emails, and in `[tp_cancellation_policy]`
  - Set the free-cancellation window, fees and free waiting time in Taxi settings → Settings → Recurring trips.
  - The fees shown are saved with each booking.
- **Call-back requests** (`[tp_callback]`, starter page "Request a Call Back"):
  - The form asks for a name, phone number, best time and what it's about.
  - The office gets an email and an SMS, and the customer gets an SMS confirmation.
  - Out of hours, the form says when you'll call.
  - Linked from the account menu, the contact chooser and the booking form.
  - Bookings → Call-backs lists requests with their status (new, no answer, called, done) and a count on the menu.
- **Weather and road alerts:**
  - Bureau of Meteorology warnings for your districts are checked every hour.
  - Road alerts the office types in under Bookings → Alerts disappear when they expire.
  - Both show on the driver screen and the dispatch board. Road alerts can also show as a banner on the website, and so can weather warnings if you turn that on.

**Partner portal**
- Link coordinator accounts to a partner page (hospital, aged-care home, NDIS provider) in its "Portal users" box.
- They see an **Our organisation** tab in My Account with:
  - the month's trips, completed, upcoming and cancelled trips, fares and the account balance
  - every trip booked from the partner page, its QR code or by its portal users, with receipt and invoice links
  - the last 6 months, a CSV download and a "Book from {organisation}" button

**Legal and compliance (Australia)**
- **Incident and complaint register** (Bookings → Incidents):
  - Covers safety incidents, injuries, near misses, vehicle problems, complaints, driver conduct and privacy breaches.
  - Each entry has the booking, driver and vehicle (filled in from the booking reference), what happened, the action taken, the outcome, a follow-up date and who it was reported to (CPVV, NDIS Commission, OAIC, WorkSafe, police, insurer).
  - Complaints sent through the contact form are added automatically.
  - Includes a CSV export and an open-items count on the menu.
- **Data breach response plan** (Taxi settings → Data breach plan):
  - the four steps (contain, assess within 30 days, notify, review) under the Notifiable Data Breaches scheme, with a checklist and a notice template
  - your response team, and a list of recorded breaches
  - a "Record a data breach now" button
  - a print-friendly layout

**Fixes**
- The settings for Google Maps and fare estimates, Google Analytics and the cookie banner, live Google reviews and security hardening were described in this guide but never appeared on the settings page. They are now there. Security hardening is on by default, except HSTS and the Cloudflare option.
- Tables and month pickers in My Account (NDIS trip log, Our organisation) are now styled.
- Activity log CSV export no longer logs a PHP 8.4 deprecation warning.

### v2.6.1 — fixes from a full error sweep
- Driver "Found an item?" no longer lands on "Page not found". It returns to the driver's day view.
- The language links on the "Page not found" page now go to the home page in that language, instead of to more missing pages.
- The "Written by" box shows the author's initials instead of a Gravatar photo, so no visitor data goes to an outside service.

### New in v2.6 — search and AI visibility
- **Council-area pages** at `/council/{council}/`, plus a list of all council areas at `/council/`. Each page has:
  - the suburbs you cover in that council area, a map and travel times
  - a quick answer, questions and answers, reviews that mention the area, and a booking card
  - business data for Google describing the council as the area served
  - Suburbs are matched to councils automatically across Melbourne's south-east, the Mornington Peninsula and Geelong. You can set the council by hand in each area's "Council area" box.
  - Area pages link to their council page. Council pages are added to the sitemap and are sent to Bing.
- **Quick answer** ("In short") at the top of service, area, local and council pages: who you are, where you go, how to book and the starting price. You can write your own in the "Quick answer" box on services, areas and pages.
- **Question headings** ("How much does it cost?", "How long does it take to get places from …?"), plus standard questions on area and council pages about power wheelchairs, carers and paying.
- **"Last updated" dates**, plus article and page details for Google (published and updated dates, author, publisher).
- **Expertise:**
  - a "Written by" author box on blog posts, filled in from Users → Profile → "About you as an author" (role, years of experience, bio)
  - `[tp_credentials]` lists your accreditations and checks
  - a draft starter page, "Driver Training & Safety", with [CONFIRM] notes
  - the year you started, shown in the quick answer
- **Video details for Google** for the wheelchair safety video, from YouTube or Vimeo, or an uploaded file.
- **Reports → Search performance** shows Google Search Console data, refreshed weekly:
  - clicks, times shown, click rate and average position
  - top searches and top landing pages
  - **"Almost on page 1"**: searches where you rank 8–20, with the page to improve
  - It uses the same Google OAuth client as Google profile posts. In Google Cloud, enable the Search Console API and add the redirect address shown on the page.
- **Marketing → AI & Bing search** gains four sections:
  - **AI and search bots reading your site:** ChatGPT search, Perplexity, Claude, Bing, Google, Apple and others, with visit counts and the pages they read.
  - **Bing searches:** your Bing searches and clicks, using a Bing Webmaster API key.
  - **Partner links:** how many partners link to you. Each partner page records the request status and the partner's page, and that page is checked weekly for a link to you.
  - **Monthly AI check:** questions with one-click "Ask" links for ChatGPT, Copilot, Perplexity and Google. Mark whether you were named, add notes and see the history month by month. A reminder email goes out on the 1st, and the Dashboard shows a notice until the check is done.

### New in v2.5 — search engines and AI assistants
- **Marketing → AI & Bing search** (new page). Helps you get recommended by Bing, ChatGPT search and Microsoft Copilot (both get much of their information from Bing).
  - **Results:** calls, bookings, quotes and revenue that came from ChatGPT, Copilot, Perplexity, Gemini, Claude and Bing. AI visits are recognised by where the visitor came from and by tracking tags such as `?utm_source=chatgpt.com`.
  - **Checklist (11 steps):** Bing Webmaster Tools, IndexNow, llms.txt, AI search bots allowed, business details, https, enough FAQs, Bing Places, Apple Business Connect, reviews, directories.
  - **Settings:** your Bing code, IndexNow, llms.txt and the AI crawler policy.
  - **"Send all pages to Bing now"** button.
  - **Preview** of what AI assistants read about you.
- **IndexNow:** new and changed pages are sent to Bing within a minute. The key file is created and served automatically.
- **`/llms.txt`:** a plain summary for AI assistants, built from your services, areas, hours, contact details and FAQs.
- **robots.txt AI rules:** AI search bots are allowed and AI training bots are blocked by default. You can change this.
- **Search Console and Bing verification:** paste the code, or the whole meta tag, under Taxi settings → Settings → Search engines & AI.
- **Richer business data for Google:**
  - street address, map coordinates, opening hours from your schedule, price range, languages
  - services offered, ABN, CPVV and NDIS numbers, and a booking action
  - on the home page: a TaxiService entry, plus site search for Google
- **Footer:**
  - business name, address and phone, exactly as on your Google profile
  - ABN, CPVV and NDIS numbers
  - a "Suburbs we cover" column
- **"Helpful official information" links** on service and local pages (NDIS, CPVV by default, editable).
- **Thin pages hidden from search results:** search results, tag, date and author archives, attachment pages.
- **Speed:** the home page photo loads first, and new uploads are saved as WebP when the server supports it.
- **Check connections now also checks search:**
  - search engines allowed
  - verification codes
  - sitemap
  - pages without their own description
  - images without alt text
  - duplicate titles
  - business details
  - AI search features
- **Partner pages:** a ready-made "link to us" snippet to send to each hospital's or home's web team.
- Not included, because free plugins already do it well: a redirect manager (for example the "Redirection" plugin) and page caching (your host's cache or a caching plugin).

### New in v2.4
- **Cleaner top bar.** The opening hours are on the left, and one **My account** menu is on the right. The menu holds:
  - sign in and create an account (for passengers, coordinators and drivers alike)
  - a link to manage a booking
  - the phone number, email address and "Text us"
  - once someone is signed in: My trips, My jobs (for drivers) or the dispatch board (for staff), plus sign out
- **Drivers are approved by the owner.** Nobody can sign up as a driver.
  - A driver first creates a normal account. The owner then clicks **Make driver** under their name in Users, either one at a time or as a bulk action.
  - The driver is emailed and sees their jobs after signing in.
  - **Make customer** removes driver access.
  - Public sign-up can never create a staff or driver account.
- **Admin menus split by job.** Each screen keeps its address, so old links and bookmarks still work.
  - **Bookings:** all bookings, add, dispatch board, change requests, calendar, run sheet, quotes, enquiries, lost property
  - **Invoices:** invoices & payments, NDIS trip log
  - **Reports:** owner dashboard, booking reports, leads & calls, activity log
  - **Marketing:** news & offers, promo codes, partner pages, events, destinations, Google profile
  - **Website content:** an overview page, plus services, areas, fleet, FAQs and topics, testimonials, partner logos and announcements
  - **Taxi settings:** settings, setup, check connections, privacy

### New in v2.3
- **Drivers log found items:** a "Found an item?" button on each finished job, plus one for items not linked to a trip.
  - The driver takes or picks a photo, types what it is and where it is now.
  - It appears under Bookings → Lost property with the photo, linked to the trip, driver and vehicle.
  - The office is emailed, including how many passenger reports may match.
- **Check connections** (Bookings → Check connections): one button that tests:
  - the flight data API key
  - the Google Business Profile connection
  - the SMS provider login
  - the SMS "STOP" reply address
  - whether phone notifications are ready
  - email (a test email is sent to you)
  - Each result is shown in plain words with a "Fix it" link.
- **Phone notifications with no app:** passengers tap "Notify me" on their booking page or confirmation.
  - They are notified when the booking is confirmed, the driver is on the way or has arrived, the pick-up time moves for a flight, or the booking is cancelled.
  - It uses standard Web Push with keys the site makes itself; there is nothing to sign up for.
  - On iPhone, Apple only allows this once the site is added to the Home Screen, and the page explains how.
  - The site must be on https.
- **Event pages** (Events, `/events/`): concerts, the footy, Christmas lights.
  - Each event has a date, venue, set accessible drop-off and pick-up points, "going home after" advice and an optional promo code.
  - "Book a trip here" and "Book a ride home from here" open a filled-in booking form, and bookings are tagged with the event.
  - Past events say so. Pages include event schema for Google. Shortcode: `[tp_events]`.
- **Review widgets:**
  - Partner pages show reviews that mention that hospital or home, using its name plus optional "other names".
  - Local pages show reviews that mention the suburb.
  - Reviews come from your Testimonials and your Google reviews. If none mention the place, the widget shows your best general reviews under "What passengers say".
  - Shortcode: `[tp_reviews_about terms="Frankston, Peninsula Health"]`.
- **Owner dashboard** (Bookings → Owner dashboard), for the last 7, 30, 90 or 365 days:
  - headline numbers: trips, completed, revenue, average fare, cancellation and no-show rates, compared with the previous period
  - charts of trips and revenue over time
  - a weekday × hour heat map of busiest pick-up times
  - top partners, where bookings come from, and trip outcomes
  - every chart has a table view
- **Marketing role:**
  - It can manage promo codes, partner pages, events, News & offers, Google posts, the Leads & calls report, and website content (posts, pages, announcements, media).
  - It cannot see bookings, customers, dispatch, quotes or finance.

### New in v2.2
- **Flight-linked airport pick-ups**:
  - customers add a flight number when booking
  - every 15 minutes on the day, the theme checks the flight using AeroDataBox via RapidAPI (Bookings → Settings → Flight tracking)
  - if the flight lands early or late, the pick-up moves by the same amount, keeping the gap the customer asked for
  - the office is emailed, and the driver and customer are texted
  - without an API key, the dispatch board and driver screen show a live-status link instead
- **Quote requests**:
  - `[tp_quote_request]` (starter page "Get a Quote") handles long trips (Geelong, regional, interstate), weddings and groups
  - the office prices the quote under Bookings → Quotes and emails it to the customer
  - the customer's "Book this trip" link opens a filled-in booking form, and the quote is marked "Booked"
- **Partner pages and QR codes**:
  - set up under Bookings → Partner pages, at `/book-from/{name}/`: one page for each hospital, aged-care home or NDIS provider
  - each page has the partner's logo and a booking card with the pick-up address filled in
  - an optional promo code and invoice details are applied automatically
  - a printable A4 poster carries a QR code; the QR library is bundled with the theme, so nothing is loaded from other sites
  - page visits, QR scans and bookings are counted for each partner
  - pages are kept out of search engines
- **NDIS trip log** (Bookings → NDIS trip log, and My Account → NDIS trip log for coordinators):
  - one monthly list for each participant
  - download it as a CSV, or print it and "Save as PDF" from the print dialog
  - the office can email it to the plan manager
  - optional: show your NDIS provider number and support item on the log
- **Lost property**:
  - `[tp_lost_property]` (starter page "Lost Property") is the form for passengers
  - the office logs items found in vehicles
  - each report shows likely matches by trip, driver, vehicle, date and wording
  - "Match & tell passenger" emails the passenger, and texts them when SMS is set up
- **Promo codes** (Bookings → Promo codes):
  - a percentage or a dollar amount off
  - optional start and end dates, a use limit, and first-trip-only
  - codes are checked on the booking form
  - the discount comes off when the office enters the fare, and shows on the receipt, the Finance page and its CSV
- **News & offers by email and SMS**, built for the Spam Act 2003:
  - the opt-in box is never pre-ticked, and the consent wording, time, page and IP address are stored
  - email addresses are double opt-in
  - every message names the business and has an unsubscribe link; emails also carry the one-click List-Unsubscribe header
  - "reply STOP" works through the inbound SMS address
  - sign-up comes from the booking form, the footer box, or `[tp_newsletter]` `[tp_events]` `[tp_reviews_about]`
  - messages go out in batches from Bookings → News & offers, which also lists subscribers and exports a CSV with consent records
  - sign-ups are included in privacy export and erase
- **Local service pages**:
  - `/locations/{area}/{service}/`, e.g. "Airport transfers from Mornington"
  - each page has travel times, a map, the service's steps and fares, local questions with FAQ schema, and a booking card with the suburb filled in
  - pages are listed in the XML sitemap
  - turn them off, or set noindex, under Bookings → Settings → Local pages
- **Google Business Profile posts**:
  - tick "Post to Google" on an announcement, a promo code (posted as an Offer) or a blog post
  - setup is under Bookings → Google profile: an OAuth client and your business location
  - **Google must approve your project for the Business Profile APIs first**, which can take a few days
- **Call tracking** (Bookings → Leads & calls):
  - each visit's source is remembered: UTM tags, Google Ads, Facebook, search engines, referring sites and partner QR codes
  - counted against it: taps on phone, WhatsApp, SMS and email links; bookings; quotes; and sign-ups
  - reports are by source, campaign, page and partner
  - optional tracking numbers show a different phone number to visitors from a given source

### For passengers
- **Online booking** covers:
  - pick-up and drop-off, date and time, and an optional return trip
  - vehicle type, mobility aid, passengers and wheelchairs
  - MPTP membership and notes
- **Repeat trips:** tick "regular trip", choose the days (for example Mon/Wed/Fri) and an end date. Each trip is created as its own booking with its own reference.
- **Payment choice:**
  - pay the driver
  - **account / invoice** for NDIS plan managers, aged care or businesses, which collects who to invoice and the NDIS number or purchase order
  - an **online deposit through Stripe**, when switched on
- **Manage My Booking:** the passenger enters their reference and mobile number, or taps the link in their email or SMS. They can then:
  - see the booking's progress, the driver and the vehicle
  - pay an outstanding deposit
  - ask to change or cancel a trip, or all remaining trips in a repeat series
- **Pages:** FAQ (grouped accordion), Our Fleet, NDIS & Aged Care, and Contact (enquiries are saved in the admin).
- **Service pages** such as `/services/airport-transfers/`, and a **page per suburb** such as `/locations/frankston/`.
- A **testimonials** section and Google rating badge on the home page. It stays hidden until you add real testimonials or a rating.
- **Accessibility and dynamic type:**
  - fluid text sizes that follow the visitor's own device settings (text size, zoom, dark mode, high contrast, reduced motion)
  - the Atkinson Hyperlegible font and large tap targets
  - keyboard and screen-reader support

### For staff (wp-admin → Bookings)
- **All bookings** list:
  - filter by status, pick-up date, driver and repeat series, and search
  - bulk status changes and CSV export
  - badges for customer requests, account bookings and paid deposits
- **Booking screen:** edit any detail, set the status and notify the customer, assign a **driver and vehicle**, and see the history log. You can also mark customer requests as handled and apply a status to the rest of a repeat series.
- **Calendar:** a month view of every trip, colour-coded by status.
- **Run sheet:** a printable daily list of jobs, which you can filter by driver.
- **Reports:** trips per week, busiest times and days, cancellation rate, wheelchair share, account trips, deposits, and trips per driver.
- **Enquiries:** messages from the contact form, with an unread count.
- **Settings:** SMS, Stripe, spam protection, Google reviews and repeat-trip limits.
- **Setup:** one click creates all the pages, FAQs, service and suburb pages, example fleet vehicles (saved as drafts) and menus.
- **Roles:**
  - **Booking Manager** can manage bookings and enquiries only.
  - **Driver** sees only their own jobs on a mobile **Driver Jobs** page, with tap-to-call, map links and a "Completed" button.

### Notifications
| Event | Email | SMS (ClickSend or Twilio) |
|---|---|---|
| New booking | Office + customer | Office + customer |
| Confirmed / driver assigned / cancelled | Customer (optional) | Customer (optional) |
| Job assigned | — | Driver |
| Change or cancel request | Office | Office |
| Deposit paid | Office | — |

### SEO
- Meta description, Open Graph and Twitter tags. These switch off automatically if Yoast, Rank Math, All in One SEO or SEOPress is active.
- schema.org structured data: `LocalBusiness` with areas served and hours, `Service` on service and suburb pages, and `FAQPage` on FAQ content.
- The Manage My Booking and Driver Jobs pages are set to `noindex`.

### Spam protection
- Honeypot fields and per-IP rate limits on every public form.
- Optional **Cloudflare Turnstile** or **Google reCAPTCHA v2** on the booking, lookup and contact forms.

### Page templates & block patterns (v1.2)
- **Page templates** (Page panel → Template):
  - **About Us:** your story, "what makes us different", the fleet, testimonials and a call to action.
  - **Contact Us:** the form, your contact details, the areas you cover and a map.
  - **Services:** an intro plus every service. When this page exists, `/services/` redirects to it.
  - **Blog:** a post listing with an optional intro.
  - **Book a Taxi**
  - **Policy / legal page:** an automatic table of contents, a "last updated" date and a print button.
  - **Full width**
  - **Blank canvas (no title band):** for landing pages built from patterns.
- **Block patterns** (+ inserter → Patterns → *Taxi Peninsula*):
  - sections: hero banner, feature cards, how it works, call-to-action band, our story, values, services grid, areas, testimonials, FAQ, contact details + map, booking form
  - **page starters** offered when you create a new page: About Us, Terms & Cancellation Policy, Accessibility Statement
  - **blog outlines** offered when you create a new post: local destination guide, travel tips
- Placeholder text you must replace is shown in **dashed yellow boxes** and marked **[CONFIRM]**.

### Address suggestions & fare estimates (v1.2)
- As passengers type an address, suggestions appear (Google Places API (New)). The dropdown works with keyboard and screen readers, and is biased to Melbourne and the Peninsula.
- An optional **fare estimate** appears once both addresses are filled in (Google Routes API). It uses your rates: flagfall, per km, per minute, booking fee, airport fee, minimum fare, and a night or weekend surcharge. It is shown as a range and labelled "estimate only".
  - The estimate, distance and drive time are saved with the booking and shown to staff, drivers and the customer.
  - It stays **off until you enter your real rates** under Bookings → Settings.
- Google is only ever called from the server, so **the API key is never exposed in the browser**. Results are cached to keep Google costs down.

### Terms, accessibility & cookies (v1.2)
- If a Terms & Cancellation Policy page exists, customers must tick **"I accept the terms and cancellation policy"** before booking. The time they accepted is stored on the booking.
- Setup creates **draft** Terms and Accessibility Statement pages. They stay drafts until you replace the [CONFIRM] notes and publish.
- **Google Analytics 4 with a consent banner:**
  - Nothing loads from Google until the visitor clicks **Accept**, and **Reject** is just as prominent.
  - Visitors can change their choice later via "Cookie settings" in the footer.
  - Staff visits are not tracked.

### Local SEO (v1.2)
- **Breadcrumbs**, with matching `BreadcrumbList` structured data, on pages, services, suburb pages and blog posts.
- **Suburb pages** get "Local details" fields: places you often travel to, local travel notes, and local questions (these also become FAQ structured data). Fill them in with real local knowledge.
- **Google Business Profile:** add your profile link (included in the structured data). After a completed trip, customers get a one-time **"Leave a review"** email and SMS.
- **Images:** featured images fall back to a descriptive alt text, and editors are warned when alt text is missing. Uploaded file names are tidied, e.g. `IMG_1234 (1).JPG` becomes `img-1234-1.jpg`.
- The WordPress sitemap excludes Manage My Booking, Driver Jobs and user archives. Submit `https://YOUR-SITE/wp-sitemap.xml` in Google Search Console.

### Security hardening (v1.2)
Each item can be switched under **Bookings → Settings → Security hardening**:
- security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`), plus optional HSTS
- theme and plugin **file editors disabled**
- **XML-RPC blocked**
- **usernames hidden**: `?author=` scans, author archives, the public users API, the users sitemap and "unknown username" login messages
- WordPress version number hidden
- **Cloudflare-aware rate limits:** the visitor's real IP is used only when the request really comes from Cloudflare's network

A **Security check** panel under Bookings → Setup flags HTTPS, error display, secrets stored in the database, an `admin` username, outdated WordPress or PHP, and recommends two-factor login and backups.

### Dynamic content (v1.3)
**Content that updates itself**
- **Live trust numbers** under the home page hero: trips completed (counted from your bookings, plus any trips from before the website), suburbs served, vehicles, and the year you started. Figures round down (4,873 shows as "4,800+"), and the trip count stays hidden until it reaches a threshold you set.
- **Live Google reviews**, refreshed daily through the Places API:
  - shown exactly as Google returns them, including lower ratings, with the author's name, a link to the review and Google attribution
  - the star rating and review count update automatically
  - connect your listing under Bookings → Settings → *Find your Google Place ID*
- **Announcement bar** (wp-admin → **Announcements**):
  - three styles (information, heads-up, urgent), an optional link, and start/end dates
  - visitors can dismiss it
  - it still switches on and off at the right time on cached pages
- **Popular destinations**, built from real bookings in the last 12 months:
  - a place only appears if it looks public (hospital, airport, centre…) **and** at least 3 different passengers went there, so a home address can never show
  - staff can hide, rename or link a guide under Bookings → **Destinations**
  - each has a **Book** button with the destination filled in
- **Blog that links itself:**
  - reading time on every post
  - an automatic contents list on posts with 3 or more sections
  - "Keep reading" related posts
  - **suburb guides:** tag a post with a suburb (e.g. `frankston`) and it appears on that suburb's page, and the post links back

**Interactive tools**
- **"Do you cover my suburb?" checker** on the home, Contact and Areas pages:
  - instant answer that tolerates typos
  - add alternative names and postcodes to each service-area line: `Frankston | Frankston South | 3199`
- **Instant FAQ search** that filters questions as you type, with a live result count for screen readers.

**People & trust**
- **Meet the drivers** (About page and `[tp_drivers]`):
  - each driver's first name, photo and bio appear only when "Show on the website" is ticked on their profile, which requires their consent
  - once a driver is assigned, the passenger sees "Your driver" with their photo on Manage My Booking
- **Fleet photo gallery:** a "Photo gallery" box on each vehicle opens a full-screen viewer. It supports the keyboard (arrows, Esc), announces "Photo 2 of 5", and reads out alt text and captions.
- **Wheelchair safety video** (Customize → Taxi Peninsula → Wheelchair safety video):
  - use a YouTube/Vimeo link, or upload an MP4 with a `.vtt` captions file
  - nothing loads from YouTube until the visitor presses play (privacy-enhanced mode)
  - includes an optional transcript
- **Partner logos** (wp-admin → **Partners**): a logo only appears once "We have written permission to show this logo" is ticked.

**Growth**
- **Drive With Us** page template and application form. Applications are saved under Bookings → Enquiries ("Driver application") and emailed to you. Setup creates it as a draft with [CONFIRM] notes for pay and conditions.
- **Seasonal pages:**
  - use the *Seasonal / event landing page* pattern
  - schedule go-live with Publish → Schedule, and set **"Unpublish automatically"** in the side panel, which moves the page to drafts on that date
- **"Text us" / WhatsApp buttons** next to "Call now" on phones. Set the numbers in Customize → Contact details.

**Look & feel**
- **Dark mode:** follows the device setting, with a Dark mode button beside the text-size and high-contrast controls.
- **Time-of-day hero message**, e.g. "Home from the hospital? Book a pick-up" in the afternoon. It uses Melbourne time and is edited in Customize → *Live numbers & hero messages*.

### Home & contact page upgrades (v1.4)
- **Home page builder** (Customize → Taxi Peninsula → *Home page layout*): tick to show or hide each of the 14 sections, and reorder them with ▲ ▼. It works with the keyboard and screen readers. The hero always stays on top. Edit every section's heading and intro under *Home page headings & text*; leave a field empty to keep the default wording.
- **Quick-book bar in the hero:** From, To and Date, with Google address suggestions if they're switched on. "Continue" opens the booking form with those details filled in and focuses the next empty field. It can be switched off in *Home page layout*.
- **Seasonal hero photos** (Appearance → **Hero photos**): add a photo with From and Until dates, optionally repeating every year (e.g. every December). It replaces the normal hero image during those dates.
- **"Who we help" panels:** four audiences (passengers, family & carers, NDIS coordinators, hospitals & aged care). Each has an editable heading, text and link under Customize → *Who we help panels*. Clear a heading to hide that panel.
- **Top-questions FAQ strip:** tick "Show on the home page" on any FAQ. If fewer than four are ticked, the first FAQs fill the gap. It links to "See all FAQs".
- **Live "Open now" status:** in Customize → Contact details, untick "Open 24 hours, 7 days" and enter hours like `Mon-Fri 06:00-22:00` / `Sat 07:00-20:00` / `Sun closed`.
  - The top bar, contact card and footer then show e.g. "Open now · phones answered until 10pm" or "Closed now · we open tomorrow at 7am".
  - It's calculated in Melbourne time, so it stays correct on cached pages.
  - The contact page shows the weekly table, and the hours are added to your Google business data.
- **"What can we help with?" chooser** at the top of the Contact page. It sends each enquiry to the right place:
  - booking a trip → the booking form
  - changing a booking → Manage My Booking
  - NDIS accounts → the NDIS page
  - feedback / complaints → the complaints page
  - lost property → the contact form with "Lost property" pre-selected
  - driver jobs → Drive With Us
- **Complaints process:** Setup creates a draft *Complaints & Feedback* page. It covers how to complain, the steps and timeframes, and escalation to Commercial Passenger Vehicles Victoria and the NDIS Quality and Safeguards Commission. Response times and the regulators' contact details are marked [CONFIRM].
- **Enquiry auto-reply:** every contact form enquiry now gets an acknowledgement email. Complaints also get a link to the complaints process. Set a reply time (e.g. "within one business day") in Customize → Contact details, or leave it empty to not promise one.

### Design options (v1.5)
Everything is under **Appearance → Customize** and previews before you publish.

**Logo & branding** (*Site Identity*)
- Upload your logo, then set its **height on computers and on phones** with sliders.
- **Extra logos:** a **dark mode** version (usually white), a **high contrast** version (plain black) and a **footer** logo. The right one swaps in automatically.
- **Show in the header:** the logo only, or the logo with the site name and tagline. On small phones the name is hidden visually but still read by screen readers.
- **Editable tagline** under the name (default "Wheelchair Accessible Taxis"). Leave it empty to hide it.

**Colours** (*Design → Colours*)
- **Five ready-made schemes:** Navy & Yellow (original), Teal & Amber, Forest Green & Lime, Charcoal & Orange, Purple & Gold. Picking one fills in the colour pickers.
- **Pickers** for the main colour, accent, links, page background and footer. Shades such as hover colours, tints, borders, button text and the dark-mode link colour are worked out automatically.
- **Contrast warnings:** a warning appears under a colour, with its contrast ratio, if the combination fails WCAG AA (e.g. white text on a light main colour).
- **Editor palette:** the block editor's colour palette follows your choices, and pattern blocks use them too.

**Fonts & shape** (*Design → Fonts & shape*)
- **Fonts:** Atkinson Hyperlegible (default), Lexend, Inter or Source Sans 3. All are stored in the theme (`assets/fonts`, SIL Open Font License), so nothing is loaded from Google. The chosen font is preloaded.
- **Sizes and weights:** base text size (90–125%) and heading weight.
- **Shapes:** button shape (pill, rounded, square), card corner size and shadow strength (none, soft, strong).

**Header** (*Design → Header*)
- **Layouts on computers:** logo left with menu right, everything centred, or a logo row above the menu.
- **Sticky header:** on or off.
- **Header buttons:** show or hide the phone and "Book" buttons and change their wording.
- **Top bar:** contact details or none. It is hidden on phones, where the bottom bar has Call. (Since v2.1 there are no on-page text-size, contrast or dark-mode buttons: the site follows each visitor's device settings.)
- **Automatic Menu button:** if the full menu doesn't fit on a computer screen (a long menu, a big logo, larger text), the header switches to the Menu button instead of overflowing.

**Home page hero** (*Design → Home page hero*)
- **Background:** gradient, solid colour, or the hero/seasonal photo with an adjustable darkening overlay (keep it at 55% or more).
- **Beside the text:** the photo, the badge card, or nothing.
- **Text position and height:** left or centred text; short, medium or full-screen height.

**Footer** (*Design → Footer*)
- **Columns:** automatic, 2, 3 or 4.
- **Footer menu:** show or hide it.
- **Social links:** Facebook, Instagram, LinkedIn and YouTube icons. They're also added to your Google business data (`sameAs`).
- **Copyright line:** your own text, where `{year}` and `{site}` are filled in for you (e.g. "© {year} {site} · ABN …").

**Pages & blog** (*Design → Pages & blog*)
- **Page title banner:** the main colour, an image (a page's featured image, or a default banner image), or plain.
- **Blog:** grid or list layout, the sidebar on or off (for the blog and single posts), and posts per page.
- **Back to top button:** show or hide it.

### Animations (v1.6)
Lightweight animated illustrations, drawn in SVG and CSS. There are no video files or scripts to download, and they use your chosen colours.
- **Taxis driving by:** a maxi taxi and taxis drive along a road at the bottom of the home page hero, under every page title banner, and along the top of the footer.
- **Door-to-door pickup scene:** a maxi taxi pulls up at a house, lowers its rear ramp, and a passenger in a wheelchair rolls aboard before it drives off.
- **Airport scene:** a taxi drops a traveller at *Departures* while a plane takes off, then a maxi taxi picks up a wheelchair passenger at *Arrivals*.
- **Where the scenes show:**
  - the home page section "How a trip works" (move or hide it in *Home page layout*)
  - every service page (airport services get the airport scene, the rest get the pickup scene)
  - anywhere you add `[tp_scene name="pickup"]`, `[tp_scene name="airport"]` or `[tp_scene name="road"]`, or the matching block patterns
- **Accessibility:**
  - every scene has a text description for screen readers, and the moving roads are hidden from them
  - a **Pause animations** button on each scene stops everything and is remembered for that visitor
  - anyone whose device asks for reduced motion sees still pictures
  - high contrast mode hides the moving roads
  - animations only run while they're on screen
- **Settings** (Customize → Design → *Animations*): turn animations on or off, and choose where the moving road appears (hero, page banners, footer). When animations are off, the scenes show as still pictures.

### Roles: operators, drivers, customers, coordinators, accounts (v1.7)
**User types**
| Role | Signs in to | Can do |
|---|---|---|
| Administrator / Booking Manager (operator) | wp-admin | Everything below: dispatch, requests, bookings, reports, finance |
| Driver | Driver Jobs page (phone) | Only their own trips |
| Customer | My Account page | Their own trips, passengers, addresses, receipts |
| Coordinator / facility | My Account page | Book for many clients, see all their bookings, invoices on account |
| Accounts (finance) | wp-admin → Invoices | Fares, invoices, payments and finance CSV only — no dispatch |

**Operator** (Bookings menu)
- **Dispatch board:** one screen per day, with "Needs a driver" at the top and a column for each driver. Change the driver or vehicle from a dropdown and it saves straight away: the driver gets a text and the customer is told. Assigning without choosing a vehicle uses the driver's **usual vehicle** (set on their user profile).
- **Clash warnings:** shown on the board, after assigning, and on the booking screen:
  - a driver who already has a trip at that time (trip length plus 15 minutes to load)
  - a vehicle without wheelchair access, or with too few wheelchair positions or seats
  - a Maxi booking given a one-wheelchair van
  - warnings never block an assignment
- **Change requests:** every customer change or cancellation request in one list, with **Approve** and **Decline** buttons. A change can be applied right there (new date, time, addresses) and include a reply. The customer gets an email and SMS either way. Approving "cancel all remaining trips" cancels the rest of a repeat booking.

**Driver** (Driver Jobs page)
- **Trip buttons:** *Accept trip → On my way → Arrived → Passenger on board → Completed*, or *No-show* once arrived.
- **Customer texts:** "On my way" and "Arrived" text the passenger automatically (Bookings → Settings → SMS). Every step is time-stamped.
- **Decline with a reason:** the trip goes back to "Needs a driver" with the reason shown, and the office is emailed and texted.
- **New driver must accept:** when a trip is reassigned, the new driver has to accept it.
- **My week:** trips for the next 7 days, plus a weekly **timesheet** with on-my-way, on-board and finish times, minutes with passengers, km, no-shows and the driver's average rating. It can be printed.

**Customer** (My Account page, created by Bookings → Setup)
- **Sign-up:** create an account (name, email, mobile, password) with the same spam protection as the booking form. Bookings made while signed in appear automatically. Older ones can be added with their reference and phone number.
- **Trips:**
  - upcoming and past trips with live status (the progress bar now shows *On the way* and *Arrived*)
  - **Book again** and **Book the return**, which copy the trip with the addresses swapped for the return
- **Passengers and addresses:** passenger profiles with wheelchair type, chair size and weight, and needs. Choosing one on the booking form fills in their details and adds the chair notes for the driver. Saved addresses can be picked from a list.
- **Receipts and invoices:**
  - receipts open from the account, the booking page and the "completed" email
  - once a fare is entered they show GST (1/11 of the fare)
  - with your **ABN** set (Bookings → Settings → Payments) they become **tax invoices**
  - account invoices show "Amount due" and your payment terms
  - print or save as PDF from the browser
- **Ratings:** customers rate a completed trip from 1 to 5 stars with an optional comment. Ratings of 3 stars or lower email the office. Driver averages show on the dispatch board and in the driver's week.

**Coordinator / facility account**
- **Sign-up:** choose "Clients or residents" when signing up and enter the organisation name. The office is emailed about each new organisation account.
- **Clients:** save each client once, with their NDIS number and wheelchair details. Bookings default to **account / invoice**, with the organisation's invoice details filled in.
- **Bookings:** see all bookings made for clients, filtered by client. Coordinators get the emails; each client gets the texts on their own mobile.

**Accounts (finance)** (wp-admin → Invoices)
- **Trip list:** finished trips and online deposits by date range, payment method, invoice status or search (invoice to, passenger, reference, NDIS number).
- **Fares and invoices:** enter the final fare and mark account invoices *Invoice sent* or *Paid*.
- **Totals:** fares, GST, paid online, amount owing on account and trips missing a fare.
- **Exports:** a finance **CSV export**, plus a link to each tax invoice. Accounts staff cannot open the dispatch board or edit bookings.

### Design upgrades (v1.8)

All of these follow your logo colours and work in dark mode and high contrast. They can be switched in **Appearance → Customize → Design**.

- **Illustrations:** drawn icons for services, "Who we help", destinations and the contact chooser, in the same style as the maxi taxi. Set *Fonts & shape → Icon style* to *Line* to use the simple outline icons instead.
- **Section dividers:** a gentle wave or a dashed road line between sections, or none (*Fonts & shape → Section dividers*).
- **Book a Taxi page:**
  - progress steps 1–4 (Trip, Needs, Payment, Your details) that fill in as you go
  - a sticky "Your trip" summary with the route, time, people, vehicle and fare estimate
  - a friendlier confirmation screen: what happens next, **Add to calendar** (.ics with a 30-minute reminder), view the booking and book the return trip
- **My Account dashboard:** a "Your next trip" card with a live countdown, trip progress, and the driver's photo and vehicle once assigned, plus small stats tiles.
- **Driver phone screen:**
  - big colour-coded step buttons, a large time display and a "Next job" marker
  - Navigate buttons switch from pick-up to drop-off once the passenger is on board
  - swipe left or right between days, with a bottom bar (Previous, Today, Next) for one-handed use
- **Dispatch timeline:** a "Timeline" view on the dispatch board shows each driver as a row of blocks across the day, with clashes outlined and a line for the current time. The board remembers your view.
- **Branded emails and invoices:** every email is sent as HTML with your logo, colours, trip-details table, buttons and contact footer, plus a plain-text copy. Receipts and tax invoices carry the same brand band.
- **Micro-interactions:** buttons show a spinner while sending, success messages pop in with a tick, and sections fade in as you scroll (turn off under *Fonts & shape*). All of this is skipped for visitors who prefer reduced motion.
- **Empty states:** friendly illustrations when there are no trips, no jobs, nothing to dispatch or no search results.
- **Mobile bottom bar:** Book, My trips, Call and Menu along the bottom on phones (*Header → Mobile bottom bar*).
- **Typography:** tighter headings, an accent bar on section titles and pull-quote testimonials.
- **App icons and share images:**
  - if no Site Icon is set, the theme makes a favicon, Apple touch icon and web app manifest from your colours
  - every page without a featured image gets a generated 1200×630 share card with its title, your phone number and the maxi taxi symbol (cached in `uploads/tp-share`)

### Languages, reviews, activity log and privacy (v1.9)

**Languages** — Tiếng Việt, 简体中文, Ελληνικά, Italiano and العربية
- A globe button in the header (and a list in the footer) switches the language. The choice is remembered, and `?lang=vi` works on any link. Visitors whose browser prefers one of these languages are offered it once, in that language.
- Translated: menus, the booking form and confirmation, Manage My Booking, My Account, the driver screen, receipts, built-in page titles, and the emails and texts customers get. Customer emails and SMS go out in the language the booking was made in, even when staff or a driver trigger them. Office emails, booking history and the activity log stay in English.
- Arabic switches the whole layout to right-to-left (`assets/css/main-rtl.css`). If you edit `main.css`, regenerate it with `npx rtlcss assets/css/main.css assets/css/main-rtl.css`.
- **Your own page text:** open a page and use the **Languages** box → *Add translation*. It makes a draft copy to translate in the editor, and visitors who chose that language are sent to it automatically. The Pages list has a Languages column.
- **Home page text you changed:** Appearance → Customize → Taxi Peninsula → *Translated home page text*.
- **Settings:** Customize → Taxi Peninsula → *Languages* turns each language on or off, shows the free interpreter line (TIS National 131 450, National Relay Service 133 677), and sets the **Auslan video** (shown by `[tp_auslan]` on the Accessibility Statement page and linked from the language menu).
- Pages not yet translated show a short note in the visitor's language with the interpreter details.
- Translation files are in `languages/` (`.po` to edit with Poedit or Loco Translate, `.mo`/`.l10n.php` used by WordPress). Vietnamese, Chinese, Italian and Arabic are complete; Greek is partly done (about 80% — untranslated lines show in English). They were written for this theme but **should be checked by a native speaker before launch**, especially anything about fares, NDIS and cancellations.
- Page caching: exclude the `tp_lang` cookie from your cache (or vary on it) so each visitor gets their language.

**Google review invitations**
- After a customer rates a trip in My Account or Manage My Booking, they are invited to leave a Google review, with a one-tap button. An email invitation follows (at most once every 6 months per address). Clicks are recorded in the booking history.
- Bookings → Settings → Google reviews: paste your *Write-a-review link* (Google Business Profile → Ask for reviews) and choose who is invited. The default is **after a 4 or 5 star rating**, as requested. Google's review policy and the ACCC's guidance say businesses should not ask only happy customers, and Google may remove reviews gathered that way, so *After any rating* is the safer choice.

**Activity log** (Bookings → Activity log)
- One record of who did what: bookings created, every status change, driver assignments and declines, each edited field (old → new; notes are logged as "changed" without their text), change requests, payments, ratings, deleted bookings, privacy requests and staff sign-ins (including failed passwords).
- Filter by booking, person, type or date, and export CSV. Each booking's History box links to its full activity. Visible to administrators and booking managers.

**Privacy (Australian Privacy Principles)**
- **Bookings → Privacy:** requests waiting, what the clean-up will remove next, *Run clean-up now*, and *Create the privacy policy page*.
- **Automatic clean-up** (daily, Bookings → Settings → Privacy): passenger details are removed from trips older than 24 months (names, phone numbers, emails, street addresses, notes and comments). References, dates, suburbs, fares and payments are kept, and account invoice details are kept for 5 years for tax. Messages and driver applications are deleted after 12 months, activity log entries after 24 months. All the periods can be changed.
- **Requests:** WordPress's Tools → Export / Erase Personal Data now include bookings, saved passengers, clients, addresses and messages. Upcoming trips are kept until they are over.
- **Customers:** My Account → My details → *Your privacy* lets customers **download their data** and **delete their account** themselves. Anyone can ask for a copy or deletion with the form on the privacy policy page (`[tp_privacy_request]`); they confirm by email first.
- **Privacy policy:** `[tp_privacy_policy]` writes a policy following the APPs from your settings: what you collect (including health and mobility information as sensitive information), who sees it, overseas services (SMS, Stripe, Google, spam protection, plus any you list), retention periods, access and correction, and complaints to the OAIC. Fill in *Where your website and email are hosted* and have it reviewed by your adviser before publishing.
- The booking form's consent now covers using mobility and health details to arrange the trip, links to the privacy policy, and records when consent was given.

### Home page redesign (v2.0)

A shorter home page that gets people booking faster: about half the length on phones.

- **New order:** hero → audience shortcuts → trust numbers → services → how it works → vehicles → animated trip scenes → reviews → areas map → FAQ → partner logos → call to action. "Who we help", "Why choose us", the full booking form, popular destinations and blog posts are still available but off by default.
- **Section editor:** Appearance → Customize → Taxi Peninsula → *Home page layout*. Drag sections (or use ▲ ▼), tick to show or hide, and **Use the recommended layout** resets to the new order. Sites that had already saved a layout keep it; press that button to switch.
- **Hero:**
  - "Book online" goes straight to the Book a Taxi page
  - trust badges (Accredited drivers, NDIS-friendly, MPTP accepted, 24/7 or 7 days) and your Google star rating sit under the buttons
  - without a hero photo, the animated maxi taxi pick-up now shows beside the text (Design → Hero → *Beside the text*)
- **Quick-book card:** from, to, date, time and wheelchair (none, 1 or 2). *Continue* opens the full form with these filled in and the right vehicle chosen. The "Booking" section can show this card or, if you prefer, the full form (*Home page layout*).
- **Audience shortcuts** under the hero: I'm a passenger, I'm booking for someone, NDIS & aged care, Hospital discharge. Edit the labels and links in *Who we help & shortcuts*.
- **How it works:** three illustrated steps, your reply time (Contact details → *Enquiry reply time*), and Book and Call buttons.
- **Services:** a tidy 3 × 2 grid with *Learn more*. Add an optional price hint ("From $45") on each Service under *Price hint*.
- **Vehicles:** up to three published Fleet vehicles with photo, wheelchair and seat numbers, ramp or hoist, and a new *Largest wheelchair it takes* field.
- **Reviews:** a featured quote (Home page headings & text → *Featured quote*, or your first testimonial) above a sideways-scrolling slider with previous and next buttons.
- **Areas map:** a built-in map of the bay and the peninsula with your service suburbs marked. No map service or API key is needed and nothing loads from elsewhere. Suburbs the map doesn't know are left off; the suburb checker sits beside it.
- **Partners** show as a slim greyscale logo strip.
- **Phones:** tighter spacing, services as a compact two-column list, vehicles swipe sideways, and the map replaces the long suburb list. The bottom bar keeps Book and Call one tap away.

### Fixes, design and WhatsApp (v2.1)

**Fixes**
- Pick-up and return times accept any minute (9:53 used to be rejected).
- **Menu on computers:**
  - the full menu shows from 1025px wide
  - the language button is a compact globe
  - if the menu still doesn't fit, the Menu button sits at the right and opens a tidy drop-down panel
  - the header slims down as you scroll
- **Drop-downs:** each parent item has a ▾ button that opens its sub-menu by click, tap or keyboard (Escape closes). On phones, sub-items fold away under that button.
- **Address boxes without a Google Maps key** no longer suggest bare suburb names (which replaced the street address). A "We cover …" hint shows instead.
- **Booking checks**, in the browser and on the server:
  - the return pick-up must be after the first pick-up
  - passengers and wheelchairs must fit the chosen vehicle (filter `tp_vehicle_capacity` to match your fleet)
  - online bookings can be made up to 12 months ahead (Bookings → Settings → Recurring trips)
- **Removed display options:** the text-size, high-contrast, dark-mode and pause-animation buttons are no longer shown to visitors. The site follows each visitor's own device settings instead.
- **Smaller fixes:**
  - choosing "No wheelchair" in the quick-book card now explains why a standard taxi was picked
  - "Hospital discharge" goes to booking
  - videos load nothing from YouTube until play is pressed
  - the vehicle scroller works with a keyboard
  - heading levels are fixed on the Services and Blog pages
  - the top bar is marked as a page area for screen readers
  - the top bar is hidden on phones
- **Saved passengers:** choosing a saved passenger or client on the booking form fills in their details again. A script name clash had broken this in v1.9–v2.0.

**Design**
- **Services mega-menu:** the Services menu item opens every service with its icon and a short description, plus a Book now card. Add the CSS class `mega` to use it on another top-level item.
- **Shorter hero on computers:** the quick-book card sits beside the text (Design → Hero → *Beside the text*).
- **Photos:** services use their featured image when one is set. Fleet, drivers and the hero already take photos. Use your own photos of your vehicles, drivers and (with consent) passengers rather than stock images.
- **Service pages:**
  - a "What to expect" timeline
  - a "Typical fares" card
  - questions for that service
  - a booking card in the sidebar
  - each Service has new fields for these
- **Area pages:** the map highlights the suburb, with rough travel times to the city, the airport and nearby hospitals.
- **Meet the drivers** on the home page, with languages spoken and years driving (Users → driver → Public driver profile).
- **Reviews:** one overall rating, with no stars on every card, and a "Read all reviews on Google" button.
- **Booking form:** "I am the passenger — use my account details", and larger boxes and tick boxes.
- **Friendlier 404 and empty search pages**, with Book, Call, search and popular pages.
- **Print:** a print layout for trip confirmations. The booking page and Manage My Booking have a Print button.

**WhatsApp**
- A floating "WhatsApp us" button opens WhatsApp on your number with a message already typed. On the Manage My Booking page the message includes the booking reference.
- Settings: Customize → Taxi Peninsula → Contact details (WhatsApp number, show the button, message).

## Install

1. Zip the `taxi-peninsula` folder and upload it under **Appearance → Themes → Add New → Upload**. Then activate it.
2. **Settings → General:** set the timezone to **Melbourne**.
3. **Settings → Permalinks:** choose "Post name".
4. **Bookings → Setup:** click **Create starter content**.
5. **Settings → Reading:** choose a static front page (for example a page called *Home*), and set a *Blog* page as the posts page.
6. **Appearance → Customize → Taxi Peninsula:** check the contact details, hours, hero text and service areas. Upload your logo under *Site Identity* and choose colours and fonts under *Design*.
7. **Bookings → Settings:** connect SMS, Stripe and spam protection as needed (details below).
8. **Users → Add New:** add drivers with the **Driver** role, their mobile number and usual vehicle; office staff as **Booking Manager**; bookkeepers as **Accounts (finance)**. Customers and coordinators sign up themselves on the My Account page.
9. Review the starter content: FAQs, services, suburb pages and the example fleet vehicles (add photos, then publish them). Add real **Testimonials**.
10. Install an SMTP plugin, for example WP Mail SMTP, so emails are delivered reliably.

### SMS (ClickSend or Twilio)
Create an account with either provider and paste its credentials into **Bookings → Settings**. Set a sender ID (for example `TaxiPen`) or your SMS number. Use **Send a test SMS** to check it works. Messages are billed by the provider.

### Stripe deposits
1. Turn on **Offer online deposit**, set the amount, and paste your **secret key**.
2. In Stripe, go to **Developers → Webhooks** and add an endpoint at `https://YOUR-SITE/wp-json/taxi-peninsula/v1/stripe` for the event `checkout.session.completed`.
3. Paste that endpoint's **signing secret** into the settings.

Payments happen on Stripe's hosted checkout, so card details never touch your site.

### Google Maps (address suggestions & fare estimates)
1. In Google Cloud, create a project with billing, and enable **Places API (New)** and **Routes API**.
2. Create an API key and **restrict it** to those two APIs and to your server's IP address. The key is only used server-side.
3. Paste the key in Taxi settings → Settings → Maps, addresses & fare estimates (or use `TP_GOOGLE_MAPS_KEY` in wp-config.php).
4. Enter your fare rates, then tick **Show a fare estimate**.

### Addressfinder (Australian address suggestions)
1. Sign up at addressfinder.com.au and copy your licence key from Account → Credentials.
2. Paste it in Taxi settings → Settings → Maps, addresses & fare estimates, and choose "Addressfinder" or "Both".

### Google Analytics
Paste your GA4 measurement ID (`G-…`) in Bookings → Settings → Analytics & cookies. The consent banner appears automatically.

## Hosting hardening
A theme can only do part of this; the rest belongs in your server settings.

**1. wp-config.php** (above the "stop editing" line):
```php
// Keep API secrets out of the database.
define( 'TP_STRIPE_SECRET_KEY', 'sk_live_...' );
define( 'TP_STRIPE_WEBHOOK_SECRET', 'whsec_...' );
define( 'TP_CLICKSEND_API_KEY', '...' );      // or TP_TWILIO_AUTH_TOKEN
define( 'TP_CAPTCHA_SECRET_KEY', '...' );
define( 'TP_GOOGLE_MAPS_KEY', '...' );

define( 'DISALLOW_FILE_EDIT', true );          // no code editing from wp-admin
define( 'FORCE_SSL_ADMIN', true );
define( 'WP_DEBUG', false );
define( 'WP_DEBUG_DISPLAY', false );
define( 'WP_AUTO_UPDATE_CORE', 'minor' );
```

**2. Security headers at the server.** These also cover images and files that WordPress doesn't serve. For Apache (`.htaccess`):
```apache
<IfModule mod_headers.c>
  Header always set X-Content-Type-Options "nosniff"
  Header always set X-Frame-Options "SAMEORIGIN"
  Header always set Referrer-Policy "strict-origin-when-cross-origin"
  Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
</IfModule>
<Files wp-config.php>
  Require all denied
</Files>
<Files xmlrpc.php>
  Require all denied
</Files>
```
For nginx:
```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
location = /xmlrpc.php { deny all; }
location ~* /wp-content/uploads/.*\.php$ { deny all; }
```

**3. Everything else:**
- Use HTTPS everywhere.
- Enable **two-factor login** (the "Two Factor" plugin) for every administrator and Booking Manager.
- Keep daily **off-site backups**.
- Keep WordPress, PHP (8.1+) and plugins updated.
- File permissions: 644 for files, 755 for folders, 600 for `wp-config.php`.
- Don't use an account called `admin`.

## Shortcodes
`[tp_booking_form]` `[tp_booking_lookup]` `[tp_contact_form]` `[tp_faq]` `[tp_faq topic="booking"]` `[tp_fleet]` `[tp_fleet limit="2"]` `[tp_ndis]` `[tp_testimonials]` `[tp_driver_jobs]` `[tp_services]` `[tp_areas]` `[tp_contact_details]` `[tp_map]` `[tp_map q="Frankston VIC"]` `[tp_stats]` `[tp_suburb_checker]` `[tp_destinations]` `[tp_drivers]` `[tp_video]` `[tp_partners]` `[tp_driver_apply]` `[tp_contact_chooser]` `[tp_faq featured="yes" limit="4" search="no"]` `[tp_quote_request]` `[tp_lost_property]` `[tp_newsletter]` `[tp_callback]` `[tp_places]` `[tp_places kind="to"]` `[tp_pay_options]` `[tp_cancellation_policy]`

## Before going live
- **Complaints page:** replace the [CONFIRM] response times and add the regulators' current contact details, then publish it. The chooser and the auto-reply link to it once it's published.
- **Opening hours:** if you're not truly 24/7, untick "Open 24 hours" and enter real hours. The live status, contact page and Google data all use them.
- **Google reviews:** Google requires its logo next to reviews shown without a map. Upload the official logo from Google's brand resources and paste its URL in Bookings → Settings → Google reviews.
- **Driver profiles and partner logos:** only tick "show" once you have the person's or organisation's permission.
- **Terms and Accessibility pages:** replace every **[CONFIRM]** note with your real policy, have the terms checked, then publish. Customers only have to accept the terms once that page is published.
- **Fare estimates:** switch them on only when the rates match your real fares.
- **Check the wording against your real service.** This covers the starter FAQs and service text, and home page claims such as "24 hours", "accredited drivers" and "ramp & hoist vehicles".
- **Add local detail to suburb pages** (nearby hospitals, landmarks). Pages that only use the default text are thin content for Google.
- **Place pages and glossary terms:** check every [CONFIRM] detail on site (entrances, drop-off points, MPTP subsidy amounts) before publishing.
- **BPAY:** you need a biller code from your bank before the BPAY box appears. Check whether your bank uses the standard check digit (MOD10V01) for reference numbers; if not, choose "No check digit".
- **Cancellation fees:** make the fees in Taxi settings → Settings → Recurring trips match your published terms.
- **Security hardening** is now on by default. If you use Jetpack or the WordPress mobile app, untick "Block XML-RPC".
- **Exclude the booking, Manage My Booking and Contact pages from page caching.** Their forms use security tokens that go stale when cached.
