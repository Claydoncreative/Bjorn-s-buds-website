# Cloudflare Workers static hosting

## Project and scope

Cloudflare Worker: `bjorns-buds`. Repository: `Claydoncreative/Bjorn-s-buds-website`, production branch `main`, root `/`. The owner approved automatic deployment to the temporary `workers.dev` address for testing on 1 December 2026. Custom-domain connection and official launch are not approved. Do not modify GoDaddy DNS, Supabase, Lovable, other Workers or other websites.

`wrangler.jsonc` is the permanent deployment configuration. It sets the exact Worker name, compatibility date, static output directory and workers.dev availability. No Worker script, bindings, backend, database or application environment variables are needed. This application uses hash-based navigation; unknown filesystem paths return 404 rather than being silently rewritten to the home page.

## Dashboard settings

In the existing **bjorns-buds** Worker’s Builds settings:

- Build command: `npm run build` (keep).
- Deploy command: `npm run deploy` (replace `npx wrangler deploy --assets=./dist`; directory is now in wrangler.jsonc).
- Production branch: `main` (keep).
- Root directory: `/` (keep).
- Use Node 22.12+ or a supported newer LTS; ensure devDependencies are installed because Vite and Wrangler are build tools.
- Automatic builds may stay enabled under the owner’s temporary-preview approval.
- Do not add a custom domain or route. Leave unrelated settings untouched.

Cloudflare’s Git integration supplies deployment credentials. Do not put tokens into the source or Vite variables. For a manual deploy from a trusted machine, authenticate Wrangler separately; it requires the correct Cloudflare account and permission on this Worker.

## Commands

```sh
npm ci
npm run typecheck
npm run lint
npm run build
npm run deploy:check  # validates/packages assets without upload/publication
npm run preview:cloudflare  # local workerd asset server on http://localhost:8787
# ONLY when deployment is authorised:
npm run deploy
```

`npm run preview` remains the standard Vite preview. The Cloudflare preview uses `--local`; do not substitute `--remote` for local checks. Wrangler is a lockfile-managed development dependency, so CI does not download an unpinned CLI through npx.

## Temporary review and HTTPS

The Cloudflare deployment result/dashboard supplies the exact `https://bjorns-buds.<account-subdomain>.workers.dev` URL. Do not guess the account subdomain. Cloudflare supplies HTTPS on that temporary hostname. A Git push starts the connected build; local dry-run success does not establish remote deployment success. Review the build/deploy logs and open the returned temporary URL to confirm the live result.

## Official launch — separate approval required

Before launch: confirm Louise’s contact details and service area, approved photographs/logo, service descriptions/prices, and completed privacy notice. Configure real contact settings in `src/config.ts`; unconfigured email submission stays disabled.

The target custom domain remains `bjorns-buds.claydoncreative.com`. No custom-domain route or DNS record is included in this change. Cloudflare Workers custom-domain onboarding is different from Pages: do not use the old suggested Pages CNAME. Determine and present the required provider-specific DNS/zone setup for review before any future change; never migrate nameservers or alter parent-domain records without explicit approval.

Rollback applies only to this Worker: use its previous Cloudflare version or revert the Git commit, accounting for automatic deployment. All other websites and data services remain outside scope.
