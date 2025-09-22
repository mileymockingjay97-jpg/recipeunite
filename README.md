// RecipeUnite — Ready for One-Click Deployment (Vercel / Railway)

/* Dies ist das aktualisierte Repository-Blueprint für Anfänger, die keine Programmierkenntnisse haben und eine kostenlose Open-Source-App wollen.

Hauptmerkmale:

Next.js + Tailwind Frontend

Postgres-Datenbank via Railway / Vercel Add-on (kostenloses Free Tier)

NextAuth E-Mail/Passwort Authentifizierung

Rezepte speichern, Ordner & Tags verwalten

Web-Importer: Zutaten automatisch übernehmen

Instagram-Importer: Caption + gepinnter Kommentar automatisch extrahieren

MIT Open Source Lizenz


Zusatz für Anfänger:

"Deploy to Vercel" Button im README

Alternativ "Deploy to Railway" Button

Keine lokale Installation erforderlich; klick auf Button → App läuft online


----- README Vorschlag mit Deploy-Knopf -----

RecipeUnite

Klicke auf einen der Buttons, um die App kostenlos online zu starten:





Anleitung:

1. Klicke auf den gewünschten Deploy-Button


2. Melde dich mit GitHub oder Google an (kostenlos)


3. Die App wird automatisch online erstellt und gestartet


4. Du kannst sofort Rezepte speichern, Ordner und Tags erstellen, Rezepte von Webseiten oder Instagram importieren




---

Datenbank:

Automatisch über die gewählte Plattform erstellt

Free Tier reicht für private Nutzung


Support:

Open Source, MIT Lizenz

Issues/PRs im GitHub Repo möglich


*/

export default function RecipeUniteDeployPreview(){ return ( <div className="p-6 max-w-3xl mx-auto font-sans"> <h1 className="text-3xl font-bold">RecipeUnite — One-Click Deployment</h1> <p className="mt-4">Du kannst die App kostenlos und ohne Programmierkenntnisse online starten.</p> <ul className="mt-4 list-disc pl-6"> <li>Next.js + Tailwind Frontend</li> <li>Postgres Datenbank über Vercel oder Railway (kostenlos)</li> <li>NextAuth Anmeldung (E-Mail + Passwort)</li> <li>Rezepte speichern, Ordner & Tags verwalten</li> <li>Web- und Instagram-Importer (Zutaten automatisch)</li> </ul> <p className="mt-4 font-semibold">Einfach auf einen Deploy-Button klicken:</p> <div className="mt-2 flex gap-4"> <a href="https://vercel.com/new/project?repository=https://github.com/deinusername/recipeunite" className="p-2 bg-blue-600 text-white rounded">Deploy to Vercel</a> <a href="https://railway.app/new/template?template=https://github.com/deinusername/recipeunite" className="p-2 bg-green-600 text-white rounded">Deploy to Railway</a> </div> </div> ) }
