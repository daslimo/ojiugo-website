# Ojiugo website maintenance

This overlay retains the Academic Pages Jekyll template (MIT), its original
Gemfile, Sass, JavaScript, layouts, and GitHub Actions deployment workflow.
The Ojiugo-facing layout is independently namespaced to avoid conflicts.
The demonstration academic pages and collections remain in the repository
but are excluded from the generated site. The original LICENSE must remain.

## Where to edit

| Content | File |
|---|---|
| Home | `index.html` |
| Media Productions | `media/index.html` |
| Home Care | `home-care/index.html` |
| Consulting | `consulting/index.html` |
| About | `about/index.html` |
| Contact | `contact/index.html` |
| Privacy | `privacy/index.html` |
| Header, menu and footer | `_layouts/ojiugo.html` |
| Appearance | `assets/ojiugo/site.css` |
| Photographs and logos | `assets/ojiugo/images/` |
| Booking and email | `_data/consulting.yml` |
| Domain and Jekyll settings | `_config.yml` |

## Booking
Obtain the public scheduling URL for your actual event in Calendly or Google
Calendar appointment schedules. In `_data/consulting.yml`, enter the URL in
`booking_url: "https://..." ` and verify the recipient email. The site links
to that booking service only if the URL is provided; otherwise, it opens
an email request. There is no calendar account creation or invented URL.
Fees, payment methods and cancellation terms are confirmed by email. No
card details or private payment credentials should be added to this public
repository. An optional payment URL must be a legitimate public checkout
link, and should be used only with a hosting provider allowing commerce.

## Before launch
- Verify the supplied ABN, phone numbers, service areas and email spelling,
  especially the consulting email reused from the previous package.
- Home Care explicitly states that Ojiugo is not a registered NDIS provider.
- AI-generated promotional scenes are labelled as illustrative; they are not
  evidence of past client engagements, staff, owned equipment or completed work.
  The supplied real portrait is used as the consultant/founder image.
- Check whether privacy text needs additional detail for your actual operations.
- Confirm GitHub Pages' commercial hosting limits before any business launch.
  The MIT licence permits reuse of the template, not unlimited commercial
  hosting under GitHub Pages terms.
- No repository settings, DNS records, credentials or personal site files are
  changed by this ZIP. The existing deployment workflow must stay in place.

## QA
The overlay routes, YAML, images, internal links and ZIP were checked locally.
A full Jekyll build needs the template Ruby dependencies and GitHub workflow;
verify the build/deploy jobs after pushing.
