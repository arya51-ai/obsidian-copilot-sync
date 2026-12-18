# obsidian-copilot-sync

obsidian-copilot-sync converts exported GitHub Copilot Chat JSON files into markdown notes in an Obsidian vault.

The script is pure Python and uses no third-party packages. You export each chat from VS Code, then point the script at that folder.

## What you need

- Python 3 (stdlib only)
- Copilot Chat sessions exported from VS Code as `.json`
- An Obsidian vault path

## Run

1. In VS Code, open the Copilot Chat panel, click `...`, choose Export Chat, and save the file as `.json` in a folder such as `~/copilot-exports`. Repeat for each session you want in the vault.

2. Clone the repo.

```bash
git clone https://github.com/arya51-ai/obsidian-copilot-sync.git
cd obsidian-copilot-sync
```

3. Edit the top of `sync.py`.

```python
VAULT              = Path.home() / "MyVault"        # your Obsidian vault
COPILOT_EXPORT_DIR = Path.home() / "copilot-exports" # folder of exported .json files
```

4. Set the project list.

```python
PROJECTS = [
    {"label": "My App", "hub": None, "tag": "myapp",
     "kw": ["my app", "backend", "auth"]},
    {"label": "Work", "hub": None, "tag": "work",
     "kw": ["standup", "sprint", "ticket"]},
]
```

- `label` is the display name in the vault
- `hub` is an optional memory note to link (filename without `.md`), or `None`
- `tag` is the Obsidian tag used for filtering
- `kw` are the keywords for auto-classification (a title match scores 3x, a body match scores 1x)

5. Run the sync.

```bash
python3 sync.py
```

```
Vault: /Users/you/MyVault
Copilot: 12 exports scanned | 3 new/updated
Total notes: 12
```

## What a run produces

- One markdown note per exported session, filed by project and date
- A project label from keyword scoring, with no API calls
- Writes limited to new or changed exports
- Optional selective sync for sessions that contain `#vault`

Drop new exports into `COPILOT_EXPORT_DIR` and run sync again, or use the schedule below. Traffic is one way, from the export files into Obsidian.

The same vault can also be used by [obsidian-vault-sync](https://github.com/arya51-ai/obsidian-vault-sync). Claude notes are tagged `claude/conversation`. Copilot notes are tagged `copilot/conversation`.

## Auto-sync

### macOS (launchd)

```bash
cat > ~/Library/LaunchAgents/com.obsidian.copilot-sync.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.obsidian.copilot-sync</string>
    <key>ProgramArguments</key>
    <array>
        <string>python3</string>
        <string>/path/to/obsidian-copilot-sync/sync.py</string>
    </array>
    <key>StartInterval</key>
    <integer>1800</integer>
    <key>StandardErrorPath</key>
    <string>/tmp/copilot-vault-sync.err</string>
</dict>
</plist>
EOF
launchctl load ~/Library/LaunchAgents/com.obsidian.copilot-sync.plist
```

### Linux / cron

```bash
*/30 * * * * python3 /path/to/obsidian-copilot-sync/sync.py >> ~/.copilot-vault-sync.log 2>&1
```

## Selective sync

To keep only sessions you mark, include `#vault` anywhere in the conversation:

```python
# sync.py
SELECTIVE_MODE = True
VAULT_TAG      = "#vault"
```

Exports without the tag are tracked, so they are not re-checked unless they change. No note is written for them.

## Supported export formats

The reader handles two formats VS Code produces.

Format 1, VS Code Chat export (`requests` array):

```json
{
  "sessionId": "abc123",
  "title": "Fix auth bug",
  "requests": [
    {
      "message": {"text": "why is my JWT expiring early?"},
      "response": [{"value": "The issue is likely..."}]
    }
  ]
}
```

Format 2, raw message array (`role` and `content` pairs):

```json
[
  {"role": "user", "content": "why is my JWT expiring early?"},
  {"role": "assistant", "content": "The issue is likely..."}
]
```

If an export matches neither shape, open an issue with a redacted sample. JetBrains and other IDEs use a different export layout, so they are outside this reader.

## Vault structure

```
MyVault/
├── Home.md
├── Conversations/
│   ├── _Index.md
│   ├── 2025-06/
│   │   └── 2025-06-15 - Fix auth bug.md
│   └── 2025-07/
│       └── 2025-07-01 - Refactor API layer.md
└── .sync/
    └── manifest.json
```

## Troubleshooting

**"No .json files in COPILOT_EXPORT_DIR".** Export from VS Code as `.json`, not markdown. The export action is in the `...` menu at the top of the Copilot Chat panel.

**"Unrecognized format".** Open an issue and paste a redacted sample of the JSON. The reader currently accepts the two shapes above.

## License

MIT
