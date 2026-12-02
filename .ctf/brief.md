## Your accounts

| Service | Where | Username | Password | What you can do |
| --- | --- | --- | --- | --- |
| Gitea | `gitea` machine, web port | `cheshire` | `cheshire` | Read the public `Wonderland/caterpillar`, fork it, open pull requests. No push to Wonderland's repository |

`cheshire` is a Gitea account only: it doesn't exist in Jenkins (the `jenkins` machine). The
machines' addresses are on the lab page once the lab is running.

The repository is public, so it clones without an account:

```
git clone http://<gitea address>/Wonderland/caterpillar.git
```
