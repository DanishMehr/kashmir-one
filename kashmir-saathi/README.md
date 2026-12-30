# Kashmir Saathi

A mobile-responsive destination and local-stay discovery guide for Jammu and Kashmir.

## Live pages

- Homepage and destination directory: https://danishmehr.github.io/kashmir-one/kashmir-saathi/
- Accommodation and dining directory: https://danishmehr.github.io/kashmir-one/kashmir-saathi/stays-dining.html

## Current features

- Destination directory covering Kashmir and Jammu, with search and region filters.
- Interactive MapLibre globe with Esri World Imagery tiles and destination markers.
- Graceful map fallback: the directory remains usable if the external map library cannot load.
- Destination detail dialogs and internal navigation.
- Accommodation and dining directory with 42 curated property/business profiles across Kashmir and Jammu.
- Search, category filters, region filters and sorting.
- Expanded provider-sourced profiles with room categories and dimensions, facilities, dining outlets, operating hours, addresses, contact details and direct provider links where verified.
- Provider-hosted official property photographs for selected hotels, with text fallback if an image host is unavailable.
- New detailed official profiles for Taj Dal View, Radisson Collection Riverfront Srinagar, Radisson Hotel Srinagar, Radisson Blu Jammu, Welcomhotel Pine N Peak Pahalgam and Fortune Pahalgam.
- Enquiry draft validation, local browser storage, copy fallback and print support.
- Keyboard dismissal and focus return for detail dialogs.
- Responsive layout, reduced-motion support and basic page metadata.

## Data integrity

Directory entries are discovery records, not endorsements or guarantees. Provider identities and selected address/contact details are based on publicly accessible provider, government or directory records. Current registration, operating status, room inventory, tariffs, menus, hours, facilities and availability must be reconfirmed with the provider.

Tariffs are not fabricated. Where a current date-specific tariff is not supported by an attributable source, the page directs visitors to the provider's live booking channel or to obtain a written quotation. Provider-hosted images are loaded directly from official hotel media/gallery domains; image availability depends on those providers. The directory is curated and not a complete list of every registered property or dining business in Jammu and Kashmir.

Useful primary references include:

- JKTDC hotel listings: https://jktdc.co.in/CityHotels.aspx?Cid=1
- JKTDC Pahalgam listings: https://jktdc.co.in/CityHotels.aspx?Cid=2
- JKTDC official portal: https://jktdc.co.in/
- Ministry of Tourism NIDHI directory: https://nidhi.tourism.gov.in/home/directory?categoryCode=01&pageno=1&stateCode=JK
- Jammu Tourism: https://jammutourism.gov.in/
- Taj Dal View official profile: https://www.tajhotels.com/en-in/hotels/taj-dal-view-srinagar
- Radisson Collection Riverfront Srinagar: https://www.radissonhotels.com/en-us/hotels/radisson-collection-srinagar
- Radisson Hotel Srinagar: https://www.radissonhotels.com/en-us/hotels/radisson-srinagar
- Radisson Blu Jammu: https://www.radissonhotels.com/en-us/hotels/radisson-blu-jammu
- Welcomhotel Pine N Peak Pahalgam: https://www.itchotels.com/in/en/welcomhotelpinenpeak-pahalgam
- Fortune Pahalgam: https://www.itchotels.com/in/en/fortunepark-pahalgam
- The LaLiT Grand Palace Srinagar: https://www.thelalit.com/the-lalit-srinagar/photo-gallery/

## Booking and backend status

This repository is hosted as a static GitHub Pages website. Enquiry drafts are created and retained in the visitor's browser only. They are not transmitted to properties and do not create reservations.

Live booking, provider dashboards, secure customer data storage, payment processing, live inventory and provider-side enquiry delivery require a backend service, database, verified provider onboarding and appropriate security controls. These functions are not represented as implemented.

## Map notes

The map uses MapLibre GL JS and Esri World Imagery. Imagery is not real-time. Coverage, imagery dates and availability vary by location and depend on third-party services and internet connectivity. The map uses a globe projection and satellite basemap; it is not a live feed or a fully modelled 3D terrain system.

## Deployment

GitHub Actions deploys the repository to GitHub Pages on pushes to main. No build step is required.

Built by Danish Mehr.
