# Private-session integration plan for this Firefox MCP fork

## Decision

Use Firefox as the default local session-source browser for the session-private
MCP connectors. Chrome required an extension bridge and macOS Keychain/AppBound
cookie decryption; Firefox stores profile cookies in `cookies.sqlite`, so a
connector can read the user's already-signed-in session without launching or
driving a browser.

This fork tracks `mozilla/firefox-mcp`, which the upstream project describes as
an [MCP server that lets AI agents use Firefox](https://github.com/mozilla/firefox-mcp#:~:text=Model%20Context%20Protocol%20server%20that%20lets%20AI%20agents%20use%20Firefox.). Upstream also says it [controls Firefox through WebDriver BiDi (via Selenium WebDriver)](https://github.com/mozilla/firefox-mcp#:~:text=It%20controls%20Firefox%20through%20WebDriver%20BiDi%20%28via%20Selenium%20WebDriver%29).

## Boundary

- This MCP fork remains a separate, human-in-the-loop browser tool. It may
  browse, inspect pages, and expose developer tools.
- Session-private connectors remain browserless. They read cookies from the
  Firefox profile through the boilerplate's `extract_firefox_cookies()` and
  make direct HTTPS calls to allowlisted hosts.
- Do not route private connectors through WebDriver BiDi at runtime. That
  would expand the trust boundary and contradict the session-private pattern.
- Upstream's security guidance says to [use a dedicated Firefox profile](https://github.com/mozilla/firefox-mcp#:~:text=Use%20a%20dedicated%20Firefox%20profile.); the same rule applies here: keep automation and personal session profiles separate unless the user explicitly accepts the risk.

## Integration steps

1. Install Firefox and sign in to the target sites in a named profile.
2. Set `SESSION_BROWSER_SOURCE=firefox` and `SESSION_FIREFOX_PROFILE=<profile>`
   for each connector (defaults are already Firefox and `default-release`).
3. Call `<prefix>_login_from_browser()` to write the `0600` cookie cache.
4. Let `<prefix>_status`, `<prefix>_probe`, and dedicated read tools verify the
   session without returning cookies.
5. Use this fork only when a user explicitly wants browser-level automation or
   web-development debugging; keep it lazy-loaded behind its own companion
   skill.

## Hardening

- No CAPTCHA solving, proxy rotation, fingerprint spoofing, or bot-defense
  bypass.
- Challenge, checkpoint, 401/403, rate-limit, and sign-in redirect responses
  stop the workflow for human resolution.
- Cookie values never appear in tool results, logs, wiki, RAG, or git.
- Preserve request budgets and host allowlists in the connectors.

## Verification performed

- Forked upstream to `cardex110/firefox-mcp` on 2026-11-30.
- Reviewed upstream README requirements and security notes through the GitHub
  API.
- Session-private boilerplate tests pass with Firefox cookie import and
  Firefox keepalive coverage.
