## Your accounts

| Service | Username | Password |
| --- | --- | --- |
| Gitea | `cheshire` | `cheshire` |
| Jenkins | — | — |

`cheshire` is a Gitea account with no write access to `Wonderland/caterpillar`; it doesn't exist
in Jenkins, which you don't start with. The machines' addresses (`gitea`, `jenkins`) are on the
lab page once it's running.

The repository is public, so it clones without an account:

```
git clone http://<gitea address>/Wonderland/caterpillar.git
```
