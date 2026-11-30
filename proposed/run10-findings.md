# PFSVC live site findings, run 10 (2026-11-30)

Checked https://www.pfsvc.com.pk/ in a browser on 2026-11-30. Still open from PR #1 and #2, plus three new items.

| # | Live text | Problem | Proposed fix |
|---|---|---|---|
| 1 | "4,000,000+ Pakistani freelancers." | No source. LUMS Mahbub ul Haq Research Centre (2026-08-24) cites 2.3 million, attributed to Payoneer. | "Over 2 million Pakistani freelancers (Payoneer, via LUMS MHRC, 2026)" with a link, or remove. |
| 2 | "OFFICIAL INSTITUTION IN PAKISTAN", "The Official Standard", "official PFSVC seal" | "Official" implies government or regulator status. No charter or regulator is named on the site. | "Independent verification body". Keep "seal", drop "official". |
| 3 | "Globally recognized", "Globally credible" | No recognition body or partner is named. | Remove, or name the body that recognizes it. |
| 4 | "Zero-risk remote Pakistani talent" | Verification lowers risk, it cannot remove it. A hiring promise on a trust site. | "Lower-risk hiring: identity, skills and interview checked by people." |
| 5 (new) | "cross-checked against official records" | Implies access to government databases (for example NADRA). If PFSVC has no such agreement, this is false. | If no database access: "Documents are checked by a trained reviewer." If access exists, name it. |
| 6 (new) | Logo strip: TECHSPIREX, CODENEST, LAUNCHPAD.PK, DEVFORGE PAKISTAN under "Hiring managers and founders working with PFSVC verified talent" | Only Techspirex is known to be related. The other three could not be confirmed as real companies or as users. | Keep only companies that gave written permission. Remove the rest. |
| 7 (new) | Sample card "Ayesha Khan, PF-478291" | Reads as a real member. If the ID is entered in Verify, it should not resolve to a fake record. | Label it "Sample credential" on the card. |
| 8 (new) | Footer "© 2025" | Stale year. | Current year. |
| 9 (new) | sitemap.xml: every lastmod is 2026-03-25 | The homepage changed since (22% and 1,200+ removed). Stale lastmod teaches crawlers to ignore it. | Set lastmod to the real date each page last changed. |
| 10 (new) | PageSpeed mobile, 2026-11-30: Accessibility 82 | Fails colour contrast, has no main landmark, and fails a names and labels check. Performance 95, LCP 2.4 s, CLS 0.003. | Wrap page content in one main element, raise contrast on low-contrast text, label the unlabelled control. |

Search Console on 2026-11-30: only 2 pages indexed, 3 redirects. Google last read the sitemap on 2026-04-08 (non-www URL). The www sitemap was submitted to Google and Bing today.

No code for the live site is in this repo, so nothing is applied. These are wording changes only.
