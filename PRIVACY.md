# Orbit — Privacy Policy

[Español](https://ericrogerstechnology.com/Orbit/PRIVACY-es.html)

**Last updated: December 30, 2026**

Orbit (listed on the App Store as **Orbit Dashboard**) is an independent life-dashboard
app. This policy explains what the app does and does not do with your information. The
short version: **Orbit has no account, no ads, and no analytics. The developer operates
no servers and never receives your data.**

Orbit reaches into a lot of your personal information — calendar, reminders, health,
mail, contacts, photos, location. It is used on your devices, for your dashboard, and
some of it is saved in your own private iCloud, as described below. None of it is sent
to the developer.

---

## What we collect

**Nothing is collected by the developer.** Orbit has no user accounts, no sign-in, no
advertising, no third-party analytics or tracking SDKs, and no developer-operated
backend. There is no server of the developer's anywhere in the picture.

## Where your data lives

What you create or import in Orbit — captures, notes, tasks, projects, journal entries,
people, saved links and documents, settings and dashboard layout — is stored:

- **On your device**, and
- **In your own private iCloud** (Apple CloudKit private database and iCloud
  Key-Value Storage), so it can sync across your iPhone, iPad, Mac, Apple TV, and
  Apple Watch.

**Health Records are different: they stay on your device only** and do not sync. See
"Health Records" below.

iCloud sync uses **your** Apple Account and Apple's infrastructure. It is governed by
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/). The developer has no
access to your iCloud data.

## Information Orbit reads from your device

Each of these is **opt-in** — Orbit asks first, and works without any of them:

- **Calendar and Reminders** — read, and written when you add or complete something.
  These come from Apple's own Calendar and Reminders databases on your device.
- **Apple Health** — activity, sleep, workouts and other metrics, read from Apple Health to
  show your Health page, widgets and Watch app. A few basics (steps, active energy,
  exercise, stand, sleep and resting heart rate) show once you allow access; every other
  metric stays off until you turn it on. Orbit does not write to Apple Health.
- **Health Records** — an organizer for medications, labs, symptoms, conditions,
  vaccinations, appointments and documents. It holds what you type or scan, and, on iPhone
  and iPad, what you choose to bring in with **Import from Apple Health** (lab results,
  medications, immunizations, conditions and allergies from your providers). Orbit reads
  those only when you tap Import. Health Records are saved on **your device only**; Orbit does
  not put them in iCloud. Earlier versions of Orbit synced them through your own private
  iCloud. That copy stays there until you remove it in **Settings → Health data → Remove
  Health Records from iCloud**. If you choose **Share Health Records**, Orbit makes an
  encrypted copy for the person you pick, with a separate code to open it.
- **Contacts** — if you connect Contacts, you choose which contacts Orbit **copies** into its
  People section: only the ones you pick, or everyone. A copy holds the contact's name, phone
  number, email, company, birthday and other dates, so Orbit can show birthdays and reconnect
  nudges and keep your own notes with each person. If an earlier version of Orbit already
  copied everyone, that continues until you change it in **Settings → Contacts**. Copies are
  saved on your device, sync through your own private iCloud, and update when your address book
  changes. You can delete people from Orbit at any time.
- **Photos** — shown in Photos and on your Timeline. Your library is changed only when you
  ask, for example to save, favorite or delete a photo.
- **Camera** — only when you choose to scan or photograph something.
- **Location** — "When In Use" only, for weather. See below.
- **Microphone and speech recognition** — only while you are dictating or recording. See
  below.

Orbit **never uses your health information for advertising or marketing, and never sells
it**. Nothing in this list is sent to the developer.

## Location (used only for weather)

If you use Weather, Orbit asks for **"When In Use"** location access to show local
conditions. A latitude and longitude are sent to the weather provider, **Open-Meteo**
(`open-meteo.com`), to fetch a forecast. On iPhone, iPad and Mac they are first rounded to
about 1 km (0.6 miles); the Apple Watch app sends the location the watch reports. Nothing
that identifies you is sent with them, and they are never used for advertising or tracking.
Apple's Maps service turns the location into a place name.

Orbit keeps the **last rounded location on your device**, so it can check for weather alerts
when the app isn't open. It is not synced, and each new forecast replaces it. If you never
use Weather, the app does not request your location.

## Dictation and on-device intelligence

Capture can parse what you type or dictate into a task, note, idea, quote, or person.
That parsing happens **on your device** using Apple's on-device models.

**Speech-to-text is different and worth being clear about.** Orbit uses Apple's Speech
framework to turn dictation and recordings into text. Orbit asks for this to happen on your
device whenever your device and language support it. When they don't, Apple may perform the
recognition on Apple's servers. That step is Apple's, governed by
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/) — the developer never
receives your audio or the transcript. If you would rather nothing leave the device,
type your captures instead of dictating them.

## Mail

If you connect email accounts, Orbit talks **directly from your device to your mail
provider** over IMAP/SMTP. There is no mail server of the developer's in between.

**Your mail passwords are stored in the Keychain** — not in a settings file, and not
anywhere the developer can read. If you use iCloud Keychain, Apple syncs them, end-to-end
encrypted, to your own devices. For providers that require them (such as Gmail), use an
app-specific password.

Messages can include images that load from the sender's servers when you open them, as in
other mail apps. If you tap Unsubscribe, Orbit sends the request to that mailing list.

Deliveries and travel details are recognised by reading mail **you already have**, on
your device — matching sender domains and tracking numbers. Orbit does **not** contact
carriers, airlines, or booking sites to do it.

## Other services

Each of these is used only when you use the feature, and each talks directly from your
device:

- **News / RSS** — the feeds you add, and the articles and images in them. When you search
  for feeds, your search words go to **Feedly** (`feedly.com`). No Feedly account is used.
- **Finance** — prices, past prices, symbol search and headlines about a symbol from Yahoo
  Finance (`query1.finance.yahoo.com`), which sees the symbols you look at. Business headlines
  come from CNBC and MarketWatch. The national debt comes from the U.S. Treasury
  (`api.fiscaldata.treasury.gov`), which sees the dates you ask about. What you enter in Portfolio (shares and prices paid) is kept
  on your devices and in your own iCloud. The amounts are never sent to any of them.
- **Gas prices** — if you enter a ZIP code in the Auto section, Orbit asks **AAA**
  (`gasprices.aaa.com`) for your state's average. Only the state is sent, never the ZIP code.
- **Knowledge** — when you save a link, Orbit fetches that page from its website. For a
  YouTube link it fetches the video's captions from YouTube, and for a podcast link the
  episode's audio. The text is saved in Orbit, and questions about it are answered on your
  device.
- **App Store Connect sales** — if you ship apps, Orbit reads your own sales reports from
  `api.appstoreconnect.apple.com` using an API key **you** create and paste in. The key is
  stored in your Keychain. App names and icons come from Apple's App Store.
- **Maps** — when you search for a place, the search goes to Apple's Maps service.

Like any website, these services can see your device's network (IP) address when it
connects. Their own privacy policies apply. The developer receives nothing from any of them.

## Day One and Apple's Journal

You can send a journal entry drafted in Orbit to **Day One** or to **Apple's Journal**, and
send notes to Day One. **Nothing is sent until you tap Send.** Orbit then hands the text you
reviewed, and any photos or Orbit pictures you picked, to that app on your device: directly for
Day One, or through the share sheet for Apple's Journal. Pictures for Day One go through your
device's clipboard. Your photos from the day are shown in a draft only if you allow access to
Photos, and only the ones you pick are sent.

You choose what a draft includes and can switch off any line before you send. It can include
your own words, calendar events, finished reminders, people, trips, notes, projects,
countdowns, the weather, news and your Orbit briefing. **Health information, mail, app sales,
finance, pay and retirement details are left out unless you turn them on.** If you do, a draft
can show what you chose from Apple Health, and medication names only if you turn those on too.
Orbit shares health information this way only at your request, and never for advertising.

The titles and notes Orbit suggests are written **on your device**. Apple Intelligence, where it is
available, helps choose a title. The text of
your day is not sent to the developer or to an AI service.

Your portfolio is never added to a draft.

What the journal app does with an entry, including syncing it, is covered by
[Day One's privacy policy](https://dayoneapp.com/privacy-policy/) or
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/). Drafts stay on your device,
are not synced, and are deleted after about 7 days.

## Network connections the app makes

To summarise, Orbit contacts:

1. **Apple** — iCloud to sync your own data across your own devices, plus Maps, the App
   Store and, when needed, speech recognition.
2. **Your mail provider** — directly, only if you connect an account, along with images and
   unsubscribe links in your messages.
3. **Open-Meteo** — for weather, only if you use it.
4. **Yahoo Finance, CNBC, MarketWatch, the U.S. Treasury, AAA, Feedly and App Store Connect** — only if you use those features.
5. **RSS feeds you have added, and links you save to Knowledge.**

Links you tap open in your browser or another app. No data is sent to the developer or to
any advertiser.

## Face ID

If you turn on App Lock, Orbit uses Face ID (or your device passcode) to protect the
app. Authentication is handled entirely by iOS — **the app never receives your biometric
data**, only a yes-or-no answer from the system.

## Backup and export

Orbit takes automatic snapshots and can export your data to a file that you control.
Those files are created on your device and go wherever you choose to put them — the
developer never receives them. A backup can include your Health Records, photos and
documents, and **it is not encrypted**, so keep it somewhere safe. Passwords are never
included.

## In-app purchases

Any purchase is processed entirely by **Apple's App Store**; the developer receives only
Apple's standard sales reports and **never** sees your payment details.

## Children

Orbit is not directed to children and collects no personal information from anyone.

## Changes to this policy

If this policy changes, the updated version will be posted here with a new "Last
updated" date.

## Contact

Questions about privacy? Contact: **Eric@EricRogersTechnology.com**
