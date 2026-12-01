# PVF Scan for art spaces

One-page presentation: artworks (flat and objects), studios over time and exhibition halls, shown on four real
scans from the PVF Scan service. Live at https://andrewandreevich.github.io/pvf-scan-art/

- `index.html` - the whole page (styles and script inside).
- `img/` - pictures made from the scans' own results (flat image, covers, preview renders).
- "Open the live scan" loads the scan service's viewer in place through a view-only link of the place
  (`https://scan.pvf.asia/#/s/<link>`). The links are switched on in the service, Share -> Anyone with the link;
  switching one off there makes its button show "This link does not work".

Numbers on the page (photos, processing time, points, recognised objects) are read from the service for these
places: Someart2, Lion, TSSR Creative Lab Room 2, TSSR Creative Lab Room 1. Processing prices are the ones from the
LOCO Arts proposal (`data/tiers.js` there: scan.night / instant / handling).
