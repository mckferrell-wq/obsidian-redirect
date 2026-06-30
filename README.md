# obsidian-redirect

A one-file static redirect that forwards an `https://` link to an `obsidian://open?...` deep link.

## Why
Google Tasks (and most task apps) only render `http(s)://` URLs as clickable links — a raw
`obsidian://` URL stays plain text. This page is an `https` shim so the link is tappable: click it,
it forwards you into the Obsidian app (desktop or mobile).

## How it works
The Obsidian target rides entirely in the URL **fragment** (after `#`), e.g.:

```
https://<user>.github.io/obsidian-redirect/#<vault>/<url-encoded-vault-path>
```

`index.html` reads `location.hash`, splits the vault from the file path on the first `/`, and
`location.replace(...)`s to `obsidian://open?vault=<vault>&file=<path>`.

The fragment is **never sent to the server**, so no note path is logged here. The page contains
nothing vault-specific — it only forwards whatever fragment it is handed. Used by
`automation/gtasks_sync.py` in the CPO-System vault (config key `link_redirect_base`).
