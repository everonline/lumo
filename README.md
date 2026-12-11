# lumo

Personal [Scoop](https://scoop.sh) bucket for Proton's Lumo apps. Nothing is rehosted: the manifests point at Proton's own
downloads (`lumo.protondownload.com`) and a daily GitHub Action bumps versions and hashes.

| App | What |
| --- | --- |
| `lumo` | Lumo desktop app (portable, extracted from Proton's signed MSI; registers `proton-lumo://` for browser login) |
| `lumo-code` | Lumo Code CLI (`lumo.exe`) |

```powershell
scoop bucket add lumo https://github.com/everonline/lumo
scoop install lumo/lumo
scoop install lumo/lumo-code
```

Update with `scoop update lumo lumo-code`; decline the desktop app's own update prompt.
