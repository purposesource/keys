# Purpose Source signing keys: a signed copy

A copy of the public keys that check the signatures on Purpose Source certificates, as published at <https://api.purposesource.org/jwks.json>. It is kept apart from our websites, so that a key changed on our sites alone shows up as a difference anyone can see.

## What is in here

- `jwks.json`: the key set, current and retired keys.
- `allowed_signers`: the personal signing keys of the Association's two administrators.
- `ceremonies/`: the witnessed record of each key ceremony.
- `tools/ceremony-thumbprint.py`: prints a key's fingerprint, as read out at a ceremony. Python standard library only.

Every change is a pull request signed by one administrator and approved by the other. GitHub refuses unsigned commits, force-pushes and deletion here, and [Software Heritage](https://www.softwareheritage.org/) archives each change.

## Check it yourself

You need git, curl and jq.

```sh
git clone https://github.com/purposesource/keys && cd keys
git config gpg.ssh.allowedSignersFile allowed_signers
git log --show-signature      # each of our commits: Good "git" signature
curl -s https://api.purposesource.org/jwks.json | jq -S .keys > live.json
jq -S .keys jwks.json | diff - live.json && echo "the published keys match the signed copy"
```

The merge commits are signed by GitHub itself, so git says "Can't check signature" for them unless you import GitHub's key (<https://github.com/web-flow.gpg>). This copy shows whether the keys our sites serve are the ones our administrators put here. It does not show how a private key was made: that is the witnessed record in `ceremonies/`. How to verify a certificate with these keys is on [Verify a certificate offline](https://purposesource.org/docs/verify).

## Related

[purposesource.org](https://purposesource.org) · [The licence](https://purposesource.org/license) · [The registry](https://purposesource.org/registry) · [Keys and the transparency log](https://purposesource.org/trust/keys) · [Specification](https://github.com/purposesource/spec)

---

Kept by the [Purpose Source Association](https://purposesource.org/about), Switzerland. If something here is wrong or unclear, please open an issue.
