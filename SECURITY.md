# Security Notes

## Firebase API key

A Firebase web API key was previously committed to this repository. It has been removed from `src/environments/environment.ts` and `src/environments/environment.prod.ts` (now empty strings).

**Required actions before deploying:**

1. Rotate the exposed key in the [Google Cloud console](https://console.cloud.google.com/apis/credentials) (delete/regenerate it) and restrict the new key to the Firebase APIs you use plus your app's domains/IPs.
2. Insert the rotated key into `src/environments/environment.ts` and `src/environments/environment.prod.ts` locally, or inject it via your deployment configuration. Do not commit it.
3. Keep `.env*` files untracked (they are git-ignored).

Note that Firebase web API keys are not secrets in the strict sense; security relies on Firebase Security Rules and API key restrictions, which is why rotating and restricting the key is mandatory.

## Reporting a vulnerability

Contact the repository owner privately; do not open a public issue for security problems.
