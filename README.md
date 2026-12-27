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

3. On `main`, add a ruleset that requires a pull request before merging. On a free GitHub plan, that rule is available when the repository is public.
4. Add the Actions secrets below.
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

In the new repository, open **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
| --- | --- |
| `SFTP_USERNAME` | Hostinger SSH username |
| `SFTP_REMOTE_PATH` | Full path ending in `public_html/projects/YOUR-FOLDER` |
| `SFTP_PRIVATE_KEY` | Deploy private key, including the BEGIN/END lines |
| `SFTP_PASSWORD` | Only if you are not using a key. The SSH password from SSH Access |
| `SFTP_HOST` | Optional. Defaults to `ftp.niklouch.com` |
| `SFTP_PORT` | Optional. Defaults to `65002` |

Secrets and the pull-request rule are not copied from the template. Add them on each new repository. This template repository does not publish a site of its own.

Do not paste secret values into chat or commit them.

## Local preview

```bash
python3 -m http.server 43187 --bind 127.0.0.1 --directory site
```

Then open `http://127.0.0.1:43187/`.
