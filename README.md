[WEB TOOL] RestedXP Guide Translator (All-in-One — 100% Online)
Direct link: https://xeri0n1030.github.io/rxp-translators/

No more .exe downloads or antivirus warnings: everything now runs directly in your browser, 100% client-side. Your guide files, BattleTag, and API key never go through any intermediary server.

The web app combines 2 methods in a single all-in-one interface (bilingual EN / FR) supporting 12 target languages:

⚡ Method 1: Built-in BattleTag Import (rxp_decrypter method) — Recommended
Integrates decryption and re-encoding of guides from [https://inariaa.github.io/rxp_decrypter/](https://inariaa.github.io/rxp_decrypter/) to generate an import string linked directly to your WoW account.

Instant generation with NO API key required: Currently pre-translated and hosted for English (enUS), French (frFR), German (deDE), and Spanish (esES). More languages are coming soon.

Other languages via Gemini: If you select a language that isn't pre-translated yet (IT, PT, NL, PL, RU, ZH, KO, JA), the page automatically falls back to the base English guide.txt and translates it using your Gemini API key.

How to use (10 seconds):

Open the Method 2: Built-in guide (BattleTag Import) tab.

Pick your Target language (if the banner turns green, no API key is needed).

Enter your BattleTag (Name#1234) and click Generate import.

Click Copy WoW import string and paste it in-game into RestedXP (Import → Ctrl+V).

📄 Method 2: Local Plain Guides (.lua / .txt — RXPReloaded Vanilla)
Translates your unencrypted guide files (such as forever.lua from the RXPReloaded Vanilla companion folder) in a single pass.

Gemini model selector: Switch freely between gemini-3.5-flash-lite and gemini-3.1-flash-lite depending on your quota.

Estimated time: Around 30 minutes for a full file like forever.lua.

How to use:

Open the Method 1: Local plain guide tab.

Select your file (forever.lua or .txt).

Pick your Target language, Gemini model, and paste your Gemini API Key (free from Google AI Studio via the built-in button).

Start the translation and download your translated file when done.

✨ Key Features
Full RestedXP / WoW syntax preservation: All technical tags (|cRXP_..., |r, |T...|t, ::ID, << conditions) remain intact while quest, NPC, item, and zone names are translated using official WoW Classic terminology.

Persistent per-language cache (IndexedDB): Progress is automatically saved in your browser after every batch. If you stop or hit a rate limit, you can resume right where you left off.

Cache management: Import / Export / Clear cache (.json) buttons to back up or share your translations.

Quality of life: Optional browser storage for your API key, BattleTag, and selected Gemini model, customizable batch size & delay, and automatic warning if an encrypted file is loaded in the plain-guide tab.
