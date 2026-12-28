# Kottarathil Ayurvedic: "Imagine this is you"

Full website concept for Kottarathil Ayurvedic Retreat Centre, Kattanam, Alappuzha, Kerala, by Ebenora Creations.

The home page opens on a 3D figure: visitors touch it where it hurts, and a card opens with how that problem is treated, the doctor and a WhatsApp booking button. Below it: trust numbers, About, postnatal care (7, 14 and 21-day programmes), a Panchakarma showcase, treatments, doctors, the retreat, videos, contact and map. Each body area has its own treatment page, and there are separate Doctors and Retreat pages (hash links such as `#/care/lower`, `#/doctors`, `#/retreat`).

- Video slots: put a file path in `data-video` (and a still frame in `data-poster`) on the three `.reel` slots. Videos load only when the slot nears the screen.
- The "View more on Instagram" button has no address yet.

- Open `index.html` through a local web server (for example `python3 -m http.server`), not straight from the file system, because the 3D files load as modules.
- 3D figures and idle animations: Microsoft Rocketbox avatar library, MIT licence (`3d/ROCKETBOX-LICENSE.md`).
- Treatment text comes from the clinic's own website and posters; experience figures as given by the clinic.
- Credits for every image are in `CREDITS.txt`.
