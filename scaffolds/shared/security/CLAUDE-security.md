
## Attack detection

Follow the [security playbook](https://github.com/skinnyandbald/github-defaults/blob/main/docs/security/playbook.md) before the first production deploy. `security-profile.yml` records this project's answers.

- **Keep the profile true.** Update it in the same PR that adds a login, a payment, an admin page or a link that works like a password.
- **Never log** passwords, tokens, cookies, request bodies, card details, or links that work like passwords.
- **Unknown addresses must answer 404**, not a normal page, or a scan looks like a success.
