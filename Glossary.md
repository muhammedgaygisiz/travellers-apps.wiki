# Information
This glossary has been initially generated using Claude. It still requires some review. 

# BiteTribe Glossar (Ubiquitous Language)
 
Dieses Glossar definiert die verbindliche, projektweite Sprache (Ubiquitous Language) für BiteTribe im Sinne von Domain-Driven Design. Neue Begriffe werden nur nach Absprache im Chat ergänzt.
 
## 🔴 Kernkonzepte (MVP-Kritisch)
 
| Begriff (EN) | Begriff (DE) | Definition | Kontext / Bounded Context |
|---|---|---|---|
| **Bite** | Bite / Bewertung | Eine Bewertung eines Gerichts mit Foto, Ort (Place), Preis, Tags und optionaler Beschreibung. Der Kern-Content der Plattform. | Bite-Management, Core Domain |
| **BiteTrail** | BiteTrail | Ein kuratiertes Paket von mehreren Bites (vom Owner zusammengestellt) zum Erkunden der Kultur. Kann kostenpflichtig verkauft oder kostenlos als Bucketlist verfügbar gemacht werden. | BiteTrail-Management, Marketplace |
| **Restaurant** | Restaurant | Ein Gastronomiebetrieb, der automatisch aus mehreren Bites am gleichen Ort erkannt und gruppiert wird. Der Betreiber kann sein Restaurant anfordern (via RestaurantClaim) um Informationen wie Öffnungszeiten, Adresse, Menü und Social Media Links selbst zu verwalten und zu aktualisieren. | Restaurant-Management |
| **Bucketlist** | Bucketlist / Wunschliste | Eine benutzerdefinierte Sammlung von Bites, die der User sammeln und später nachverfolgen kann. Kann aus einem BiteTrail erstellt oder manuell zusammengestellt werden. | Bucketlist-Management |
| **Review** | Review / Feedback | Nachgelagertes Textfeedback oder Kommentar zu einem Bite, nicht die Bite-Bewertung selbst. Reviews können Antworten auf andere Reviews haben (ReviewThread). | Content / Community |
 
## 🟡 Wichtige Konzepte (MVP-Vollständigkeit)
 
| Begriff (EN) | Begriff (DE) | Definition | Kontext / Bounded Context |
|---|---|---|---|
| **RestaurantCandidate** | Restaurant-Kandidat | Ein potenzielles Restaurant, das automatisch erkannt wird. **Workflow:** System erkennt 2+ Bites am gleichen Ort → `pending` Candidate erstellt → Moderator verifiziert zu `verified` ODER lehnt als `dismissed` ab → Bei Duplikaten: `merged`. | Restaurant-Governance, Moderation |
| **RestaurantClaim** | Restaurant-Anspruch / Restaurant-Verwaltungsantrag | Ein Antrag eines Betreibers (oder Users), die Verwaltung eines Restaurants zu übernehmen um Informationen wie Menü, Öffnungszeiten, Adresse selbst zu aktualisieren und zu verwalten. Status: `pending` (warten auf Review), `approved` (genehmigt), `rejected` (abgelehnt), `withdrawn` (zurückgezogen), `superseded` (durch anderen Antrag ersetzt). | Restaurant-Management, Business |
| **ReviewThread** | Review-Thread / Feedback-Diskussion | Eine Konversation unter einem Bite: der initiale Review (Root) + direkte Antwortworten. **Hinweis:** Design-Entscheidung zu Verschachtelungs-Tiefe steht aus (siehe offene Punkte). | Community, Content Management |
| **Like** | Like / Reaktion ⚠️ | Eine persistierte Reaktion (Emoji: 👍 thumbup, 🤤 drooling, 🤯 mindblown) eines Users auf einen Bite. **Hinweis:** Naming zur "Reaction/Reaktion" steht zur Überprüfung an (siehe offene Punkte). | Engagement / Interactions |
| **TriedOutBucketlistBite** | Probierte Bucketlist-Bite ⚠️ | Ein Bite aus einer Bucketlist, der vom User bereits probiert/besucht wurde, mit Datum der Vervollständigung. **Hinweis:** Naming ist zu technisch und wird überarbeitet (siehe offene Punkte). | Bucketlist-Tracking |
| **BiteTrailRating** | BiteTrail-Bewertung | Das Rating und Review-Feedback eines Users zu einem BiteTrail, den er gekauft oder kostenlos erhalten hat. | Feedback, Business Analytics |
| **NearbyRestaurant** | Nahegelegenes Restaurant | Ein Restaurant-Vorschlag basierend auf der geografischen Nähe zu bestehenden Bites. Wird bei der Bite-Erstellung als schnelle Auswahl angeboten. | Location Services, UI Suggestions |
| **WeeklyBites** | Wöchentliche Bites | Aggregation: Alle Bites eines Users innerhalb einer Kalender-Woche (Montag 00:00 – Sonntag 23:59:59, Europe/Zurich). Genutzt für Weekly Summary Notifications. | Analytics, Notifications |
 
## 🔵 Unterstützende Konzepte
 
| Begriff (EN) | Begriff (DE) | Definition | Kontext / Bounded Context |
|---|---|---|---|
| **Menu** | Speisekarte | Die digitale Speisekarte eines Restaurants, strukturiert in Kategorien (z.B. Vorspeisen, Hauptgänge, Desserts) mit Gerichten, Beschreibungen und Preisen. Gerichte können Varianten haben (z.B. Größen) und zusätzliche Optionen (z.B. Extras, Zutaten). | Restaurant-Management |
| **Settings** | Einstellungen / Benutzereinstellungen ⚠️ | Account-weite Konfigurationen: Sprache, Währung, Theme (hell/dunkel), Ortsgenehmigung, bevorzugte Währungen, Benachrichtigungsentfernung. **Hinweis:** Push-Notifications sind installation-spezifisch (separate `enabled` Flags pro Token). Definition und Vollständigkeit stehen zur Überprüfung an (siehe offene Punkte). | User Preferences |
| **GooglePlace** | Google Places Eintrag | Eine Ressource aus der Google Places API, genutzt bei der Restaurant-Suche und Auto-Completion während der Bite-Erstellung. | External Integration (Google Maps) |
| **Geopoint** | Geopoint / Geografische Position ⚠️ | Ein Punkt im Raum, definiert durch Breitengrad und Längengrad, zur Lokalisierung von Bites und Restaurants. **Hinweis:** Naming und fachliche Terminologie stehen zur Überprüfung an (siehe offene Punkte). | Geographic Data |
| **WeekRange** | Wochenbereich ⚠️ | Die zeitlichen Grenzen einer Kalender-Woche (Montag–Sonntag, Europe/Zurich Timezone). Wird für die Aggregation von WeeklyBites genutzt. **Hinweis:** Konfigurierbarkeit und Überschreibbarkeit stehen zur Überprüfung an (siehe offene Punkte). | Time Management |
 
<!-- Neue Einträge werden unterhalb dieser Zeile ergänzt, nach Absprache im Chat. -->
 
## 📝 Anmerkungen zur Domain Language
 
### Bite vs. Review
- **Bite:** Die Kernbewertung selbst – Foto + Ort + Preis + Tags + optionale Beschreibung.
- **Review:** Nachgelagertes Textfeedback zu einem Bite (ähnlich wie Reddit/HackerNews Comments).
- **ReviewThread:** Eine Diskussion unter einem Bite (Root-Review + Antwortworten).
### BiteTrail Geschäftslogik
- Ein BiteTrail ist eine kuratierte Sammlung von Bites eines Owners.
- Es kann kostenpflichtig verkauft werden (Business Model).
- Es kann kostenlos verfügbar gemacht werden durch die Funktion "Kostenlos erhalten" → speichert den BiteTrail als Bucketlist des Users.
### Restaurant & RestaurantClaim
- **Restaurant:** Wird automatisch aus mehreren Bites erkannt und gruppiert. 
- **RestaurantClaim:** Erlaubt Betreibern (oder Users), die Verwaltung zu übernehmen und Informationen selbst zu aktualisieren.
- **RestaurantCandidate:** Automatisch erkannter Vorschlag vor Verifizierung als echtes Restaurant.
### Like
- **Like:** Die persistierte Reaktion selbst (Emoji: 👍, 🤤, 🤯). ⚠️ **Umbenennung zu "Reaction/Reaktion" unter Überprüfung.**
### Bucket-Naming
- Die Typen verwenden `Bucketlist` (PascalCase) konsistent mit anderen Entitäten (Bite, Restaurant, BiteTrail).
- Variablen verwenden `bucketlistId` (camelCase) konsistent mit anderen Eigenschaften.
---
 
## ⚠️ Offene Punkte (siehe User Stories)
 
Die folgenden Einträge haben noch offene Design- oder Validierungs-Fragen:
 
1. **ReviewThread:** Tiefenstruktur (flach vs. hierarchisch)
2. **Like / LikeClick:** Umbenennung zu "Reaction/Reaktion"
3. **TriedOutBucketlistBite:** Naming überarbeiten (zu lang/technisch)
4. **Settings:** Definition und Vollständigkeit validieren, Push Notification Modell
5. **Geopoint:** Naming und fachliche Terminologie
6. **WeekRange:** Konfigurierbarkeit und Überschreibbarkeit
Details: siehe `claude/user-stories-glossar-offene-punkte.md`
 