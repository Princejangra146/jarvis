# JARVIS setup guide

JARVIS is a personalised fork of [Leon](https://github.com/leon-ai/leon) (MIT). It is developed in GitHub Codespaces, so nothing needs to be installed on your laptop.

## First-time setup

1. Create a free key at https://openrouter.ai/keys.
2. Open https://github.com/settings/codespaces and choose **New secret**. Name it `LEON_OPENROUTER_API_KEY`, paste the key, and give this repository access. Never put keys in the code: this repository is public.
3. On the repository page choose **Code > Codespaces**, then open or create a Codespace. A new one takes roughly 10 minutes to install. An existing one must be stopped and started again to see a new secret.
4. In a new Codespace, choose the AI model once: open `~/.leon/profiles/just-me/config.yml` and, under `llm:`, set `default: openrouter/nvidia/nemotron-3-ultra-550b-a55b:free`. If replies fail with "Provider returned error", that free model is busy or you have hit the limit below.

### Free model limits

OpenRouter allows 20 requests a minute and 50 a day on free models, or 1000 a day once you have bought at least 10 credits in total. JARVIS makes several requests per message (title, reply, memory), so 50 a day is only around 10 messages.

## Daily use

| Task | Command |
| --- | --- |
| Start JARVIS | `pnpm start`, then open port 5366 from the **Ports** tab |
| Apply server code changes | `pnpm run build:server`, then start again |
| Apply web app changes | `pnpm run build:web-app`, then start again |
| Run core unit tests | `TMPDIR=$(mktemp -d -p ~) LEON_NODE_ENV=testing npx vitest run --config vitest.config.ts test/core/unit` |
| Save to GitHub | `git add <files>`, `git commit -m "feat: short summary"`, `git push` |
| Get Leon updates | **Sync fork** on GitHub, then `git pull --rebase --autostash` |

- Keep port 5366 **private**. Anyone who can open it can use JARVIS.
- Commit messages must follow `type: summary` or `type(scope): summary`, with a summary of at most 50 characters.
- `TMPDIR` is needed because Codespaces sets special permissions on `/tmp`, which breaks one file-permission test.
- Leon rewrites `core/context/LEON.md` when it starts. That change is harmless; `--autostash` keeps it out of the way.

## Where to customise

| What | Where |
| --- | --- |
| Personality, language, how it addresses you | `server/src/core/llm-manager/persona.ts` |
| Name and logo in the web app | `apps/web/index.html`, `apps/web/public/img/logo-for-*-bg-text.svg` |
| New abilities | `skills/` and `tools/` (prefer these over changing the core) |
| Settings such as model, telemetry and port | `~/.leon/profiles/just-me/config.yml` |

## Data and privacy

- Memory, chats and settings live in `~/.leon` inside the Codespace, not in Git. **Deleting the Codespace deletes them**, and GitHub removes Codespaces that stay unused for a long time.
- Messages are sent to OpenRouter and the model's host. Check their data policy before sharing anything sensitive with a free model.
- Leon sends anonymous usage statistics by default ([details](reference/TELEMETRY.md)). Set `telemetry_enabled: false` to turn this off.
- Stop the Codespace when you finish, to save free hours: https://github.com/codespaces.
