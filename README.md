# Suraksha Finserv – test website (Financial Institution)

A small static website for a **fictional** business, used to test the **SEO Strategy** module of Reppoo for the
**Financial Institution** industry. The business, people, phone number and address are made up.

- Live site: https://sunny-kanlas.github.io/test-website-financial-institution/
- Industry template: `Financial_Institution_SEO_Strategy_Bible.xlsx`
- Business schema type: `FinancialService`

## Pages

The pages follow the columns of the "SEO Page Checklist" tab of the industry workbook.

| Page | URL | Checklist column |
|---|---|---|
| Home | `index.html` | Homepage |
| About | `about.html` | About / Our Story |
| Loans | `loans.html` | Loans / Credit |
| Insurance | `insurance.html` | Insurance |
| Investments | `investments.html` | Investments / Wealth |
| Tax & GST | `tax-accounting.html` | Tax & Accounting |
| Calculators | `calculators.html` | Calculators |
| Branches | `advisors-branches.html` | Advisors / Branches |
| Contact | `contact.html` | Contact |
| Blog | `blog.html` | Blog (template) |

Also on the site: `thank-you.html` (form landing page, `noindex`), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Gaps left on purpose

The site is good but not perfect, so the SEO checks have something to find:

- `calculators.html` is left out of `sitemap.xml`.
- `loans.html` links to `loan-eligibility.html`, which does not exist (404).
- `tax-accounting.html` jumps from H1 to H3 (no H2).
- No GA4 / Google Tag Manager code on any page.

## Host it

GitHub Pages, deploy from branch `main`, folder `/ (root)`. Plain HTML and CSS, no build step.
