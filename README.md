# Stasimo Deploy

A GitHub Action that deploys a built static site (Docusaurus, MkDocs, Hugo, plain HTML) to a WordPress site that runs the [Stasimo - Static Site Mount](https://github.com/wenisch-tech/wordpress-stasimo-static-site-mount) plugin. The site is then served at a path of your choice, between your theme's header and footer.

The action zips a folder and uploads it to the plugin's REST API. If the upload is refused, the live site keeps serving the previous build. Your own workflow does the build, because that differs per generator and needs the mount's URL as base path.

## Usage

```yaml
- uses: wenisch-tech/stasimo-deploy-action@v1
  with:
    url: ${{ vars.WP_URL }}                    # https://example.com
    user: ${{ secrets.WP_USER }}               # an administrator
    app-password: ${{ secrets.WP_APP_PASSWORD }}
    mount: my-project
    path: docs-site/build                      # folder with index.html
    prefix: solutions/my-project/docs          # optional: create or update the mount first
    preset: docusaurus
    trusted: 'true'
```

Full workflows: [Docusaurus](examples/docusaurus.yml), [MkDocs Material](examples/mkdocs.yml).

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `url` | yes | | Base URL of the WordPress site (https). |
| `user` | yes | | WordPress administrator user name. |
| `app-password` | yes | | Application Password of that user (use a secret). |
| `mount` | yes | | Mount name: lowercase letters, digits, hyphens. |
| `path` | yes | | Built site folder; must contain `index.html`. |
| `prefix` | no | | URL prefix. If set, the mount is created or updated before the deploy. Without it, existing mount settings stay untouched. |
| `preset` | no | `docusaurus` | With `prefix`: `docusaurus`, `mkdocs-material`, `generic`, ... |
| `trusted` | no | `false` | With `prefix`: let the pages run their JavaScript. Only for sites you built yourself. |
| `header-offset` | no | `0` | With `prefix`: height in px of the host theme's header. |
| `host-theme-key` | no | | With `prefix`: localStorage key of the host theme's light/dark choice. |
| `config` | no | `{}` | With `prefix`: extra mount settings as JSON. |

Output: `url`, the public URL of the mount.

With `prefix` the action sends all mount settings on every run, because the plugin resets omitted settings to their defaults. Settings you changed by hand in wp-admin are overwritten; leave `prefix` out if you want to manage them there.

## Requirements

- Stasimo - Static Site Mount 0.3 or newer on the WordPress site.
- An Application Password of an administrator (Users, Profile, Application Passwords).
- `jq`, `curl` and `zip` on the runner (all present on GitHub-hosted Ubuntu runners).

## Releases

Releases are automatic. Every change to `action.yml` on `main` creates the next semver tag from the commit messages (`feat:` is a minor, `feat!:` or `BREAKING CHANGE` a major, anything else a patch), publishes a GitHub release and moves the floating major tag (`v1`) to it. Pin `@v1` to get fixes automatically or `@v1.0.0` to stay fixed.

## License

MIT
