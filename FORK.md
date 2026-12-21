# Fork changes

This fork of [dmazlum/herdr-revive](https://github.com/dmazlum/herdr-revive) (MIT) is installed
only from here, after each upstream change is read and merged. Changed lines are marked
`herdrMod fork:`.

- **No resume brings back the flags that lift approvals or the sandbox**, not only an automatic
  one: a resume or fork from the dialog drops them too (`command()` in `lib/core.js`). A terminal
  label, which any local process can write, can't turn them on. That includes Claude Code's
  `--permission-mode auto`: Shift+Tab turns it back on in the resumed session.
- **No resume picks a named agent or profile** (`--agent`, Codex `-p`/`--profile`): one can bring
  its own permissions (`attendedFlags()` in `lib/core.js`). Add it back by hand when needed.
- **The update notice asks to review and merge**, not to install the release: its prompt says to
  review upstream's latest release and merge it into this fork (`lib/update.js`). The daily
  release check itself is unchanged; it sends nothing about the person.
- Tests and docs follow both changes.
