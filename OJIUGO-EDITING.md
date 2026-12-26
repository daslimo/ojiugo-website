# Ojiugo website maintenance — V5

The approved V4 preview design is preserved. V5 embeds the stylesheet in each
Jekyll-generated page instead of loading the previously cached external CSS.
The current repository's Gemfile, workflow, MIT licence, DNS, and consulting
booking data are not changed.

## Edit content in VS Code

| Item | File |
|---|---|
| Home | `index.html` |
| Media Productions | `media/index.html` |
| Home Care | `home-care/index.html` |
| Web Design | `web-design/index.html` |
| Consulting | `consulting/index.html` |
| Sustainability | `sustainability/index.html` |
| About and directors | `about/index.html` |
| Contact | `contact/index.html` |
| Navigation and footer | `_layouts/ojiugo.html` |
| **Design and colours** | `_includes/ojiugo-site.css` |
| Images | `assets/ojiugo/images/` |
| Existing booking configuration | `_data/consulting.yml` |

The old `assets/ojiugo/site.css` may still exist in your cloned repository.
It is not loaded by the new layout. Edit the CSS in `_includes/ojiugo-site.css`.

The new real portraits supplied by Ugo are used only on About. Monique Ally
is listed as co-director. Web Design and Sustainability use info@ojiugo.com.au;
Home Care uses homecare@ojiugo.com.au. Media and Consulting addresses are retained.

Solar collection is advertised within 48 hours after confirmed booking,
subject to service area and safe access. No rooftop removal, electrical work
or collection of solar batteries is advertised. Confirm applicable obligations
and receiving facility arrangements and any fees before accepting jobs.

The optional offline preview is derived from the same source and style.
Check the live GitHub Actions build after uploading. No DNS change is needed.
