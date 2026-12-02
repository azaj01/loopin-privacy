---
title: Loopin Privacy Policy
---

**Effective date:** 2 December 2026
**Last updated:** 2 December 2026

This policy explains what the Loopin app ("Loopin", "the app") does with your
information. Loopin is made by **Azaj Patel**, an independent developer based in India
("we", "us"). The latest version of this policy is always at **https://azaj01.github.io/loopin-privacy/**.

---

## 1. The short version

- **Your data lives on your phone.** What Loopin imports and what it builds
  from it are stored on your device, in an encrypted database and local
  files. There is no Loopin account and no Loopin server that holds your data.
- **We don't see your data.** We don't run analytics, ads, crash reporting or
  tracking. We don't sell or share your data.
- **Some features send data to other companies, only when you turn them on.**
  For example, a cloud AI model you choose, your email provider, or Google
  Drive for an encrypted backup. Section 5 lists each one.
- **You are in control.** Every source and every cloud feature is optional,
  and you can turn it off or delete the data at any time.

## 2. Who makes Loopin

Loopin is made by Azaj Patel, an independent developer in India. Contact:
azajcodes@gmail.com.

Loopin has no servers and no accounts. We never receive what Loopin stores
or reads on your phone, and we don't run an AI model for you: the AI runs on
your phone, or with the cloud AI provider you choose with your own key, under
that provider's terms (section 5).

The only personal data we ever receive is what you choose to send us, such
as a feedback email or an answer report. Privacy laws like the EU/UK GDPR
call the person responsible for such data the "data controller"; for those
emails, and only those, that is us.

## 3. What Loopin can read on your phone

Loopin only reads a source after you connect it or allow it. Each one is
optional.

| Source | What Loopin reads | How you turn it on |
|---|---|---|
| **Calendar** | Events on your phone's calendar (title, time, place, attendees, notes) | You connect Calendar and allow the calendar permission |
| **Contacts** | Names, phone numbers and email addresses, to recognise the same person across chats, email and meetings | You allow the contacts permission |
| **Email** | Messages from accounts you connect: Gmail (Google sign-in), Outlook / Microsoft 365 (Microsoft sign-in), or any IMAP account (with an app password you enter). **Read-only:** Loopin never sends, moves or deletes email | You add an email account |
| **WhatsApp chats** | Chats you export from WhatsApp and share to Loopin (text and the media files you include) | You use WhatsApp's "Export chat" and share it to Loopin |
| **Bookmarks and links** | Links you share or import, and the text of those web pages | You share a link or import a bookmarks file |
| **Files and folders** | Documents in folders you pick (text, PDF, Word, PowerPoint, Excel, web pages) and files you share to Loopin | You pick a folder or share a file |
| **Photos and videos** | Photos and videos in your gallery, read where they are. Loopin creates a short description and a search index of each on your phone. Nothing is copied | You connect Photos & videos and allow the permission |
| **Phone history** | Which apps were open, when and for how long (app names and times only, never what you did inside them) | You allow "Usage access" in Android settings |
| **Message notifications** | New message notifications from the apps you pick (sender name, chat name, message text). Nothing from other apps, nothing older than today | You allow "Notification access" in Android settings and pick the apps |
| **Microphone** | Your voice, only while you hold or tap the mic button, or while you record a meeting | You allow the microphone permission |
| **Notes and chats with Loopin** | What you type or say to Loopin | You use the app |
| **Screen of other apps (phone agent)** **(only in versions of Loopin that include this feature)** | The content of the screen of the app Loopin is working in, while it does a task you gave it | You turn on Loopin's accessibility service |
| **Calls you choose to record** **(only in versions of Loopin that include this feature)** | The audio of a call (your side and the other side), and on Google Meet the name of the person speaking | You turn on call recording and tap Record on a call |

Loopin also uses some information from your phone to work properly: the
phone model, Android version, free storage and chip type (to pick the right
AI model), and the installed apps that can be opened (so the assistant can
open an app when you ask). This stays on your phone.

## 4. What Loopin does with it, on your phone

- **Organises it.** Loopin turns what you import into a private knowledge
  base: notes, pages about people and projects, a timeline, and a search
  index.
- **On-device AI.** By default, AI runs on your phone: a language model, a
  search ("embedding") model, and a speech-to-text model (Whisper). These
  models read your data on the phone only.
- **Answers your questions** and helps with tasks you ask for.
- **Reminds you** of routines you turn on (for example, a daily brief).

### Where it is stored

- In the app's private storage on your phone, in an **encrypted database**
  (the key is kept in Android Keystore) and in local files.
- Loopin is excluded from Android's cloud backup and device-to-device
  transfer. Your data only leaves the phone in the ways listed in section 5.
- Sign-in tokens and API keys you enter are kept in Android Keystore.

## 5. What leaves your phone, and to whom

Nothing below happens unless you turn on the feature. Each transfer uses an
encrypted connection (HTTPS/TLS).

### 5.1 Cloud AI provider you choose (optional)

Some features can use a cloud AI model instead of, or as well as, the
on-device model: answering questions, writing wiki pages, the phone agent,
live call suggestions and some background tasks. You choose the provider and
enter **your own API key**. The providers Loopin supports are:

- **OpenAI** (OpenAI, L.L.C.), privacy policy: https://openai.com/policies/privacy-policy
- **Anthropic** (Claude; Anthropic PBC), privacy policy: https://www.anthropic.com/legal/privacy
- **Google Gemini** (Google LLC), privacy policy: https://policies.google.com/privacy
- **DeepSeek** (Hangzhou DeepSeek Artificial Intelligence Co., Ltd.), privacy policy: https://platform.deepseek.com/downloads/DeepSeek%20Privacy%20Policy.html
- **OpenRouter** (OpenRouter, Inc., if you sign in with OpenRouter for the phone agent) **(only in versions of Loopin that include this feature)**, privacy policy: https://openrouter.ai/privacy

**What is sent:** the request you make and the information needed to answer
it. This can include parts of your notes, emails, chats, calendar events,
contacts, notification text, meeting transcripts, and, for the phone agent,
the text and screenshots of the screen it is working on.

**Masking.** Cloud masking is on by default. Before text is sent, Loopin
replaces personal details it can detect (such as names, email addresses,
phone numbers and similar identifiers) with placeholders, and puts the real
values back when the answer arrives. Masking is not perfect: it may miss some
details, and it does not apply to screenshots or audio. You can turn masking
off in Settings; then text is sent as written.

**How the provider uses it.** The provider receives the data under its own
terms and privacy policy, linked above, and under the account you hold with
it. Some providers may store requests for a time, and some (for example
DeepSeek, by default) may use them to improve their models unless you opt out
with them. Some providers process data outside your country (for example
DeepSeek in the People's Republic of China, and OpenAI, Anthropic and Google
mainly in the United States). Please read the provider's policy before you
choose it.

**What we do.** We never receive these requests. Your API key is stored only
on your phone.

**Gmail content and cloud AI.** Content that comes from Gmail is only sent to
a cloud AI provider when you have turned cloud AI on and agreed in the app.
Content from Gmail is sent only to providers whose API terms do not let them
use it to train their models (OpenAI and Anthropic). It is never sent to
DeepSeek or Google Gemini: with those providers, Loopin leaves Gmail messages
out of the wiki, of the assistant's answers and of its automations, and you
still read them in Loopin on your phone. Loopin's use of information received
from Google APIs adheres to the Google API Services User Data Policy,
including the Limited Use requirements.

### 5.2 Live call transcription (optional) **(only in versions of Loopin that include this feature)**

When you record a call or meeting **and** turn on live suggestions, short
pieces of audio (about 15 to 30 seconds each) are sent to **DeepSeek's speech
recognition service** while the call lasts, to show suggestions in real time.
Audio cannot be masked. The saved transcript is always made on your phone with
Whisper. Turn off live suggestions to keep all call audio on the phone.

### 5.3 Email providers (optional)

- **Google** (Gmail): when you add a Gmail account, you sign in with Google and
  Loopin downloads your mail with read-only access (`gmail.readonly`).
- **Microsoft** (Outlook / Microsoft 365): you sign in with Microsoft and
  Loopin downloads your mail with read-only access (`Mail.Read`).
- **Your IMAP server**: Loopin connects to the server you enter, with the
  app password you give it.

Loopin talks directly to your provider. We never receive your email or your
password.

**Google API Services.** Loopin's use and transfer to any other app of
information received from Google APIs will adhere to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements. Specifically: Gmail data is used only
to provide the features you see in Loopin; it is not used for advertising; it
is not sold; it is not used to train general AI or machine learning models;
and no human reads it, unless you ask us to (for example, you send us a
message to debug) or the law requires it.

### 5.4 Encrypted backup (optional)

If you turn on backup, Loopin encrypts your data **on your phone** before
sending it (AES-256-GCM, with a key protected by your passphrase and recovery
key). Only the encrypted copy goes to:

- **Google Drive**, in a hidden app folder in your own account
  (`drive.appdata`), or
- a folder you choose.

File names are encrypted too. Neither Google nor we can read the backup. If
you lose both your passphrase and your recovery key, the backup cannot be
recovered.

### 5.5 Downloading AI models

On-device models are downloaded from **Hugging Face** (huggingface.co). Some
on-device text features use Google ML Kit, which may download its own model
files from **Google**. These downloads contain no personal data, but, as with
any download, the server sees your IP address and app version.

### 5.6 Web search and web pages (optional)

Web access is **off** by default. If you turn it on, the assistant can search
the web through **DuckDuckGo** and open web pages. The search words are sent
to DuckDuckGo, and the website you open sees a normal page request. When you
save a bookmark, Loopin fetches that page to read its text.

### 5.7 Voice input

Voice notes and questions use your phone's speech recognition service. With
"Offline voice only" on, speech is recognised on the phone. If it is off, your
phone's speech service (for example Google) may process the audio online
under its own privacy policy. Loopin does not save this audio.

### 5.8 Things you send yourself

If you share something from Loopin to another app, send us feedback by email
(you see the full message, including a short technical log without your
content, before you send it), or reply in a chat through an automation you set
up (section 7), the data goes where you send it.

### 5.9 Google Play

Google Play delivers the app and app updates, and may collect information
under Google's own policy. Loopin does not add Google Analytics, Firebase or
any advertising SDK.

## 6. Call and meeting recording

- **Meetings in the room.** You can record a meeting with the microphone. You
  start and stop it. The recording is transcribed on your phone.
- **Calls (only in versions of Loopin that include this feature).** If you turn on call recording, Loopin can record a
  call on Google Meet, WhatsApp, Zoom and other apps, or a phone call, after
  you tap Record. Loopin can also be set to record some calls on its own; that
  is your choice and off by default.
- **Consent.** Recording a conversation can require the consent of everyone in
  it, depending on where you and they are. **You are responsible for telling
  the other people and getting their consent.** Loopin shows a reminder and a
  ready line to paste in the chat ("I'm recording this call for my notes").
- **Retention.** Audio is deleted after it has been transcribed, unless you
  choose to keep it for 7 or 30 days. The transcript and notes stay on your
  phone until you delete them.
- **Cloud.** Call audio leaves the phone only for live suggestions (section
  5.2).

## 7. The phone agent and accessibility **(only in versions of Loopin that include this feature)**

Loopin has an optional phone agent that can use your other apps for you when
you ask (for example, set an alarm). It uses Android's **Accessibility
Service API**. If you turn it on:

- **What it reads:** the content of the screen of the app it is working in
  (text, buttons and, when needed, a screenshot), only during a task you
  started.
- **What it does:** taps, types and scrolls in that app to finish your task.
  It asks you before it sends, submits, deletes or orders anything, and hands
  sign-ins and payments to you.
- **Where the data goes:** the screen content is sent to the cloud AI provider
  you chose (section 5.1) so it can decide the next step. Text is masked when
  masking is on; screenshots are not. 
- **Other uses of the same service:** reading the speaker's name in Google
  Meet during a call you record, if "Name the speakers" is on. The floating
  assistant and the call bubble use Android's "Display over other apps"
  permission instead and do not read your screen.
- **Before it turns on:** Loopin shows a full-screen notice explaining all of
  this, with Agree and No thanks.
- **Turning it off:** Android Settings › Accessibility › Loopin.

**Automations.** If you create a rule (for example "reply to my friends on
WhatsApp when I'm busy"), Loopin can reply through the message notification's
reply button, only in the apps and chats your rule allows, with the prefix you
set, and within daily limits. Every reply is listed in the app.

## 8. How long data is kept

- **On your phone:** until you delete it. You can disconnect a source, delete
  items, clear phone history (today, 7 days or all), or uninstall the app (or
  clear its storage in Android settings), which deletes everything Loopin
  stored on the phone. Disconnecting a mailbox stops syncing and forgets its
  sign-in; the emails already imported stay until you delete them.
- **Message notifications:** at most the last 200 messages from the last day
  are kept for processing; they are deleted when you turn the source off.
- **Call audio:** deleted after transcription by default (section 6).
- **Backups:** until you delete them from Google Drive or your folder. Turning
  off backup in Loopin stops new backups and leaves the existing backup in
  place; delete it in Google Drive or your folder.
- **With third parties:** each provider in section 5 keeps data under its own
  policy. You can delete it there, and revoke Loopin's access at
  https://myaccount.google.com/permissions (Google) or
  https://account.microsoft.com/privacy/app-access (Microsoft).
- **With us:** we hold nothing, except emails you send us, which we keep only
  as long as needed to answer you and then up to 12 months.

## 9. Security

- The database is encrypted on the phone, with the key in Android Keystore.
- You can lock Loopin with your fingerprint, face or phone PIN.
- Network traffic uses HTTPS/TLS.
- Backups are end-to-end encrypted.
- Logs never contain your content.
- The AI only proposes actions; the app checks them, and actions with side
  effects (sending, deleting, calendar changes, sharing) need your approval,
  except automations you set up yourself.

No system is perfectly secure. If someone else unlocks your phone, they may
be able to open Loopin unless you turn on the app lock.

## 10. Children

Loopin is not made for children and is not directed to children under 13 (or
the minimum age in your country). We do not knowingly process children's
data. If you think a child has used Loopin and sent us data, contact us and we
will delete it.

## 11. Your rights

Because your data stays on your phone, you can see, export, correct and
delete it yourself in the app at any time. You can also:

- withdraw consent by turning a feature or permission off;
- revoke sign-ins with Google or Microsoft;
- ask a cloud AI provider about the data it holds, under its own policy.

Depending on where you live (for example under the EU/UK GDPR or California's
CCPA/CPRA), you may have rights to access, correct, delete or port your
personal data, to object to or restrict processing, and to complain to your
data protection authority. For any data we hold about you (for example, your
emails to us), contact us at azajcodes@gmail.com and we will answer within 30 days.

We do not sell or "share" personal information for cross-context behavioural
advertising, as those terms are used in California law.

## 12. International transfers

Data you send to a provider in section 5 may be processed in other countries,
including the United States and, for DeepSeek, the People's Republic of China.
These providers are responsible for their own transfers under their policies.

## 13. Changes to this policy

If we change this policy, we will update the date at the top and post the new
version at https://azaj01.github.io/loopin-privacy/. If a change affects what leaves your phone,
we will tell you in the app before it takes effect.

## 14. Contact

Azaj Patel, independent developer, India
azajcodes@gmail.com
