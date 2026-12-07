# pnpm 12.22+ drops a git dependency's optional peer on `pnpm update`

`git-pkg` is a dummy package made only for this report. It lives on the [`git-pkg` branch](https://github.com/shahmir-oscilar/pnpm-git-optional-peer-repro/tree/git-pkg), and its one dependency is an optional peer on `is-number`. Besides this README, this branch holds a `package.json` that depends on `git-pkg` and `is-number`, and a `pnpm-lock.yaml` written by pnpm 12.21.0.

## Steps

```sh
git clone https://github.com/shahmir-oscilar/pnpm-git-optional-peer-repro
cd pnpm-git-optional-peer-repro
npx pnpm@12.22.0 update ms --lockfile-only
git diff pnpm-lock.yaml
```

## Expected

Only the `ms` specifier changes. This is the diff `npx pnpm@12.21.0 update ms --lockfile-only` produces:

```diff
       ms:
-        specifier: ^2.1.0
+        specifier: ^2.1.3
         version: 2.1.3
```

## Actual

pnpm 12.22.0 through 12.27.0 also rewrite `git-pkg`:

- its `packages` entry loses `peerDependencies` and `peerDependenciesMeta`
- its version and snapshot key lose the `(is-number@7.0.0)` suffix
- `is-number` stays under the snapshot's `optionalDependencies`, now as a plain dependency

```diff
       git-pkg:
         specifier: github:shahmir-oscilar/pnpm-git-optional-peer-repro#git-pkg
-        version: https://codeload.github.com/.../cd1729577e7e55742b64ffd5775beaa51a6a6948(is-number@7.0.0)
+        version: https://codeload.github.com/.../cd1729577e7e55742b64ffd5775beaa51a6a6948
...
   git-pkg@https://codeload.github.com/.../cd1729577e7e55742b64ffd5775beaa51a6a6948:
     resolution: {gitHosted: true, integrity: ..., tarball: ...}
     version: 1.0.0
-    peerDependencies:
-      is-number: ^7.0.0
-    peerDependenciesMeta:
-      is-number:
-        optional: true
```

## Notes

- Any `pnpm update <name>` triggers it, even for a package unrelated to `git-pkg`.
- `pnpm install` leaves the lockfile unchanged.
- `pnpm install --lockfile-only --fix-lockfile` restores the peer.
- A `git+file://` dependency (`resolution: {type: git}`) drops the peer the same way.
