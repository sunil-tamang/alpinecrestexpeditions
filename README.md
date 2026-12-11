# Alpine Crest Expeditions

Jekyll 4.4 powers the Alpine Crest Expeditions website at [alpinecrestexpeditions.com](https://alpinecrestexpeditions.com).

## Development

Use Ruby 3.3 and the Bundler version recorded in `Gemfile.lock`.

```sh
bundle install
bundle exec jekyll serve
JEKYLL_ENV=production bundle exec jekyll build
python3 scripts/check-seo.py _site
```

## Publishing

Push to `main` to build and deploy with the GitHub Actions workflow. In repository **Settings → Pages**, set **Source** to **GitHub Actions** and **Custom domain** to `alpinecrestexpeditions.com`. The production build uses an empty `baseurl` so routes and assets resolve at the root of that domain.

In Nest Nepal, add these records in the domain's authoritative DNS zone. Use the default TTL or 3600 seconds.

| Host | Type | Value |
| --- | --- | --- |
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |
| `www` | CNAME | `sunil-tamang.github.io` |

Remove conflicting website records at the apex and `www`. Preserve mail and verification records. GitHub Pages redirects the `www` hostname to the apex once DNS resolves. Enable **Enforce HTTPS** in Pages settings once the certificate is ready.

## Contact and booking

Set the verified public email, phone, WhatsApp URL, address, and social profiles in `_config.yml`. Supply an Alpine Crest-owned HTTPS form endpoint in `form_endpoint` and test delivery for both contact and trip enquiries. The endpoint is public by design. Keep private service credentials in the provider's settings. If the form endpoint is unset, the site displays the configured email or WhatsApp link when available.

GitHub Pages serves static files. Trip bookings use the enquiry route. Online payments require a separate Alpine Crest payment service.
