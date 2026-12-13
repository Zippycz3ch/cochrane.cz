# cochrane.cz

My personal portfolio. The homepage uses plain HTML and CSS with no build step, and its LCARS-inspired dark palette (amber, lavender, and blue) is defined in [styles.css](./styles.css).

## Local preview

From the repository root, run:

```sh
python3 -m http.server --bind 127.0.0.1 8000
```

Open <http://127.0.0.1:8000/>. Edit [index.html](./index.html) to update the homepage, [about.html](./about.html) to update the about page, or change the tech stack and client tiles.

Both pages have a LinkedIn contact link in the navigation.

Czech translations are in [cs/index.html](./cs/index.html) and [cs/about.html](./cs/about.html). The EN/CZ link in the navigation switches between them, so update both languages when you change content.

The tech stack and Happy Clients sections share a responsive honeycomb layout with rounded hexagons. The tech stack has four rows on wider screens, with fewer tiles per row on smaller screens. Its observability tools include the LGTM stack (Loki, Grafana, Tempo, and Mimir) and Prometheus.

Tech stack tiles are color-coded by category: amber for languages and scripting, blue for infrastructure, lavender for CI/CD and source control, teal for observability, rose for testing, and gray for AI tools. Client tiles remain mint green.

The [tech stack icons](./assets/tech/) are bundled locally. Most come from [Devicon v2.18.0](https://github.com/devicons/devicon/tree/v2.18.0) ([MIT license](./assets/tech/LICENSE-devicon.txt)). The Bash icon is a simplified SVG of the [official white Bash logo](https://github.com/odb/official-bash-logo/blob/e44dab9f89aadd410ff04825b2692eab16711211/assets/Logos/Icons/SVG/128x128_white.svg), copyright 2016 Free Software Foundation ([Free Art License 1.3](./assets/tech/LICENSE-bash.txt)). Appium uses [OpenJS Foundation artwork](https://github.com/openjs-foundation/artwork/tree/270575392800eb17a02612203f6f0d5868c634a7/projects/appium), InfluxDB uses the [InfluxData symbol](https://influxdata.github.io/branding/img/downloads/influxdata-logo--symbol--pool.svg), the Raspberry Pi icon is the Devicon original with its dark outline removed for the dark theme, and the Bitcoin icon comes from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bitcoin.svg) (public domain; Bitcoin marks are trademarked).

Loki, Tempo, and Mimir use unmodified logos from Grafana Labs ([Loki](https://grafana.com/static/img/logos/logo-loki.svg), [Tempo](https://grafana.com/static/assets/img/logos/grafana-tempo.svg), [Mimir](https://grafana.com/static/img/logos/logo-mimir.svg)). Grafana Labs marks are trademarks of Grafana Labs and are used under its [trademark policy](https://grafana.com/trademark-policy/). This site is not affiliated with, endorsed, or sponsored by Grafana Labs.

The Happy Clients section uses the [Raiffeisen Österreich logo from Wikimedia](https://de.wikipedia.org/wiki/Datei:Raiffeisen_%C3%96sterreich_logo.svg) and logos from the [MyQ](https://www.myq-solution.com/cs), [HARTMANN](https://www.hartmann.info/cs-cz), [TIKIT](https://tikit.cz/), [Monster Media](https://monstermedia.cz/), and [Divadlo Na Fidlovačce](https://www.fidlovacka.cz/) websites.

## Publish to GitHub Pages

1. [Verify `cochrane.cz` in your GitHub account's Pages settings](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages) using the TXT record GitHub provides. Then push these files to `main`.
2. In the [repository's Pages settings](https://github.com/Zippycz3ch/cochrane.cz/settings/pages), choose **Deploy from a branch**, then select **`main`** and **`/ (root)`**. Confirm the **Custom domain** is `cochrane.cz`, as specified by the [CNAME file](./CNAME), before pointing web traffic to GitHub.
3. At your DNS provider, add these records:

   | Type | Name | Value |
   | --- | --- | --- |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | CNAME (optional) | `www` | `zippycz3ch.github.io` |

   `@` means the apex domain (`cochrane.cz`). Replace any old apex web records pointing elsewhere, including stale `AAAA` records. Leave unrelated records such as MX and verification TXT records in place. If you add the `www` record, GitHub Pages redirects `www.cochrane.cz` to `cochrane.cz`.
4. Once DNS resolves and GitHub issues the certificate, turn on **Enforce HTTPS** in the repository's Pages settings. It can take up to 24 hours for the option to become available.
