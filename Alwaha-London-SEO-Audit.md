# Alwaha London — technical SEO audit

**22 December 2026** · [Website](https://www.alwahalondon.co.uk/) · [robots.txt](https://www.alwahalondon.co.uk/robots.txt) · [Sitemap](https://www.alwahalondon.co.uk/sitemap.xml)

**Restore the Privacy Policy first.** All four pages advertised in the sitemap loaded, but the Privacy Policy linked from the footer returned HTTP 500. The image advertised to social platforms and search engines also returned 404.

## Public page checks

| Page | HTTP | Page title | Main heading |
|---|---:|---|---|
| [Home](https://www.alwahalondon.co.uk/) | 200 | Home - Alwaha London | Missing |
| [Menu](https://www.alwahalondon.co.uk/Menu) | 200 | Menu - Alwaha London | Our Menu |
| [Events](https://www.alwahalondon.co.uk/Events) | 200 | Events & Catering - Alwaha London | Events & Catering |
| [Contact](https://www.alwahalondon.co.uk/Contact) | 200 | Contact Us - Alwaha London | Get in Touch |
| [Privacy](https://www.alwahalondon.co.uk/Privacy) | 500 | Error - Alwaha London | Uh oh! |

The four working pages had individual descriptions and image alt attributes. All five distinct on-page images checked returned 200. A deliberately missing page returned 404. HTTP redirected to HTTPS, and the bare domain redirected to www while preserving the tested path and query string.

## P1 · Restore the Privacy Policy

The requests to `/Privacy`, `/privacy`, `/Privacy/` and `/Privacy?check=1` all returned 500. An older search result still showed the policy, so a search listing alone could hide the failure.

[Privacy.cshtml.cs](https://github.com/JC-Foundry/Alwaha-London/blob/master/AlwahaSite/Pages/Privacy.cshtml.cs) reads `privacy.txt` from the application's working directory. The mailbox lookup has an exception handler, but the file read occurs outside it. The file is present in Git and [AlwahaSite.csproj](https://github.com/JC-Foundry/Alwaha-London/blob/master/AlwahaSite/AlwahaSite.csproj) has no explicit publish rule for it.

**Likely cause, pending confirmation.** Check the container log for the exception, then verify that the runtime user can read `/app/privacy.txt` with the exact filename casing. If the file is absent from the publish directory, add this to the project file.

```xml
<ItemGroup>
  <None Update="privacy.txt">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    <CopyToPublishDirectory>PreserveNewest</CopyToPublishDirectory>
  </None>
</ItemGroup>
```

Add `test -s privacy.txt` in the workflow's publish directory and `test -r /app/privacy.txt` in the image validation step. If the file is already present and readable, follow the exception in the logs before changing the project.

## P2 · Repair social previews and structured data

The [shared layout](https://github.com/JC-Foundry/Alwaha-London/blob/master/AlwahaSite/Pages/Shared/_Layout.cshtml) advertises the same broken image in Open Graph, Twitter metadata and Restaurant JSON-LD.

| URL | Result |
|---|---|
| [Current logo.jpg](https://www.alwahalondon.co.uk/img/logo.jpg) | 404 |
| [Available logo.png](https://www.alwahalondon.co.uk/img/logo.png) | 200, image/png |

Change all three references to the working PNG, add a page-specific `og:title` and replace the generic Twitter title on the homepage. A dedicated 1200 × 630 photograph featuring the restaurant and its food would make a stronger social preview.

The Restaurant JSON-LD parsed successfully. It includes the business name, address, postcode, country, phone number, cuisine and website. Add a stable `@id`, the menu URL and verified opening hours, price range, coordinates, reservation details and social profiles where available. Check the result against [Google's local business guidance](https://developers.google.com/search/docs/appearance/structured-data/local-business).

## P2 · Consolidate duplicate URLs

The layout uses `Context.Request.GetDisplayUrl()` for both the canonical link and `og:url`. The following responses show how tracking parameters and alternate paths can produce competing signals.

| Request | Returned canonical path | Preferred path |
|---|---|---|
| `/Contact` | `/Contact` | `/Contact` |
| `/contact` | `/contact` | `/Contact` |
| `/contact/` | `/contact/` | `/Contact` |
| `/Menu?utm_source=test` | `/Menu?utm_source=test` | `/Menu` |

Generate an absolute HTTPS URL from the configured production origin and preferred route. Use it for both tags. Strip tracking parameters and align internal links with the sitemap. Both Contact variants appeared in public search results. See [Google's canonicalisation guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls).

## P2 · Correct sitemap dates

The sitemap returned 200 with an XML content type. It listed the homepage, Menu, Events and Contact. Privacy is deliberately excluded by `SitemapIgnore`. All four entries reported 22 December 2026 as their last change, weekly updates and priorities of 1.0 for Home and 0.8 for the others.

The [sitemap generator](https://github.com/JC-Foundry/Alwaha-London/blob/master/AlwahaSite/Pages/sitemap.cshtml.cs) assigns the current UTC date on every generation. Use the last meaningful menu change for Menu and a reliable content update date elsewhere. Omit `lastmod` when no reliable date exists. Google ignores `priority` and `changefreq`. See [Google's sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).

## P3 · Crawl directives and local discovery

The live robots file returned 200 and correctly advertises the sitemap.

```text
User-agent: *
Allow: /
Sitemap: https://www.alwahalondon.co.uk/sitemap.xml
```

Leave that file in place. The page-level robots tag contains `index, menu, events, contact, privacy`. Page names have no meaning as crawler directives. Remove that tag on public pages or use `index, follow`. See [supported robots directives](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag).

The homepage already mentions Lebanese food and Bayswater. Make that clear in the page title and add a visible H1 such as **Authentic Lebanese Restaurant in Bayswater, London**.

| Page | Suggested title |
|---|---|
| Home | Lebanese Restaurant in Bayswater, London — Alwaha |
| Menu | Lebanese Food Menu — Alwaha London |
| Events | Lebanese Catering & Private Events — Alwaha London |
| Contact | Contact & Reservations — Alwaha London |
| Privacy | Privacy Policy — Alwaha London |

The official homepage, contact and menu pages appeared in public searches alongside restaurant directories. Review Search Console queries for Lebanese dining in Bayswater, Westbourne Grove and near Hyde Park, plus catering in London. The audit did not measure Google rankings, indexed URL counts, impressions or clicks.

## Release verification

- [ ] Check the footer link opens the actual Privacy Policy with HTTP 200 and the intended mailbox.
- [ ] Fetch robots.txt and parse the sitemap. Confirm every listed URL uses HTTPS and returns 200.
- [ ] Confirm unchanged pages retain their modification dates or omit them.
- [ ] Compare canonical and Open Graph URLs across the alternate paths and tracking query above.
- [ ] Verify the advertised image returns 200 with an image content type. Validate Restaurant markup in the [Rich Results Test](https://search.google.com/test/rich-results).
- [ ] Add these public URL checks to a scheduled or post-deployment workflow. Keep the missing-page 404 check.

This report records live HTTP, source and search observations from the audit date. No production settings or code were changed.
