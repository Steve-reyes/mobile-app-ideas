# DocuSeal Offline Mobile — Analysis & Build Plan

> **Date:** 2026-05-07
> **Source:** Inspired by docuseal.com — offline mobile version
> **Status:** New product concept → MVP build scope

---

## 1. What It Is

A mobile app (iOS + Android) for signing PDFs completely offline. No accounts, no backend, no cloud, no internet required.

**Tagline:** *"Sign PDFs on your phone. Zero setup. Zero internet."*

### Key User Flow
1. **Import PDF** — From files, email attachment, camera scan, or clipboard
2. **Add signature fields** — Finger-draw signature, typed signature, or upload signature image
3. **Add additional fields** — Date, text, checkbox, initials
4. **Sign & export** — Generate signed PDF with embedded signature image + watermark
5. **Share** — Share via email, AirDrop, messaging, or save to files

### Target Audience
- Field workers (delivery drivers, inspectors, contractors)
- Small business owners signing contracts on the go
- Anyone who hates printing/scanning/faxing
- People with spotty internet

---

## 2. What Makes It Hard

| Component | Difficulty | Why |
|---|---|---|
| PDF rendering on mobile | 🟡 Medium | PDF.js works but performance varies on mobile — need native PDF renderer |
| PDF field stamping | 🟡 Medium | Drawing fields onto PDF at correct coordinates, maintaining aspect ratio |
| Finger signature capture | 🟢 Easy | Built-in touch drawing — Canvas API |
| Camera PDF scan | 🟡 Medium | Document scanner with edge detection, perspective correction |
| Offline-first | 🟢 Easy | No backend = no offline sync complexity |
| Export signed PDF | 🟡 Medium | Embedding images into PDF while keeping the original structure intact |
| Signature as image stamp | 🟢 Easy | Overlay transparent PNG at specified coordinates |
| Audit trail (local) | 🟢 Easy | Local SQLite log of who signed what when |
| **Legally binding signature** | 🔴 Hard | Without PKI / digital certificate, it's just an image — no legal weight unlike DocuSeal web |
| **Multi-signer workflow** | 🟡 Medium | Passing a document between signers offline is friction — QR code / AirDrop / file share |

### The Moats
- **None really** — This is a relatively simple app concept. The moat would be execution quality (smooth PDF rendering, nice UX, fast) and App Store ratings
- **DocuSeal's moat (legal compliance)** doesn't apply here — offline mobile can't do PKI signatures, so it's a convenience tool, not a legal one

---

## 3. MVP That CAN Be Built

### MVP Features
1. PDF import (from Files app, share sheet, camera scan)
2. PDF viewer with pagination
3. Draw signature capture (finger on screen, save signature)
4. Place signature onto document (tap position, resize, move)
5. Add text fields (single-line, date, initials)
6. Add checkbox fields
7. Export signed PDF with signature overlay
8. Share via system share sheet
9. Saved signatures (reuse across documents)
10. Dark mode

### What We DON'T Build (MVP)
- Multi-signer workflow (pass document between people)
- Digital certificate / PKI signatures
- Cloud backup / sync
- API
- Templates
- Audit trail with cryptographic proof
- OCR / auto-field detection
- Web version

---

## 4. Complete Project Infra Design

### Architecture Overview
```
┌──────────────────────────────────────────────────┐
│              Mobile App (Flutter)                 │
│                                                    │
│   ┌─────────────┐  ┌─────────────┐                │
│   │  Import PDF  │  │   Sign UI   │                │
│   │  (Files,     │  │  - View PDF │                │
│   │   Camera,    │  │  - Draw sig │                │
│   │   Share)     │  │  - Place    │                │
│   └─────────────┘  │    fields   │                │
│                     └─────────────┘                │
│                                                    │
│   ┌─────────────┐  ┌─────────────┐                │
│   │   Export    │  │   Storage   │                │
│   │  - Signed   │  │  - Local DB │                │
│   │  PDF        │  │  - Files    │                │
│   │  - Share    │  │  - Saved    │                │
│   └─────────────┘  │  signatures │                │
│                     └─────────────┘                │
└──────────────────────────────────────────────────┘
              │                          │
              ▼                          ▼
     ┌─────────────┐            ┌─────────────┐
     │ PDF Engine   │            │ Local SQLite │
     │ (pdf-lib +   │            │ (documents,  │
     │  PDF.js)     │            │  signatures) │
     └─────────────┘            └─────────────┘
```

### Platform Decision

| Factor | Flutter | React Native | Swift + Kotlin |
|---|---|---|---|
| PDF rendering | Good (syncfusion free) | Good (react-native-pdf) | Excellent (native) |
| Signature capture | ✅ Easy | ✅ Easy | ✅ Easy |
| Camera/scan | ✅ Good | ✅ Good | ✅ Excellent |
| File system access | ✅ Good | ✅ Good | ✅ Native |
| Code reuse | 95% | 90% | 0% (two codebases) |
| App size | ~30MB base | ~15MB base | ~10MB each |
| Dev speed | Fastest | Fast | 2x |

**Verdict:** Flutter. Simple app, no native features needed beyond PDF + camera + file system. Ship both platforms fast.

### Directory Structure
```
docuseal-mobile/
├── lib/
│   ├── main.dart
│   ├── app/
│   │   ├── app.dart              # MaterialApp, theme, routing
│   │   ├── routes.dart
│   │   └── theme.dart
│   ├── models/
│   │   ├── document.dart         # Document model
│   │   ├── signature.dart        # Saved signature
│   │   └── field.dart            # Field placement model
│   ├── screens/
│   │   ├── home/
│   │   │   └── home_screen.dart  # Document list
│   │   ├── import/
│   │   │   ├── import_screen.dart
│   │   │   └── camera_scanner.dart
│   │   ├── editor/
│   │   │   ├── editor_screen.dart     # Main signing UI
│   │   │   ├── pdf_viewer_widget.dart # PDF page renderer
│   │   │   ├── field_placement.dart   # Drag/resize fields
│   │   │   └── field_toolbar.dart     # Field type selector
│   │   ├── signature/
│   │   │   ├── draw_signature.dart    # Finger capture canvas
│   │   │   └── saved_signatures.dart  # Signature management
│   │   └── export/
│   │       └── export_screen.dart
│   ├── services/
│   │   ├── pdf_service.dart       # Load, render, stamp PDFs
│   │   ├── database_service.dart  # SQLite via drift
│   │   ├── export_service.dart    # Generate signed PDF
│   │   └── scanner_service.dart   # Camera doc scanner
│   ├── providers/
│   │   ├── document_provider.dart
│   │   └── signature_provider.dart
│   └── widgets/
│       ├── pdf_page.dart          # Single page thumbnail
│       ├── field_overlay.dart     # Field on PDF canvas
│       └── signature_stamp.dart   # Signature appearance
├── assets/
│   ├── fonts/
│   └── images/
├── test/
├── pubspec.yaml
├── ios/
├── android/
└── README.md
```

### Database Schema (SQLite — Local Only)

```sql
-- Documents (imported + signed)
CREATE TABLE documents (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    original_path TEXT NOT NULL,       -- path to original PDF
    signed_path TEXT,                   -- path to signed PDF (if exported)
    page_count INTEGER DEFAULT 0,
    status TEXT DEFAULT 'draft',        -- draft, signed, exported
    created_at TEXT,
    updated_at TEXT
);

-- Fields placed on each document
CREATE TABLE fields (
    id TEXT PRIMARY KEY,
    document_id TEXT REFERENCES documents(id) ON DELETE CASCADE,
    page_number INTEGER NOT NULL,
    field_type TEXT NOT NULL,           -- signature, text, date, checkbox, initials
    x REAL NOT NULL,                    -- position (0.0 - 1.0 based)
    y REAL NOT NULL,
    width REAL NOT NULL,
    height REAL NOT NULL,
    value TEXT,                          -- filled value (text typed, signature id)
    font_size REAL DEFAULT 14,
    is_required INTEGER DEFAULT 0,
    created_at TEXT
);

-- Saved signatures (reusable)
CREATE TABLE saved_signatures (
    id TEXT PRIMARY KEY,
    name TEXT,
    image_path TEXT NOT NULL,            -- path to PNG signature image
    created_at TEXT
);

-- Signed documents log
CREATE TABLE signed_log (
    id TEXT PRIMARY KEY,
    document_id TEXT REFERENCES documents(id),
    field_count INTEGER,
    signature_count INTEGER,
    exported_at TEXT
);
```

### UI/UX Key Screens

| Screen | Description | Key Elements |
|---|---|---|
| Home | Document list | Import FAB, list of docs with status, search |
| Import | Choose source | Files, Camera Scan, Share Sheet picker |
| Camera Scan | Document scanner | Auto edge detection, crop, perspective fix, flash |
| Editor (main) | PDF view + field tools | Page swiper, toolbar (sig/text/date/check), zoom, undo |
| Draw Signature | Finger signature pad | Canvas, clear, save, use, colored pens |
| Field Properties | Edit field details | Type, required toggle, font size, color |
| Export Preview | Review before export | Preview signed PDF, add password (opt.), export |
| Share Sheet | Send signed doc | System share (email, AirDrop, messaging, files) |
| Settings | App preferences | Dark mode, default font, watermark toggle, about |

### Third-Party Integrations (None Required)

| Library | Purpose | License |
|---|---|---|
| pdf-lib (Dart) | PDF reading, stamping | MIT |
| Syncfusion PDF Viewer | PDF rendering (free community license) | Commercial (free for <$1M revenue) |
| `camera` + `mlkit` | Document scanning | Free |
| drift (SQLite) | Local database | MIT |
| path_provider | File paths | MIT |
| share_plus | System share sheet | MIT |
| flutter_svg | Signature rendering | MIT |

### Monetization

| Model | Price | Rationale |
|---|---|---|
| One-time purchase | $4.99 | Simple, no subscriptions |
| Free with watermark | $0 | Watermark on export, upgrade to remove |
| Free trial (3 signed docs) | $0 | Then pay to unlock unlimited |

**Recommended:** One-time $4.99. Almost every PDF signing app on mobile charges subscription ($10-15/mo). Undercut them hard.

### Tech Stack Summary

| Layer | Choice | Reason |
|---|---|---|
| Framework | Flutter | Ship iOS + Android from one codebase |
| PDF Rendering | Syncfusion PDF Viewer | Free community license, best Flutter PDF performance |
| PDF Stamping | pdf-lib (Dart port) | Pure Dart, no native bridge needed, MIT license |
| Local DB | drift | Type-safe SQLite, migrations, reactive queries |
| State Management | Riverpod | Simple, testable |
| Signature Capture | Custom Canvas | Built-in Flutter CustomPainter |
| Camera Scan | camera + google_mlkit_document_scanner | On-device, no API calls |
| File Access | file_picker + share_plus | Import/export system files |
| CI/CD | Codemagic | Flutter-specific, test + build + deploy |

### Estimated MVP Build Time

| Phase | Time | Deliverable |
|---|---|---|
| Flutter scaffold + theme | 1 day | Navigation, theme, routing |
| PDF import + file picker | 2 days | Import from files, share sheet handler |
| PDF viewer + pagination | 3 days | View PDF, swipe pages, zoom |
| Signature pad | 2 days | Draw signature, save, manage saved sigs |
| Field placement UI | 5 days | Tap to place, drag, resize, delete |
| Text/date/checkbox fields | 2 days | Input text, date picker, toggle |
| PDF stamping engine | 5 days | Overlay fields onto PDF, output signed doc |
| Export + share | 2 days | System share sheet, save to files |
| Camera scanner | 3 days | Document edge detection, crop, import |
| Document list (home) | 2 days | List with status, delete, rename |
| Settings + polish | 2 days | Dark mode, watermark toggle, about |
| Testing + bug fixes | 4 days | Edge cases, PDF compatibility, crash fixes |
| App store prep | 2 days | Screenshots, ASO, privacy policy |
| **Total** | **~35 days** | **Working MVP** |

### Cost Estimates

| Item | One-Time | Monthly |
|---|---|---|
| Apple Developer Account | $99/yr | $8.25 |
| Google Play Account | $25 | - |
| Syncfusion License (free) | $0 | $0 |
| Flutter dev (self) | $0 | $0 |
| App design (Figma self) | $0 | $0 |
| **Total** | **$124/yr** | **$8.25/mo** |

### App Store Submission Checklist

- [ ] Apple Developer Program ($99/yr) — https://developer.apple.com
- [ ] Google Play one-time $25 fee
- [ ] App icon (1024×1024 + adaptive Android)
- [ ] Screenshots: 6.7", 6.5", 5.5" (iOS) + 8+ sizes (Android)
- [ ] App description + ASO keywords: "pdf signer, signature, esign, sign documents, pdf editor"
- [ ] Privacy policy (even offline — Apple requires it for all apps)
- [ ] TestFlight internal + external testers
- [ ] iOS 16+ minimum, Android 12+ minimum
- [ ] Test on: iPhone SE, iPhone 16 Pro, Pixel 7, Galaxy S24
- [ ] Offline mode confirmed (airplane mode — all features work)
- [ ] Large PDF tested (100+ pages, 50MB+)
- [ ] Review guidelines: 5.1.1 (no data collection), 2.3.7 (accurate metadata)

### Launch & Marketing Strategy

- **Product Hunt** — "Open source DocuSeal, but offline and on your phone"
- **Reddit** — r/selfhosted (cross-reference web DocuSeal), r/FlutterDev, r/SideProject
- **Indie Hackers** — Build in public thread
- **App Store optimization** — Target keywords: "sign documents", "pdf signature", "electronic signature"
- **Pricing** — $4.99 one-time. Most mobile PDF signers charge $10-15/mo (Adobe Fill & Sign, DocuSign mobile). Undercut massively
- **Free tier** — 3 signed documents free, then pay $4.99 unlimited

### Future Phases

**Phase 2 — Polish & Power Features**
- Multi-signer workflow (export partially signed PDF, next person imports)
- PDF form field auto-detection (detect existing form fields in PDF)
- Undo/redo in editor
- Custom fonts and colors for text fields
- iCloud / Google Drive backup (optional)

**Phase 3 — Premium Features**
- Password-protect signed PDFs
- Batch sign (same signature on multiple pages/documents)
- PDF merge (sign multiple documents into one)
- QR code signature verification (generate QR, scan to verify authenticity)
- Custom watermark removal (for paid version)

**Phase 4 — Enterprise**
- MDM integration for enterprise deployment
- Audit trail export with timestamps
- Custom branding for enterprise (replace watermark with company logo)

---

*This doc serves as the source of truth for the DocuSeal Offline Mobile project.*
*Last updated: 2026-05-07*
