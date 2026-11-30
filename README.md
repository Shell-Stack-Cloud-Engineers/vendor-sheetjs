# vendor-sheetjs

Unmodified copies of [SheetJS](https://sheetjs.com) (the `xlsx` library) for Forta's Supabase edge functions. SheetJS no longer publishes to npm, and npm/esm.sh stop at the vulnerable 0.18.5; Deno allows imports from `raw.githubusercontent.com` by default, so the functions import these files pinned to a commit of this repository.

**Rules**
- Files are copied byte for byte from the official tarball; never edited.
- One directory per version. A new version is a new directory in a new commit; the importer bumps the commit SHA.
- Licence: Apache-2.0 (`LICENSE`, from the tarball).

## 0.20.3

Source: `https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz`
Tarball integrity (as in Forta's `package-lock.json`): `sha512-oLDq3jw7AcLqKWH2AhCpVTZl8mf6X2YReP+Neh0SJUzV/BdZYjth94tG5toiMB1PPrYtxOCfaoUCkvtuH+3AJA==`

| file | from tarball | sha256 |
|---|---|---|
| `0.20.3/xlsx.mjs` | `package/xlsx.mjs` | `1a0fb062ee9781b13f6687371b202aaefc53b6ce55b530c027e01f9c087b77db` |
| `0.20.3/xlsx.d.ts` | `package/types/index.d.ts` | `191e4e6aceae3602aa3a1e9a6bc0e98821d6d5fb787e2bc16e250439482bddb6` |

Check: `curl -sL <tarball> | tar -xzO package/xlsx.mjs | sha256sum`
