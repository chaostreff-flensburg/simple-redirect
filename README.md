# simple-redirect

Redirects (301) every request to `REDIRECT_URL`, keeping the path.

```sh
docker compose up
```

Default: `https://chaos-stipendien.de`. To change it, set the `REDIRECT_URL` environment variable (no trailing slash), e.g. in Coolify.
