# ⚖️ Adv. Chintala Mallikarjuna Rao — Advocate Mobile Web App

A professional mobile web application for **Adv. Chintala Mallikarjuna Rao**, Advocate practicing at the District & High Court of Andhra Pradesh, Guntur.

---

## 👤 Advocate Profile

| Field | Details |
|---|---|
| **Name** | Adv. Chintala Mallikarjuna Rao |
| **Qualification** | BA. B.L |
| **Designation** | Advocate — District & High Court of Andhra Pradesh |
| **Experience** | 25+ Years |
| **Cases Won** | 3000+ |
| **Clients Served** | 5000+ |
| **Phone** | +91 92472 37361 |
| **Email** | mallicadvocate@gmail.com |
| **Office** | D. No. 454, Beside Ala Hospital, ICICI Bank Road, Amaravathi Road, 5th Line, Bharath Pet, Guntur — A.P. |
| **Hours** | Mon – Sat: 10:00 AM – 6:00 PM |

### 👩‍⚖️ Associate Advocate

| Field | Details |
|---|---|
| **Name** | Adv. B. Manjula |
| **Qualification** | BA. B.L |
| **Phone** | +91 90526 74002 |

---

## 🏛️ Courts Practicing

- District Court, Guntur
- High Court of Andhra Pradesh, Amaravati
- Family Court, Guntur
- Consumer Disputes Forum, Guntur
- Revenue & Civil Courts, Guntur District

---

## ⚖️ Practice Areas

Civil Law · Criminal Defense · Property Law · Family Law · Labour Law · Consumer Cases · Revenue Matters · High Court · Insurance Law

---

## 📱 App Features

### 🏠 Home Tab
- Advocate profile with qualifications, contact info, and office address
- Google Maps link for directions
- Stats: Years of Experience, Cases Won, Clients Served
- Associate Advocate card (Adv. B. Manjula) with Call & WhatsApp buttons
- Practice areas tags
- Courts practicing list
- Full contact section with direct Call, WhatsApp, and Email links

### 🤖 AI Consultant Tab
- Telugu-language AI legal assistant powered by **Claude AI (Anthropic)**
- Quick question buttons for common legal topics
- Chat interface with typing indicator
- Disclaimer: Provides general legal information, not formal legal advice

### ⚖️ Services Tab
Legal services listed with descriptions:
- Property & Real Estate Law
- Civil Litigation
- Criminal Defense
- Family Law
- Labour & Employment Law
- Consumer Cases
- Revenue & Land Records
- High Court Matters
- Insurance Claims

### 📅 Appointment Tab
- Online consultation booking form
- Fields: Name, Phone, Case Type, Preferred Date, Case Description
- Date picker (today onwards only)
- Confirmation message on successful submission

### 🖼️ Gallery Tab
- **Image upload** — drag & drop or file picker, supports multiple files
- **YouTube video** — paste URL to save video thumbnails
- **IndexedDB storage** — all media saved locally in browser (persistent)
- Lightbox viewer for full-screen image preview
- Delete option for images and videos
- 3-column responsive grid layout

---

## 🗂️ File Structure

```
advocate-app/
│
├── index.html                        ← Landing page (this file)
├── mallikarjuna_advocate_app-1.html  ← Main app (all features)
└── README.md                         ← Documentation
```

---

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| HTML5 / CSS3 | Single-file app, no build tools needed |
| JavaScript (Vanilla) | All interactivity |
| Google Fonts | Playfair Display, Cormorant Garamond, Rajdhani |
| IndexedDB | Local browser storage for gallery images & videos |
| Anthropic Claude API | AI Legal Consultant chat |
| YouTube oEmbed | Video thumbnail display |
| Google Maps | Office location link |

---

## 🎨 Design

- **Color theme:** Pink & Deep Rose (`#C2185B`, `#880E4F`, `#FCE4EC`)
- **Typography:** Playfair Display (headings) + Rajdhani (body)
- **Mobile-first:** Optimized for phone screens (max-width 600px)
- **Bottom navigation bar** with 5 tabs
- **Top tab bar** (scrollable) for secondary navigation
- Smooth fade-up animations on tab switch

---

## 🚀 How to Run

1. Download both files: `index.html` and `mallikarjuna_advocate_app-1.html`
2. Keep both files in the **same folder**
3. Open `index.html` in any browser — or directly open the app file
4. Works offline (Gallery & Appointment features work without internet)
5. AI Consultant requires an active internet connection

### Deploy on GitHub Pages
1. Upload both files to a GitHub repository
2. Go to **Settings → Pages → Source: main branch**
3. Your app will be live at `https://yourusername.github.io/repo-name/`

---

## ⚠️ Notes

- **Gallery data** is stored in the browser's IndexedDB — data stays on the device and is not synced to any server.
- **AI Consultant** uses the Anthropic Claude API. An API key must be configured in the app for the AI feature to work.
- The app does **not** require any backend server or database.
- **Appointment bookings** are client-side only (show a confirmation message). To receive bookings, connect a backend or form service like Formspree.

---

## 📞 Contact

For app support or modifications, contact the developer.

For legal consultations, contact:
**Adv. Chintala Mallikarjuna Rao**
📱 +91 92472 37361 | 💬 WhatsApp
✉️ mallicadvocate@gmail.com

---

*Built with ❤️ for legal professionals in Guntur, Andhra Pradesh.*
