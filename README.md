# Keera documentation

User documentation for [Keera Gateway](https://github.com/bespinian/keera-gateway),
[Keera Chat](https://github.com/bespinian/keera-chat) and
[Keera Agents](https://github.com/bespinian/keera-agents), built with
[Zensical](https://zensical.org).

```sh
pip install -r requirements.txt
python scripts/api_reference.py   # write the API reference
python scripts/cli_reference.py   # write the CLI reference
zensical serve                    # preview at http://localhost:8000
zensical build                    # write the site to site/
npx prettier --write .            # format, as CI checks
```

The pages are in `docs/`, the navigation in `zensical.toml`. The two scripts
write the reference pages, which are not in Git; each script's docstring says
what it reads.
`.github/workflows/docs.yml` builds the site in strict mode on every pull
request and publishes it to <https://docs.keera.ch> on every push to `main`
and once a day.

The writing rules are in [AGENTS.md](AGENTS.md).
