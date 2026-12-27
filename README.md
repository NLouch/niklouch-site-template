# niklouch.com site template

Starter repository for a site on [niklouch.com](https://niklouch.com).

Work happens on `development`. A pull request into `main` is what publishes. Merging that pull request uploads `site/` to one Hostinger folder under `public_html/projects/`.

## Start a new site

1. On GitHub, open [NLouch/niklouch-site-template](https://github.com/NLouch/niklouch-site-template) and choose **Use this template**. Leave **Include all branches** unticked, so the new repository starts from `main` only.
2. Clone the new repository and create the working branch from `main`:

   ```bash
   git checkout -b development
   git push -u origin development
   ```

3. Import the pull-request ruleset from [`rulesets/pull-to-main.json`](rulesets/pull-to-main.json). On a free GitHub plan, rulesets are available when the repository is public.
4. Add the Actions secrets listed in [`secrets.example`](secrets.example).
5. Replace `site/index.html` on `development`, open a pull request into `main`, and merge it.

## Hostinger folder

Create one folder per site, for example `public_html/projects/chronicle`.

The deploy refuses any path that is not exactly one folder under `public_html/projects/`. The site root and the WordPress blog are left alone.

Typical full values for `SFTP_REMOTE_PATH`:

- `domains/niklouch.com/public_html/projects/YOUR-FOLDER`
- `/home/YOUR_USERNAME/domains/niklouch.com/public_html/projects/YOUR-FOLDER`

The public address is then `https://niklouch.com/projects/YOUR-FOLDER/`.

## One-time Hostinger setup

1. In hPanel, open the niklouch.com website and enable **Advanced → SSH Access**. Shared hosting uses port **65002**.
2. Use the username shown on that SSH Access page. An extra FTP account often cannot log in over SSH.
3. Prefer a dedicated deploy key:

   ```bash
   ssh-keygen -t ed25519 -f hostinger-deploy -C "github-actions-deploy" -N ""
   ```

   Add `hostinger-deploy.pub` under **SSH Access → SSH keys**. Keep the private key for the GitHub secret below.

## GitHub secrets

[`secrets.example`](secrets.example) lists every secret name and a placeholder value. GitHub copies that file into each new repository. The real values are added on the new repository.

In the new repository, open **Settings → Secrets and variables → Actions** and add:

| Secret | Placeholder in `secrets.example` |
| --- | --- |
| `SFTP_USERNAME` | `YOUR_HOSTINGER_SSH_USERNAME` |
| `SFTP_REMOTE_PATH` | `domains/niklouch.com/public_html/projects/YOUR-FOLDER` |
| `SFTP_PRIVATE_KEY` | `PASTE_THE_DEPLOY_PRIVATE_KEY_INCLUDING_BEGIN_AND_END_LINES` |
| `SFTP_PASSWORD` | `ONLY_IF_YOU_ARE_NOT_USING_A_KEY` |
| `SFTP_HOST` | `ftp.niklouch.com` |
| `SFTP_PORT` | `65002` |

`SFTP_USERNAME` and `SFTP_REMOTE_PATH` are required, plus either `SFTP_PRIVATE_KEY` or `SFTP_PASSWORD`. `SFTP_HOST` and `SFTP_PORT` can stay unset, and the workflow uses the placeholder defaults.

## Pull to main ruleset

[`rulesets/pull-to-main.json`](rulesets/pull-to-main.json) is the same **Pull to main** ruleset used on the trial repository. GitHub copies that file into each new repository. The ruleset itself is imported on the new repository.

In the new repository:

1. Open **Settings → Rules → Rulesets**.
2. Choose **New ruleset → Import a ruleset**.
3. Select `rulesets/pull-to-main.json`.
4. Review it and click **Create**.

The ruleset targets `main`. Changes reach `main` through a pull request. Required approvals stay at 0, so you can merge your own pull request. Direct pushes, force pushes, and deletion of `main` are blocked.

This template repository does not publish a site of its own.

Do not paste secret values into chat or commit them.

## Local preview

```bash
python3 -m http.server 43187 --bind 127.0.0.1 --directory site
```

Then open `http://127.0.0.1:43187/`.
