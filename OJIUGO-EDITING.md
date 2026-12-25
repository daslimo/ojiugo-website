# Ojiugo website maintenance

This release updates the company-facing presentation and content while keeping
the existing Academic Pages / Jekyll repository, MIT licence, Gemfile, template
Sass and JavaScript, and GitHub Actions deployment workflow. Template samples
remain excluded from the published site. No changes to DNS or GitHub settings
are included.

## Where to edit

| Content | File |
|---|---|
| Home | `index.html` |
| Media Productions | `media/index.html` |
| Home Care | `home-care/index.html` |
| Web Design | `web-design/index.html` |
| Consulting | `consulting/index.html` |
| Sustainability | `sustainability/index.html` |
| About and leadership | `about/index.html` |
| Contact | `contact/index.html` |
| Privacy | `privacy/index.html` |
| Header, navigation and footer | `_layouts/ojiugo.html` |
| Colours and appearance | `assets/ojiugo/site.css` |
| Photographs and logos | `assets/ojiugo/images/` |
| Booking settings (retained in your repository) | `_data/consulting.yml` |
| Domain and Jekyll settings | `_config.yml` |

## Before publishing

- Monique is listed by first name as co-director, without a fabricated biography
  or image. Confirm her preferred full public name and portrait before adding them.
- The web design and sustainability enquiry buttons temporarily use the supplied
  Media Productions email. Replace it with appropriate inboxes if desired.
- Existing consulting booking configuration was intentionally not overwritten.
  Add the actual public Calendly or Google Calendar event URL in the existing
  `_data/consulting.yml`; until then the booking button requests an appointment
  by email. Verify the recipient, fees and terms. Do not put private payment or
  calendar credentials in the public repository.
- Used solar panel services are presented as collection and recycling/disposal
  enquiries with acceptance and availability subject to confirmation. Confirm
  operational scope, facility arrangements and any applicable obligations before
  accepting collections, and verify the coverage and disposal acceptance.
  No rooftop removal, electrical work, batteries or verified recycling rates are
  advertised. The SDGs are stated as aims, not outcomes or UN endorsement.
- Service visuals are new AI-generated stock-style illustrations. They do not
  depict staff, existing clients, facilities or completed engagements.
- Keep Home Care's unregistered NDIS provider statement accurate. Verify public
  contact information, privacy content and the ABN.
- GitHub Pages has restrictions on commercial sites and online transactions;
  confirm the intended public hosting complies with its terms.

## Testing and deployment

This release has had YAML and route/link validation with a static render. A
full Jekyll build and live browser test must be verified in the deployment
workflow and on the published website. The optional offline preview is generated
from the same source using the current booking-email fallback.
