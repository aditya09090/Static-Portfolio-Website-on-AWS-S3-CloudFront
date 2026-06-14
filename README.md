# Project 1 — Static Portfolio Website on AWS S3 + CloudFront


## What I Built
A personal portfolio website hosted on AWS, served globally 
over HTTPS via CloudFront CDN. The S3 bucket is completely 
private — only accessible through CloudFront using Origin 
Access Control (OAC).

## Architecture
![Architecture](architecture.svg)

## AWS Services Used
| Service | Why |
|---|---|
| S3 | Store static HTML/CSS files |
| CloudFront | Global CDN, HTTPS, caching |
| OAC (Origin Access Control) | Allows CloudFront to read private S3 |
| S3 Bucket Policy | Enforces that ONLY CloudFront can read the bucket |

## Errors I Encountered
## Errors & Fixes (Real Experience)

- **Default root object not set** — CloudFront returned a blank/error page at the root URL.
  Fix: Distribution → Settings → Edit → set Default root object to `index.html`

- **AccessDenied on S3 direct URL** — visiting the S3 endpoint directly returned an XML AccessDenied error.
  This is expected and correct — it confirms the bucket is private and only CloudFront can serve files.

- **HTTP vs HTTPS confusion** — browser defaulted to HTTP, making it seem like HTTPS wasn't working.
  Fix: Behaviors tab → Viewer protocol policy → Redirect HTTP to HTTPS was already set; visiting with `https://` explicitly confirmed it worked.

  ## Key Concepts Demonstrated
- S3 bucket versioning for file protection
- Block Public Access — S3 bucket is 100% private
- CloudFront Origin Access Control (OAC) — modern replacement for OAI
- Bucket policy with condition restricting access to specific CloudFront distribution only
- HTTPS enforced via Redirect HTTP to HTTPS viewer protocol policy
- Default root object must be set manually in CloudFront to serve `index.html` at the root URL


