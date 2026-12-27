<div align="center">
  <h1>Medium Markdown</h1>
  <p><strong>Write in Markdown. Publish in style.</strong></p>
  <p>A lightweight Chrome extension that turns Markdown into rich text directly in the Medium story editor.</p>
  <img alt="Version 1.1.1" src="https://img.shields.io/badge/version-1.1.1-116348?style=flat-square">
  <img alt="Manifest V3" src="https://img.shields.io/badge/Manifest-V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white">
  <img alt="Chrome 111+" src="https://img.shields.io/badge/Chrome-111%2B-4285F4?style=flat-square">
  <img alt="Local processing" src="https://img.shields.io/badge/processing-local-116348?style=flat-square">
  <br><br>
  <a href="#installation">Installation</a> · <a href="#how-it-works">How it works</a> · <a href="#supported-markdown">Markdown support</a> · <a href="#privacy">Privacy</a>
</div>

---

## Why Medium Markdown?

Writing a technical article in Markdown is easy. Rebuilding every heading, list, code block, and emphasis mark in a visual editor is not.

**Medium Markdown** brings your Markdown workflow to Medium, with a formatting preview and a one-click conversion that keeps you in your draft. No external conversion service or AI API is required.

## Features

| Feature | What it does |
| :--- | :--- |
| **Format selection** | Select Markdown in your draft and apply rich-text formatting in one click. |
| **Live preview** | Review the converted text before changing your draft. |
| **Automatic paste formatting** | Paste Markdown into the story editor to convert supported syntax. |
| **Format as you type** | Convert supported Markdown when pressing Enter. |
| **Formatted clipboard** | Copy the rich-text result and paste it into your draft as a fallback. |
| **Local processing** | The Markdown parser is bundled with the extension; no backend is required. |

## Installation

> [!NOTE]
> Chrome Web Store availability has not been confirmed. You can install the unpacked extension directly from this repository.

1. Download this repository via **Code → Download ZIP**, then extract it, or clone it:

   ```bash
   git clone https://github.com/syrex1013/MediumMarkdown.git
   ```

2. Restore the original extension icons if the PNG files are absent:

   ```bash
   python3 restore-icons.py
   ```

3. Open `chrome://extensions` in Google Chrome (version 111 or newer).
4. Enable **Developer mode**.
5. Click **Load unpacked** and select the `MediumMarkdown` folder containing `manifest.json`.
6. Pin the extension to your toolbar if desired.

No dependency installation is required. The asset restoration script uses only Python’s standard library and recreates the original PNG files byte-for-byte.

## How it works

### Format an existing selection

1. Open a [new Medium story](https://medium.com/new-story) or edit an existing draft.
2. Select the Markdown text you want to format.
3. Click the **Medium Markdown** toolbar icon to see the preview.
4. Click **Format selection** to apply the result, or **Copy formatted** to paste it yourself.

### Paste and type

Paste Markdown into the editor or type it directly and press Enter. Supported syntax is converted automatically inside the story editor. Use your browser's plain-text paste shortcut if you want to keep raw Markdown.

### Example

**Input**

```markdown
## A better writing workflow

Write **once** and format without extra clicks.

- Draft in Markdown
- Preview the result
- Apply the formatting

> Focus on the story, not the toolbar.

`console.log("Hello, Medium!");`
```

**Formatted output (illustrative)**

### A better writing workflow

Write **once** and format without extra clicks.

- Draft in Markdown
- Preview the result
- Apply the formatting

> Focus on the story, not the toolbar.

`console.log("Hello, Medium!");`

## Supported Markdown

| Syntax | Result |
| :--- | :--- |
| `# Heading`, `## Heading` | Medium-compatible headings |
| `**bold**`, `*italic*`, `~~strike~~` | Inline emphasis and strikethrough |
| `- item`, `1. item` | Bullet and numbered lists |
| `> quote` | Blockquotes |
| Inline code and fenced code blocks | Code formatting |
| `[text](https://example.com)` | Links |
| `---` | Horizontal rule |
| Markdown tables | Text-based rows |
| Markdown image syntax | Links, rather than embedded images |

The extension is designed for Medium's supported rich-text format, not a fully general Markdown renderer. Medium's editor may normalize or limit some styles. Always review the formatted draft before publishing.

## Project structure

```text
MediumMarkdown/
├── manifest.json             # Manifest V3 configuration
├── content.js                # Automatic formatting and editor integration
├── selection.js              # Selection handling and formatting actions
├── popup.html                # Toolbar popup
├── popup.css                 # Popup styles
├── popup.js                  # Preview and clipboard workflow
├── restore-icons.py          # Restores original PNG assets
├── icon16.png                # Generated if absent
├── icon32.png
├── icon128.png
├── privacy-policy.html
└── THIRD-PARTY-NOTICES.txt   # Bundled dependency notices
```

## Privacy

Medium Markdown processes draft text locally to format it. The supplied version does not use a developer-operated backend or analytics service. The extension requests access to `medium.com` and the `scripting` permission for its story-editor functionality. Read the [privacy policy](privacy-policy.html) for more information.

## Troubleshooting

- **No Markdown found:** Select text containing Markdown syntax, such as `**bold**` or a heading.
- **Cannot connect to the draft:** Confirm Medium site access and refresh the draft after saving your work.
- **Selection contains media:** Select text on either side of images or embeds separately.
- **Formatting could not be confirmed:** Check the draft, then use **Copy formatted** and paste the result if needed.

## Reporting issues

Please include your Chrome version, extension version, a minimal fictional Markdown example, and the expected and actual output. Never include confidential drafts or account information in issue reports.

## About

Built by **Adrian Dacka** · [ThreatVector](https://threatvector.tech)

Medium Markdown is an independent project and is not affiliated with Medium. Bundled third-party components retain their respective licenses; see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). No project-wide open-source license has been selected yet.
