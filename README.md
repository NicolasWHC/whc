# Warman Home Centre website redesign

New design for every page of [warmanhomecentre.com](https://www.warmanhomecentre.com/), made on the Claude design canvas (Dec 2026). This repo is the hand-off for the web developer: a clickable HTML preview of every page, the editable design source, and the build notes.

**Start here:** open [`pages/index.html`](pages/index.html) in a browser and click through the site. Every internal link goes to the matching page in this folder.

## What's in this repo

| Folder | What it is |
| --- | --- |
| `pages/` | One plain HTML file per page, exported from the design canvas. Opens in any browser, no build step. Responsive from 360px phones to 1440px desktops. |
| `assets/` | The images the pages use (logo, Castle logo, Financeit logo, hero images, archive photos). |
| `design-source/` | The original design files (`*.dc.html` + `canvas.json`). These are the source of truth and only render inside the Claude design canvas. |
| `docs/` | Sitemap and redirects, developer notes (schema, tracking, forms), and the list of placeholders still to fill. |

## Pages

| Live URL | Preview | Design source | Page title (SEO) |
| --- | --- | --- | --- |
| `/` | [`pages/index.html`](pages/index.html) | `design-source/Main.dc.html` | Warman Home Centre homepage |
| `/about/` | [`pages/about.html`](pages/about.html) | `design-source/About.dc.html` | About Warman Home Centre | Building Supplies in Warman, SK Since 1984 |
| `/agriculture-builds-shelters/` | [`pages/agriculture-builds-shelters.html`](pages/agriculture-builds-shelters.html) | `design-source/AgBuildings.dc.html` | Cattle Shelters, Hay Shelters & Farm Buildings | Saskatchewan | Warman Home Centre |
| `/bath/` | [`pages/bath.html`](pages/bath.html) | `design-source/Bath.dc.html` | Bathroom Vanities, Faucets & Renovations Near Saskatoon | Warman Home Centre |
| `/building-materials/` | [`pages/building-materials.html`](pages/building-materials.html) | `design-source/BuildingMaterials.dc.html` | Building Materials Near Saskatoon | Lumber, Insulation, Drywall & Siding | Warman Home Centre |
| `/builds-packages/` | [`pages/builds-packages.html`](pages/builds-packages.html) | `design-source/BuildsPackages.dc.html` | Builds & Packages: Garages, Farm Buildings & Decks Near Saskatoon | Warman Home Centre |
| `/careers/` | [`pages/careers.html`](pages/careers.html) | `design-source/Careers.dc.html` | Careers at Warman Home Centre | Jobs in Warman, SK |
| `/careers/apply-now/` | [`pages/careers-apply-now.html`](pages/careers-apply-now.html) | `design-source/ApplyNow.dc.html` | Job Openings & Apply Online | Warman Home Centre LP Careers |
| `/clearance-centre/` | [`pages/clearance-centre.html`](pages/clearance-centre.html) | `design-source/ClearanceCentre.dc.html` | Clearance Centre | DEWALT Tools on Clearance | Warman Home Centre |
| `/commercial-builds/` | [`pages/commercial-builds.html`](pages/commercial-builds.html) | `design-source/Commercial.dc.html` | Commercial Post Frame Buildings Near Saskatoon | Warman Home Centre |
| `/contact/` | [`pages/contact.html`](pages/contact.html) | `design-source/Contact.dc.html` | Contact Warman Home Centre | Warman, SK | 306-933-4950 |
| `/curbside-pickup/` | [`pages/curbside-pickup.html`](pages/curbside-pickup.html) | `design-source/CurbsidePickup.dc.html` | Curbside Pickup in Warman | Warman Home Centre |
| `/customer-feedback/` | [`pages/customer-feedback.html`](pages/customer-feedback.html) | `design-source/CustomerFeedback.dc.html` | Customer Feedback | Warman Home Centre |
| `/decks/` | [`pages/decks.html`](pages/decks.html) | `design-source/Decks.dc.html` | Composite Decking & Deck Boards Near Saskatoon | Warman Home Centre |
| `/delivery/` | [`pages/delivery.html`](pages/delivery.html) | `design-source/Delivery.dc.html` | Building Material Delivery Near Saskatoon | Warman Home Centre |
| `/diy-departments-services/` | [`pages/diy-departments-services.html`](pages/diy-departments-services.html) | `design-source/Departments.dc.html` | Departments & Services | Warman Home Centre |
| `/electrical-lighting/` | [`pages/electrical-lighting.html`](pages/electrical-lighting.html) | `design-source/ElectricalLighting.dc.html` | Lighting & Electrical Supplies Near Saskatoon | Warman Home Centre |
| `/farm-buildings/` | [`pages/farm-buildings.html`](pages/farm-buildings.html) | `design-source/FarmBuildings.dc.html` | Farm Buildings & Pole Sheds Saskatchewan | Wood Post & Straight Wall | Warman Home Centre |
| `/fences/` | [`pages/fences.html`](pages/fences.html) | `design-source/Fences.dc.html` | Fencing Near Saskatoon: Wood, Vinyl & Chain Link | Warman Home Centre |
| `/financing/` | [`pages/financing.html`](pages/financing.html) | `design-source/Financing.dc.html` | Financing: Fair & Flexible Payment Plans | Warman Home Centre |
| `/flooring/` | [`pages/flooring.html`](pages/flooring.html) | `design-source/Flooring.dc.html` | Laminate & Vinyl Flooring Near Saskatoon | Warman Home Centre |
| `/flyers-promos/` | [`pages/flyers-promos.html`](pages/flyers-promos.html) | `design-source/FlyersPromos.dc.html` | Flyers & Promos | Monthly Flyer & Deals | Warman Home Centre |
| `/garage-packages/` | [`pages/garage-packages.html`](pages/garage-packages.html) | `design-source/Garage.dc.html` | Garage Building Packages Saskatoon | Warman Home Centre |
| `/garden-sheds/` | [`pages/garden-sheds.html`](pages/garden-sheds.html) | `design-source/GardenSheds.dc.html` | Garden Sheds Saskatoon | Gable, Barn & Custom Sheds | Warman Home Centre |
| `/hardware-fasteners/` | [`pages/hardware-fasteners.html`](pages/hardware-fasteners.html) | `design-source/HardwareFasteners.dc.html` | Hardware & Fasteners Near Saskatoon | Nails, Screws, Bolts & Hinges | Warman Home Centre |
| `/home-cottage-builds/` | [`pages/home-cottage-builds.html`](pages/home-cottage-builds.html) | `design-source/HomeCottage.dc.html` | Home & Cottage Building Packages Near Saskatoon | Warman Home Centre |
| `/installation/` | [`pages/installation.html`](pages/installation.html) | `design-source/Installation.dc.html` | Professional Installation Near Saskatoon | Interior & Exterior | Warman Home Centre |
| `/key-cutting-rekeying/` | [`pages/key-cutting-rekeying.html`](pages/key-cutting-rekeying.html) | `design-source/KeyCutting.dc.html` | Key Cutting & Rekeying Near Saskatoon | Warman Home Centre |
| `/kitchen/` | [`pages/kitchen.html`](pages/kitchen.html) | `design-source/Kitchen.dc.html` | Kitchen Cabinets, Sinks & Renovations Near Saskatoon | Warman Home Centre |
| `/moulding-trim-interior-finishes/` | [`pages/moulding-trim-interior-finishes.html`](pages/moulding-trim-interior-finishes.html) | `design-source/MouldingTrim.dc.html` | Moulding, Trim & Interior Doors Near Saskatoon | Metrie | Warman Home Centre |
| `/outdoor-lawn-garden/` | [`pages/outdoor-lawn-garden.html`](pages/outdoor-lawn-garden.html) | `design-source/OutdoorLawnGarden.dc.html` | Outdoor, Lawn & Garden Supplies Near Saskatoon | Pavers, Decking & BBQs | Warman Home Centre |
| `/paint-mixing-colour-matching/` | [`pages/paint-mixing-colour-matching.html`](pages/paint-mixing-colour-matching.html) | `design-source/Paint.dc.html` | Painting Supplies Saskatoon | Benjamin Moore, Dulux Interior & Exterior Paints |
| `/plumbing-heating/` | [`pages/plumbing-heating.html`](pages/plumbing-heating.html) | `design-source/PlumbingHeating.dc.html` | Plumbing, Heating & Cooling Supplies Near Saskatoon | Warman Home Centre |
| `/request-a-quote/` | [`pages/request-a-quote.html`](pages/request-a-quote.html) | `design-source/RequestQuote.dc.html` | Request a Free Quote | Garages, Farm Buildings, Decks & More | Warman Home Centre |
| `/roof-trusses/` | [`pages/roof-trusses.html`](pages/roof-trusses.html) | `design-source/RoofTrusses.dc.html` | Roof Trusses Near Saskatoon | Engineer-Stamped Trusses | Warman Home Centre |
| `/storage-organization-cleaning/` | [`pages/storage-organization-cleaning.html`](pages/storage-organization-cleaning.html) | `design-source/StorageCleaning.dc.html` | Storage, Organization & Cleaning Supplies Near Saskatoon | Warman Home Centre |
| `/tools/` | [`pages/tools.html`](pages/tools.html) | `design-source/Tools.dc.html` | Power Tools & Hand Tools Near Saskatoon | Warman Home Centre |
| `/warman-home-centre-policies/` | [`pages/warman-home-centre-policies.html`](pages/warman-home-centre-policies.html) | `design-source/Policies.dc.html` | Store Policies: Returns, Special Orders & Delivery | Warman Home Centre |
| `/windows-doors/` | [`pages/windows-doors.html`](pages/windows-doors.html) | `design-source/WindowsDoors.dc.html` | Windows & Doors Near Saskatoon | All Weather Windows, Kohltech & Metrie | Warman Home Centre |

The SEO spec artboard (`design-source/SEO-Spec.dc.html`) and the old Garage & Ag planner (`design-source/Planner.dc.html`) are design references, not pages.

## About the HTML preview

- Layout, styles, images, links and the phone menu work as designed. FAQs are `<details>` elements, so every answer is in the HTML.
- Everything else that changes on click (quote-form steps, filters, tabs, price planners, galleries, thank-you messages) shows its **starting state only**. The design source has the full behaviour in each page's `<script type="text/x-dc">` block (`renderVals()`), which is the spec for rebuilding it in WordPress.
- Forms don't submit anywhere. Recipients, lead events and URL parameters are in [`docs/developer-notes.md`](docs/developer-notes.md).
- Text in [SQUARE BRACKETS] is a placeholder. Nothing was made up: prices come from the live site, and every missing photo, number, review or detail is listed in [`docs/placeholders.md`](docs/placeholders.md).
- Fonts load from Google Fonts. Headlines use Alfa Slab One as a stand-in for Chunk Five.

## Brand

WHC Blue `#005BAA`, WHC Yellow `#FFDD00`, black and white. Headlines in Chunk Five (stand-in: Alfa Slab One), body in Poppins. Diagonal edges and house shapes as motifs. Canadian spelling.
