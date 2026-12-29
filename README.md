# robintegg

Personal site builder for Robin Tegg

https://www.robintegg.com

Uses [electrostatic](https://github.com/teggr/electrostatic) for building and deploys to GitHub pages.

## Local Development

```
jbang --fresh io.github.teggr:electrostatic-cli:0.0.7 build --base-url=http://localhost:8080
jbang --fresh io.github.teggr:electrostatic-cli:0.0.7 serve --base-url=http://localhost:8080
```

## Publishing

```
jbang --fresh io.github.teggr:electrostatic-cli:0.0.7 build
```

### Homelab analytics

The deployment workflow reads the site ID from the repository Actions **secret**
named `ANALYTICS_SITE_ID`, not an Actions variable. The build fails if
the secret is missing or empty, rather than deploying without analytics.

Electrostatic embeds the [homelab-analytics](https://github.com/teggr/homelab-analytics)
tracker configured in `site-config.xml` when `ANALYTICS_SITE_ID` is set in the build
environment. Local builds can omit it to disable analytics.