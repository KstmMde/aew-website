# aiemployeeworkflow.com

The public site for AI Employee Workflow (AEWAI). Static files, served by Cloudflare Workers assets.
A merge to `main` deploys the site.

## aew-forms is dashboard-deployed only

`aew-forms` is the worker behind sign-in, the task hand-off and the front-desk flow. It is **not**
connected to this repository and there is no wrangler config for it anywhere in this repo's history.

**Deploying it from code without a config file first will wipe CAP_MODE, TURNSTILE_SITEKEY, the AI
binding and DEEPGRAM_API_KEY**, along with its D1 and email bindings and its cron trigger.

It is deployed by pasting the whole file into the Cloudflare dashboard editor, code only. Never a plain
`wrangler deploy`. Because every deploy is a whole-file paste, two separate patches cannot both survive:
the second paste overwrites the first. Build one file, paste once.
