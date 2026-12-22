STARZONE v16 - SHARED ONLINE LEADERBOARD

This is a Netlify project, not a single HTML file. The leaderboard needs the Netlify Function and Netlify Blobs backend.

Deploy the FULL project using a Netlify Git repository deployment (recommended), or another Netlify deployment method that builds and deploys Functions. A static HTML-only upload will NOT work.

Steps (no coding):
1. Extract this ZIP.
2. Create a GitHub repository and upload the extracted files, preserving the netlify/functions directory.
3. In Netlify choose Add new project > Import an existing project > GitHub and select the repository.
4. Deploy. Netlify installs the package dependency and deploys the function.
5. Open your site on two devices and check LEADERBOARD. Scores are shared across devices on the same Netlify site.

Notes: Existing browser-local scores are not automatically transferred. Scores are submitted from the client, so determined players could submit fabricated scores; an anti-cheat service would be needed for a competitive public leaderboard. The backend retains submitted entries, showing the ten highest; very high traffic needs a more scalable database.
