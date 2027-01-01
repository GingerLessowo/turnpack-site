# Privacy Policy — TurnPack

**Effective Date:** January 1, 2027

TurnPack is a 100% local, pure-frontend Chrome extension. Your conversations never leave your browser.

## 1. Data We Collect
**None.** TurnPack does **not** collect, transmit, store remotely, sell, or share:
- Conversation text, prompts, code blocks, images, or formulas
- URLs, browsing history, or page metadata
- Analytics, telemetry, crash reports, or tracking cookies
- Account details or authentication credentials

## 2. How TurnPack Works
- All outline generation, integrity verification, LaTeX conversion (`\(...\)` / `\[...\]` → `$ / $$`), Markdown generation, Context Handoff packing, and Print/PDF rendering run strictly in memory inside your browser tab.
- Downloaded files are created locally using browser `Blob` URLs.
- Print/PDF uses your browser's native print engine inside a local sandboxed iframe.

## 3. Permissions Used
- **`storage`**: Saves your local UI preferences only (collapsed rail state, light/dark theme choice, and default export toggles) using `chrome.storage.local`. Nothing is synced or sent to external servers.
- **`activeTab`**: Lets the TurnPack popup read the active tab's status (platform name, turn count, integrity state) and send user-initiated actions (`Toggle Rail`, `Scan All`, `Open Export`) only when you click the extension icon.
- **Content script hosts (`chatgpt.com`, `chat.openai.com`, `claude.ai`, `gemini.google.com`, `chat.deepseek.com`)**: Attaches the collapsible outline navigator strictly on supported AI chat pages.

## 4. Network Requests
The TurnPack extension makes **zero external network requests**.

## 5. Contact
For privacy questions or bug reports, open an issue on [GitHub Issues](https://github.com/GingerLessowo/turnpack-site/issues) or contact the developer via the [Chrome Web Store listing](https://chromewebstore.google.com/detail/alldpedpiiohceboddgngjigibplofhl).
