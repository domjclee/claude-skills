# claude-skills

Dom's shared Claude Code skills, set up as a plugin marketplace. Each app repo turns on the plugins it needs, and every build session in that repo loads them automatically.

## Plugins

| Plugin | For | Skills |
|---|---|---|
| `dom-core` | Every app | `mobile-native`, `break-ui`, `vercel-composition-patterns`, `vercel-react-best-practices`, `web-design-guidelines`, `supabase`, `supabase-postgres-best-practices`, `grill-me`, `systematic-debugging`, `verification-before-completion` |
| `dom-cloudflare` | Cloudflare-hosted apps (Darkroom, portfolio) | `frameworks-on-cloudflare`, `wrangler`, `web-perf` |
| `dom-netlify` | Netlify-hosted apps (Makan Club, manhwa tracker, NPC Mode) | `netlify-config`, `netlify-deploy` |

Impeccable (design critique, distill, polish) is not in here on purpose. It writes a `PRODUCT.md` and `DESIGN.md` for each project, so it's installed inside each app repo instead.

## Turning it on in an app repo

Add `.claude/settings.json` to the app repo:

```json
{
  "extraKnownMarketplaces": {
    "dom-skills": {
      "source": { "source": "github", "repo": "domjclee/claude-skills" }
    }
  },
  "enabledPlugins": {
    "dom-core@dom-skills": true,
    "dom-cloudflare@dom-skills": true
  }
}
```

For a Netlify app, use `"dom-netlify@dom-skills": true` in place of the Cloudflare line.

## Updating a skill

1. Pull the newer version from its upstream repo (listed below) into `plugins/<plugin>/skills/<skill>/`.
2. Bump `version` in that plugin's `.claude-plugin/plugin.json`.
3. Run `claude plugin validate .` and merge. App repos pick up the change in their next session.

## Adding a skill

Copy the skill folder (the one containing `SKILL.md`) into the right plugin's `skills/` folder, add its licence file if the folder lacks one, and add a row to the table below.

## Upstream sources and licences

Every skill is copied unchanged from its upstream repo, apart from removing non-Claude `agents/` folders. Each skill folder keeps its upstream licence file.

| Skill | Upstream | Commit | Licence |
|---|---|---|---|
| mobile-native, break-ui | [emilkowalski/skills](https://github.com/emilkowalski/skills) | cdc447a | MIT |
| vercel-composition-patterns, vercel-react-best-practices, web-design-guidelines | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 5a37a63 | MIT |
| supabase, supabase-postgres-best-practices | [supabase/agent-skills](https://github.com/supabase/agent-skills) | c9be0e9 | MIT |
| grill-me | [mattpocock/skills](https://github.com/mattpocock/skills) | 255351f | MIT |
| systematic-debugging, verification-before-completion | [obra/superpowers](https://github.com/obra/superpowers) | 22f0b46 | MIT |
| frameworks-on-cloudflare, wrangler, web-perf | [cloudflare/skills](https://github.com/cloudflare/skills) | ff191de | Apache-2.0 |
| netlify-config, netlify-deploy | [netlify/context-and-tools](https://github.com/netlify/context-and-tools) | 759b1c8 | MIT |

## House rules these skills don't override

- No building until Dom says "go"; show mockups first.
- No pushes to main or production deploys (`netlify deploy --prod`, `wrangler deploy`) without Dom's explicit OK. Deploy previews are fine.
- No destructive database changes without asking.
