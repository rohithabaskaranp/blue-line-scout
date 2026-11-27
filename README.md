# Blue Line Scout

A trout map for Virginia that stacks everything on one screen:

- Virginia DWR Cold Water Stream Survey (wild trout streams, colored by class, with brook, brown and rainbow presence)
- DWR stocked trout streams and lakes (delayed harvest, special regs, put and take, youth, stocking schedule links)
- Public and conserved land (national forest, WMAs, parks, easements)
- Property lines from VGIN statewide parcels (the same county records Nelson County GIS uses). Tap a parcel at zoom 15+.
- DWR boat and bank access sites
- Waterfalls from OpenStreetMap, plus an import for the World Waterfall Database's Google Earth file
- Live USGS water temperature and flow

**Scout** ranks every trout reach in view by wild class, species, how much of it is on public land, nearby falls, access, regs and water temp.
**Log** keeps pins of what you caught. Export the file and your partner imports it, so you both have the same log.

All data loads live from the agencies, so there's nothing to update.

## Put it on GitHub Pages

1. Make a new public repo on github.com, e.g. `blue-line-scout`.
2. Click **Add file → Upload files**, drag in `index.html` and this README, then commit.
3. Go to **Settings → Pages**. Under "Build and deployment" pick **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. In a minute or two the site will be at `https://YOUR-USERNAME.github.io/blue-line-scout/`.

## Adding the World Waterfall Database falls

Download their Virginia export from
https://www.worldwaterfalldatabase.com/api/United%20States/Virginia/getKML
then on the site open Layers and choose that file. It's saved in your browser.

Not an official map. Many DWR listed streams cross private land, so check the parcel layer and posted signs.
