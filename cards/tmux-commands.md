---
tags: [tmux, multiplexer, keybindings]
---

# tmux keybindings — prefix = `Ctrl + Space`

## Panes

| prefix + \|       | split vertical          |
| prefix + -        | split horizontal        |
| Ctrl + ←↓↑→       | navigate panes (vim)    |
| Ctrl+Shift + ←↓↑→ | resize panes            |
| Ctrl + \          | last pane (vim)         |
| prefix + z        | zoom pane (fullscreen)  |
| prefix + x        | close pane (no confirm) |
| prefix + o        | cycle to next pane      |
| prefix + q        | show pane numbers       |
| Alt + { / }       | swap pane back / forward |
| prefix + ;        | toggle last pane        |
| prefix + m        | mark pane (for join)    |

The two arrow rows cross into Neovim. Ctrl+arrows move between tmux panes and
Neovim splits without knowing which side they land on — vim-tmux-navigator
handles the boundary. Ctrl+Shift+arrows resize both, and `tmux.conf` is what
forwards them: it checks whether the pane is running vim and sends the key on
when it is.

Ghostty binds `ctrl+shift+arrow_left/right` to tab switching by default, so the
Ghostty config unbinds both. Without that, resizing left or right silently
switches terminal tabs instead.

## Reshape (keeps history)

| prefix + !     | break pane → its own window                 |
| prefix + j     | tree editor: move panes, windows, sessions  |
| prefix + v     | layout: big main + stack                    |
| prefix + e     | layout: even split                          |
| prefix + g     | layout: tiled grid                          |
| prefix + Space | cycle layouts                               |

`prefix + j` opens tmux-tree-editor in a popup. Cut with `x` and paste with
`p` to join a window into another as panes, split a pane out as a window, or
move windows between sessions; `q` shows the plan and `y` applies it. Its keys
are on `tmux-tree-editor`.

## Windows

| Alt + n / p    | previous / next window         |
| prefix + c     | new window                     |
| prefix + k     | kill window (asks first)       |
| prefix + W     | rebuild as monitor (asks)      |
| prefix + 0-9   | select by number               |
| prefix + ,     | rename window                  |
| prefix + { / } | swap window left / right       |
| prefix + .     | move window to another session |
| prefix + f     | find window in this session    |

Hold Alt and tap to move several at once. Direction is where the key sits, not
what it stands for: `n` is left of `p`, so Alt+n goes left. This is the reverse
of tmux's stock `prefix n` / `prefix p`. Here those two keys open the pane that
needs you and the PR board.

## Sessions

A session is a unit of work — an initiative, not a repo. Its windows are the
places you touch to do it, often different repos, each named for the activity
rather than the directory. Sessions are on the top status line, the focused
session's windows on the second.

| Alt + , / .     | previous / next session          |
| prefix + < / >  | move session left / right        |
| prefix + A / E  | move session to front / end      |
| Alt + o         | last session                     |
| Alt + t         | new session                      |
| prefix + K      | kill session (asks first)        |
| prefix + T      | promote window → its own session |
| prefix + w      | find a window in ANY session     |
| prefix + n      | pane that has needed you longest |
| prefix + N      | dismiss this window's red dot    |
| prefix + s      | session tree (tmux choose-tree)  |
| prefix + L      | last session                     |
| prefix + d      | detach                           |
| prefix + $      | rename session                   |
| prefix + Ctrl-s | resurrect save                   |
| prefix + Ctrl-r | resurrect restore                |

Both focus axes sit on one modifier and one hand: windows on `Alt + n / p`,
sessions on the two keys below them.

Reordering is ranked by how often each level gets moved. Panes move most, so
they take the root chord `Alt + { / }`. Windows take the prefix braces that
stock tmux gave swap-pane. Sessions move least and take `prefix < / >`.

Every window and session reorder key is in the prefix table, so none is marked
Linux. AeroSpace can only claim a root chord. Its `alt-h`, `alt-l`, `alt-a` and
`alt-e` never collide with a prefix key.

Front and end get their own keys because reordering is not free: there is no
swap-session in tmux and session ids never change, so a move rebuilds sessions
to reassign them. Crossing the list is one rebuild pass on `a`/`e` against one
per step on `h`/`l`. Windows and panes are carried across intact.

## Copy mode

| prefix + [ | enter copy mode (vi) |
| prefix + P | paste buffer         |
| prefix + y | copy command         |
| prefix + Y | copy directory       |
| v          | begin selection      |
| Ctrl-v     | rectangle toggle     |
| y          | yank selection       |

## Sidebar tree

| prefix + Backspace | tree + focus (quick tree) |
| prefix + Tab       | tree, no focus            |

## Popups & tools

| prefix + t | this reference            |
| prefix + a | Claude popup              |
| prefix + p | PR board, or back from it |

## General

| prefix + R | reload config                             |
| prefix + : | command prompt                            |
| prefix + I | install plugins (TPM)                     |
| prefix + U | update plugins (TPM)                      |
| F12        | all keys to a nested tmux, F12 again back |
