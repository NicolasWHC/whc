# Developer notes

Build notes for turning the design into the WordPress site. The full SEO, AEO and schema spec is also in `design-source/SEO-Spec.dc.html`. Each page's source has `<!-- dev: … -->` comments next to the parts they apply to.

## Business details used on every page

- Address: 601 South Railway Street West, P.O. Box 1000, Warman, SK S0K 4S0 (always a Google Maps link)
- Phone 306-933-4950 · Toll-free 1-800-667-4990 · Fax 306-933-4628 (plain text, not a link) · info@warmanhc.com
- Hours: Winter (from Nov 1) Mon–Fri 8 am–6 pm, Sat 8 am–5 pm. Summer (from Apr 1) Mon–Fri 7 am–6 pm, Sat 8 am–5 pm. Closed Sundays and holidays. (To confirm: the live site header shows different winter hours.)
- Every phone number is a `tel:` link. Reply time everywhere: "within 1–2 business days".
- Privacy link (every form and consent line): `/wp-content/uploads/2021/01/Terms-of-Service-Warman-Home-Centre.pdf`

## Site-wide rules

- Header: hours bar + header in WHC Blue. Desktop nav shows above 1180px; below 1180px it switches to the phone header (call button + menu button). Below 900px other page layouts stack.
- Footer: WHC Blue with a yellow top border, 5 columns (address, contact, hours, Explore, Services & help), tagline "Dream. Build. Renovate."
- Sticky "Call an expert" button bottom-right after scrolling past the hero (round phone icon on phones). Careers uses a sticky Apply button instead.
- FAQs: two columns on desktop, one on phones, all closed by default. Build them as `<details>`/`<summary>` (as in the preview) so search engines and AI tools read every answer, and keep FAQPage JSON-LD matching the visible text.
- No sideways scrolling at any width (checked at 360, 390, 768, 1024, 1280 and 1440px).

## Schema (JSON-LD)

- Every page: BreadcrumbList matching the visible breadcrumb; FAQPage where there's an FAQ.
- Homepage + Contact: LocalBusiness / HardwareStore (with `faxNumber`, `openingHoursSpecification`, `foundingDate` 1984).
- Garage: Product with an Offer per size and package level (CAD). Price list as a real `<table>`.
- Farm Buildings: Product with an Offer per size and style (CAD).
- Ag, Commercial, Key Cutting, Delivery, Installation: a Service entry per service, `areaServed` (Saskatchewan; Alberta and Manitoba on request for ag). No Offer where there's no price.
- Builds & Packages: ItemList of the build pages.
- Clearance Centre: Product + Offer per tool with `availability`, pulled from the inventory feed.
- Careers: Organization. Apply Now: JobPosting on each job page, `hiringOrganization` = the company.
- Catalogue stock to schema: In stock → InStock, Low stock → LimitedAvailability, Special order → BackOrder.

## Forms

- Contact form recipients: every submission emails info@warmanhc.com, marketing@warmanhc.com and nicolasr@warmanhc.com, with the topic in the subject line. Use the same recipients for department "Ask what's in stock" forms, delivery requests, feedback and financing questions unless told otherwise (to confirm).
- Job applications go to careers@warmanhc.com (resume upload required, cover letter optional).
- Commercial quotes: confirm who receives them.
- Newsletter: double opt-in for CASL. Quote-form flyer opt-in is an unticked checkbox.

### URL parameters the quote page must read and pre-fill

| From | Link |
| --- | --- |
| Garage planner | `/garage-package-quote/?size=20x24&level=Complete%20package` (or `size=custom`) |
| Ag planner | `/request-a-quote/?type=Cattle%20shelter&size=30x60` |
| Farm Buildings | `/agricultural-building-quote/?type=Straight%20wall%20farm%20shop&size=40x64&help=…` |
| Deck | `/deck-package-quote/?material=Composite&railing=Glass&help=Materials%20only` |
| Commercial | `/request-a-quote/?type=Commercial%20build&use=Warehouse&help=Materials%20only` |
| Flooring | `/request-a-quote/?type=Flooring&product=&help=` |
| Fences | `/request-a-quote/?type=Fence&material=&use=&help=` |
| Sheds | `/request-a-quote/?type=Garden%20shed&style=&build=` |
| Roof trusses | `/request-a-quote/?type=Roof%20trusses&build=&plans=` |
| Home & cottage | `/request-a-quote/?type=Home%20or%20cottage%20build&build=&plans=&help=` |
| Installation | `/request-a-quote/?type=Installation&project=` |

## Tracking events

| Event | Where | Parameters |
| --- | --- | --- |
| Lead (contact) | Contact form | topic |
| Garage lead | Garage planner + quote | size, level |
| Ag lead | Ag planner | type, size |
| Farm building lead | Farm Buildings quote | style, size, help |
| Deck lead | Deck quote | material, railing, help |
| Commercial lead | Commercial quote | building type, build option |
| Fence / shed / truss / home-build / installation / flooring / paint leads | each page's quote form | the form's choices |
| quote_route | Builds & Packages quote router | build type |
| product_question | Department "Ask what's in stock" forms | page, category, need |
| delivery_request | Delivery form | need |
| financing_apply | every Financeit link | button location |
| financing_question | Financing question form | |
| careers_apply | every link to /careers/apply-now/ | button location |
| careers_apply_submit | Apply Now form | company, position |
| call / directions | `tel:` and Google Maps links | page |

## Content that should update itself

- Latest flyer (homepage + Flyers page): newest post in the flyers category (featured image, title, permalink).
- Flyers page promo slot: newest post in the Promos category.
- Clearance Centre: inventory feed with a clearance flag; hide sold-out items.
- In-stock catalogue and homepage preview: inventory feed (price, SKU, stock).
- Garage gallery: WordPress gallery/media category, lazy-loaded, real alt text, lightbox on click.

## Performance

- Preload each page's hero image (LCP) and serve responsive sizes.
- YouTube videos and the Google Map are click-to-load facades (no iframe until clicked).
- Financeit links open in a new tab with `rel="noopener"`.
