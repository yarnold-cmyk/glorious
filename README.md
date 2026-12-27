GLORIOUS — International Battle Tournament
10.1.2 ROSTER-WIDE LOW KICK HOTFIX — PRIVATE RELEASE CANDIDATE 59
Created and directed by Matthew Yarnold / The Final Minutes

PRIVATE PLAYTEST — NOT APPROVED FOR PUBLIC RELEASE.
30 fighters, 41 playable arenas, 28 animated arena videos, 403 audio cues.
All five selectable costumes and clean ARMOUR portraits retained.
All approved active sprite frames, music, voices and arena videos are byte-identical to RC56.
Superseded artwork in the release package has been removed; the RC56 archive remains intact.
New desktop arena thumbs, bounded match loading, prewarmed alternate costume frames and a bounded text measurement cache.
The distinct OGUN ultimate effect now correctly loads in the offline edition.
The automated desktop-web, mobile viewport and offline-desktop fixtures passed.
Real iPhone/iPad, Safari/Chrome, controller, listening and FPS/thermal testing remain outstanding.

WEB: publish the complete web folder to a test HTTP(S) location; do not open index.html from Files.
On a phone, tap Play and rotate to landscape; touch controls and USB gamepads are supported.
Do not overwrite a public GitHub Pages release until signoff. Back up the existing repository and game records.
DESKTOP: extract the entire desktop package. Keep Assets and Source alongside GLORIOUS.html.
Open GLORIOUS.html in a modern browser. No installer or external music files required.
PLAYER GUIDE includes illustrations from prior editions marked as such.

See OPTIMISATION-REPORT.json for RC57 optimisation results.
See OGUN-HOTFIX-REPORT.json for RC58: corrected low kick, complete armour victory staff, slightly reduced in-game height. All media and assets unchanged.
See LOW-KICK-HOTFIX-REPORT.json for the roster-wide correction. The update retains the OGUN staff fix and height adjustment.
SHA256SUMS.txt validates the full installed edition, not just the overlay.
INSTALL PATCH: Back up your 10.1 or 10.1.1 edition and merge the contents of this ZIP at the root of the existing edition folder, replacing files when prompted. Do not delete Assets or other existing files. Do not use with earlier releases. For the web version, commit all patch files; wait for the GitHub Pages deployment and reload the game. The shell cache version is updated automatically.
