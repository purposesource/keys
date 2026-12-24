# Purpose Source signing keys: a signed copy

A copy of the public keys that check the signatures on Purpose Source certificates, as published at <https://api.purposesource.org/jwks.json>. It is kept apart from our websites, so that a key changed on our sites alone shows up as a difference anyone can see.

## What is in here

- `jwks.json`: the key set, current and retired keys.
- `allowed_signers`: the personal signing keys of the Association's two administrators.
- `ceremonies/`: the witnessed record of each key ceremony. The first key, `psn-prod-2026-1`, was made before the first ceremony and never signed anything.
- `tools/ceremony-thumbprint.py`: prints a key's fingerprint, as read out at a ceremony. It reads one key: the vault's answer, or one entry of `keys` in `jwks.json`. Python standard library only.

Every change is a pull request signed by one administrator and approved by the other. GitHub refuses unsigned commits, force-pushes and deletion here, and [Software Heritage](https://www.softwareheritage.org/) archives each change.

## Check it yourself

You need git, curl and python3. On Windows, use Git Bash.

```sh
git clone https://github.com/purposesource/keys && cd keys &&
git config gpg.ssh.allowedSignersFile allowed_signers &&
git --no-pager log --show-signature &&
curl -fsS https://api.purposesource.org/jwks.json -o live.json &&
python3 - <<'PY'
import json
def keys(name): return json.load(open(name))['keys']
signed = keys('jwks.json')
assert signed, 'jwks.json holds no key'
same = keys('live.json') == signed
print('the published keys match the signed copy' if same else 'NOT THE SAME KEYS')
PY
```

Each of our own commits must show `Good "git" signature`.

The merge commits are signed by GitHub itself, so git says "Can't check signature" (or, on a computer without GnuPG, "cannot run gpg") for them unless you import GitHub's key (<https://github.com/web-flow.gpg>). This copy shows whether the keys our sites serve are the ones our administrators put here. It does not show how a private key was made: that is the witnessed record in `ceremonies/`. How to verify a certificate with these keys is on [Verify a certificate offline](https://purposesource.org/docs/verify).

## Related

[purposesource.org](https://purposesource.org) · [The licence](https://purposesource.org/license) · [The registry](https://purposesource.org/registry) · [Keys and the transparency log](https://purposesource.org/trust/keys) · [Specification](https://github.com/purposesource/spec)

---

Kept by the [Purpose Source Association](https://purposesource.org/about), Switzerland. If something here is wrong or unclear, please open an issue. For a security hole, write to security@purposesource.org instead.
