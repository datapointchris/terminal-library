---
tags: [tmux, ssh, remote, nested, multiplexer]
---

# tmux nested over SSH — local panes + a persistent remote session

Nest **only when the remote session must survive a disconnect** (SSH drops → plain
shell dies, tmux session keeps running → `tmux attach` to resume). For pane layout
alone, split in local tmux and SSH plainly — no remote tmux, no nesting.

```text
Local tmux (prefix C-Space)
├── pane 1 → ssh remote → tmux attach   # nested: survives disconnect
└── pane 2 → local shell / filesystem   # plain local pane
```

## The local tmux wins a single prefix press, and the remote needs it twice

Both tmux servers grab the prefix (this config: `C-Space`). **Outer (local) wins a
single press. Inner (remote) needs the prefix twice** — the second is passed through
by `bind C-Space send-prefix` (already set in tmux.conf). The local tmux also takes
every prefix-free key, such as `M-n` and `M-p`. No double press forwards those. F12
below forwards both kinds.

| Command…            | Keys                  | Example (split)      |
| ------------------- | --------------------- | -------------------- |
| Outer (local) tmux  | `C-Space` key         | `C-Space -`          |
| Inner (remote) tmux | `C-Space C-Space` key | `C-Space C-Space -`  |
| Detach remote       | `C-Space C-Space d`   | remote keeps running |
| Detach local        | `C-Space d`           | —                    |

## Auto-color — ssh panes get a red border (host-side, already implemented)

The **local** tmux detects when a pane is running ssh (`pane_current_command == ssh`)
and paints that pane's border the theme's `diagnostic_error` red with a `󰢹 SSH` badge.
It's a conditional in the theme-generated `pane-border-format` (see
`lib/generators/tmux.sh`), so switching themes re-derives the red.

- **Nothing is required on the remote** — detection is local, so a bare box with no
  tmux/theme (e.g. an LXC) still lights up red the moment you ssh into a pane.
- Per-pane: in a split, the ssh pane border is red while the local pane stays normal —
  both visible at once.
- No SSH needed to preview: run `ssh <host>` in any local pane and its border turns red.
- The remote host isn't shown (tmux can't read ssh's args reliably); the badge just
  says `SSH`. `pane-border-status top` (set in tmux.conf) keeps the border visible even
  for a single pane.

## F12 sends every key to the remote tmux, and F12 again takes them back

```tmux
# Already set in tmux.conf
bind -T root F12 set prefix None \; set key-table off \; set status off
bind -T off F12 set -u prefix \; set -u key-table \; set -u status
```

- The local session switches to the empty `off` key table with no prefix. Every key
  then reaches the pane, prefix-free ones such as `M-n` included, with a single press.
- The local status lines hide while it is on. The only status bar showing then belongs
  to the tmux taking your keys.
- It is set per session, so the other local sessions keep their bindings.
- The remote reads the same tmux.conf. Its F12 never fires, because the local `off`
  table catches the second press.

## Reconnect / expected behavior

```bash
ssh <host> -t 'tmux new -A -s main'   # attach to main if it exists, else create it
```

- Two status bars stack (outer above inner) until F12 hides the outer ones.
- Copy/scroll mode is per-tmux: `C-Space [` scrolls local, `C-Space C-Space [` remote.
- 256-color/RGB already forced by `default-terminal` + `terminal-features` in the conf.
