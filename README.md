# app-legal · Seiten für den Google-Zustimmungsbildschirm

Drei statische Seiten (Start, Datenschutz, Nutzungsbedingungen) für die private Google-Cloud-App, mit der Home Assistant den Kalender liest. Ohne Klarnamen, ohne Adresse, ohne Mail. Kontakt läuft über das GitHub-Profil.

## Was du machst (ca. 20 min)

**0 · Git-Identität zuerst umstellen** (sonst landen Klarname und Gmail in einem öffentlichen Repo, siehe OpSec 19.12.)
```bash
git config --global user.name kantkatchme
git config --global user.email "337999134+kantkatchme@users.noreply.github.com"
```
Auf GitHub unter Settings → Emails „Keep my email addresses private“ und „Block command line pushes that expose my email“ einschalten.

**1 · Veröffentlichen** (GitHub Pages braucht im kostenlosen Plan ein öffentliches Repo)
```bash
cd ~/Projects/app-legal && git init -b main && git add . && git commit -m "Seiten für den Google-Zustimmungsbildschirm"
gh repo create kantkatchme/app-legal --public --source . --push
gh api -X POST repos/kantkatchme/app-legal/pages -f "source[branch]=main" -f "source[path]=/"
```
Nach 1–2 min erreichbar unter https://kantkatchme.github.io/app-legal/

**2 · Google Cloud Console** (Projekt der HA-Kalender-Anmeldung) → Google Auth Platform
- Branding: App-Name „Home Calendar Sync“, Startseite `https://kantkatchme.github.io/app-legal/`, Datenschutz `…/app-legal/privacy.html`, Nutzungsbedingungen `…/app-legal/terms.html`, autorisierte Domain `kantkatchme.github.io`
- Audience → „Publish app“ (Status „In production“). Die Meldung „Verifizierung nötig“ wegen des Kalender-Scopes darfst du ignorieren: Für dich allein reicht der Warnbildschirm „App nicht verifiziert“ → Erweitert → Weiter
- Google sagt, die Umstellung kann bis zu 5 Stunden dauern

**3 · Home Assistant einmal neu anmelden**: Einstellungen → Geräte & Dienste → Google Calendar → neu authentifizieren

**4 · Prüfen**: Am 28.12. (8 Tage später) ist kein Reauth nötig. Dann ist der wöchentliche Punkt „Google Kalender in HA neu anmelden“ endgültig weg.

## Falls es nicht reicht
Einzelne Berichte sagen, dass unverifizierte Apps trotz „In production“ weiter nach 7 Tagen ablaufen. Plan B ohne Google-Token: die geheime iCal-Adresse des Kalenders in der HA-Integration „Remote Calendar“ (nur lesen).
