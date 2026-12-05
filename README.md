# echomemo-legal — GitHub Pages source

Static legal/support pages referenced by the app (`ios/EchoMemo/App/AppLinks.swift`):

| App URL | File |
|---|---|
| https://mixdavid.github.io/echomemo-legal/ | `index.html` (support) |
| https://mixdavid.github.io/echomemo-legal/privacy | `privacy.html` |
| https://mixdavid.github.io/echomemo-legal/terms | `terms.html` (EULA) |

GitHub Pages serves `privacy.html` at the extension-less path `/privacy` automatically.

## Publish (once, after creating the empty public repo `mixdavid/echomemo-legal`)

```bash
gh auth login   # one-time, if not logged in
gh repo create mixdavid/echomemo-legal --public --source EchoMemo/legal --push
gh api -X POST repos/mixdavid/echomemo-legal/pages -f 'source[branch]=main' -f 'source[path]=/'
```

Then verify (Pages takes ~1 minute to build):

```bash
for p in "" privacy terms; do curl -s -o /dev/null -w "%{http_code} /$p\n" "https://mixdavid.github.io/echomemo-legal/$p"; done
```

All three must return `200`.
