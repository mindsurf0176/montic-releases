# Montic Releases

Official signed and Apple-notarized release binaries for **Montic (몬틱)**.

- Homepage: https://montic-web.vercel.app
- Releases: https://github.com/mindsurf0176/montic-releases/releases

## Verification (macOS)

```bash
shasum -a 256 -c SHA256SUMS.txt
spctl -a -t open --context context:primary-signature -vv Montic-arm64.dmg
```
