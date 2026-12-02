# Security Policy

## Supported versions

Security fixes go into the latest release. RAGrader is released as a whole (tags `vX.Y.Z`); the component versions of each release are listed in [CHANGELOG.md](CHANGELOG.md).

| Release | Backend | Moodle plugins | Supported |
|---|---|---|---|
| 1.1.x | 1.5.0 | `mod_airagmaterial` / `mod_airagassign` 1.2.2, `local_assign_ai_rag` 1.1.4, `aiprovider_rag` 1.1.1 | yes |
| 1.0.x and older | | | no; upgrade to the latest release |

The plugins support the Moodle branches that still get Moodle security fixes: 4.5 LTS, 5.1, 5.2 and 5.3 LTS.

## Reporting a vulnerability

Please **do not** open a public issue, pull request or discussion for a security problem.

Report it privately through GitHub: open the repository's **Security** tab and choose **Report a vulnerability** (<https://github.com/glennhkm/RAGrader/security/advisories/new>). Include:

- the affected component and version (backend, which plugin, Moodle version);
- the steps to reproduce, or a proof of concept;
- the impact you expect (for example, which data a student or an outsider could read or change).

What to expect: RAGrader is maintained by one person, so these are targets, not guarantees. You get a first answer within 7 days. A confirmed issue is fixed in a new release, coordinated with you, and you are credited in the advisory and the changelog unless you prefer not to be.

## Scope

In scope:

- the backend API (`backend/`): authentication, access across namespaces or courses, file handling, injection into the service itself;
- the Moodle plugins (`moodle-plugins/`): capability checks, access to other users' submissions, grades or files, CSRF, XSS, privacy API gaps;
- the release packages and the build scripts.

Known limitations, not vulnerabilities on their own:

- **AI grades can be wrong.** They are suggestions for a teacher to review; see the measured weak spots in the [README](README.md#how-well-does-it-grade).
- **Prompt injection is mitigated, not prevented.** The backend flags suspected injections and caps the confidence of such grades so they go to review, but a student answer can still move a score. A new technique that gets a high-confidence grade *without* being flagged is worth reporting.
- **Problems in the model provider** you configure (OpenRouter, Groq, Ollama, …) belong to that provider.

## Hardening a production deployment

1. **Enable API bearer authentication.**
   Set a long random `API_AUTH_TOKEN` in `backend/.env`, then set the same value as the API key in all four Moodle plugins:
   - `mod_airagmaterial` (`mod_airagmaterial/apikey`)
   - `mod_airagassign` (`mod_airagassign/apikey`)
   - `local_assign_ai_rag` (`local_assign_ai_rag/api_key`)
   - `aiprovider_rag` (`aiprovider_rag/apikey`)

   When `API_AUTH_TOKEN` is set, every endpoint except `/` and `/health` requires `Authorization: Bearer <token>`, compared in constant time.

2. **Keep the backend on a private network.**
   Bind `API_BIND_ADDRESS` in `backend/.env` to a private interface and allow port `8000` only from the Moodle server. Never expose the `chroma` or `redis` containers. HAProxy serves plain HTTP: if traffic between Moodle and the backend leaves a trusted network, put a TLS-terminating proxy in front of it and use an `https://` server URL in the plugins.

3. **Know where answers go.**
   Student answers, the question, the rubric and the retrieved passages of course materials are sent to the LLM provider you configure, and the materials to the embedding provider. Use a provider your institution has approved for student data, or a self-hosted model (Ollama, vLLM, llama.cpp) to keep everything on your servers.

4. **Protect credentials.**
   Never commit `.env` files. Keep provider keys (`GROQ_API_KEY`, `OPENROUTER_API_KEY`, `HUGGINGFACE_API_TOKEN`, `PINECONE_API_KEY`, `LLM_API_KEY`, …) in `backend/.env` only, never in Moodle settings or source code. Use keys with a spending limit.

5. **Keep `LOG_LEVEL=INFO` (or higher) in production.**
   At `INFO` the service logs only operational metadata (sizes, counts, scores, timings), never student identity, essay text, image caption text or uploaded answer filenames. `LOG_LEVEL=DEBUG` also logs vision caption text and source filenames, which can contain student content; enable it only briefly, on non-production data.

6. **Use one backend per Moodle site.**
   Course materials are stored per Moodle course id, so two sites that share a backend can read each other's materials of the same course id. See [docs/moodle-setup.md](docs/moodle-setup.md#one-backend-per-moodle-site).

7. **About the plugins' outbound requests.**
   The plugins do not apply Moodle's URL blocklist (`curlsecurityblockedhosts`) to the server URL that the site administrator configured, so a backend on a private address works. Only administrators can change that URL; keep the `moodle/site:config` capability limited to them.

8. **Verify release downloads.**
   Each GitHub release ships a `SHA256SUMS` file. Check the plugin ZIPs before installing them:

   ```bash
   sha256sum -c SHA256SUMS
   ```
