# AES256Afro Scoop bucket

```powershell
scoop bucket add aes256afro https://github.com/AES256Afro/scoop-bucket
scoop install aes256afro/winvulcheck
```

| App | What it is |
|---|---|
| `winvulcheck` | [WinVulCheck](https://github.com/AES256Afro/WinVulCheck): vulnerability, virus and malware check for one Windows PC, with a fix plan |

`scoop update winvulcheck` picks up new releases. The "Bucket" workflow installs every manifest on a GitHub Windows runner when it changes, and every 6 hours moves manifests to their latest GitHub release with Scoop's `checkver`, tests them and commits. Start it at once after a release with `gh workflow run bucket.yml -R AES256Afro/scoop-bucket`.

## License

MIT. See [LICENSE](LICENSE). Each app keeps its own license, linked from its row above.
