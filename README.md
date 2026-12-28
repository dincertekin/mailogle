<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
  <img src="images/logo-light.svg" alt="mailogle" width="420">
</picture>

**Find out where an email address has an account.**

[![license: MIT](https://img.shields.io/badge/license-MIT-111827)](LICENSE)
![Python 3.13+](https://img.shields.io/badge/python-3.13%2B-111827?logo=python)

[Install](#install) · [Usage](#usage) · [Supported sites](#supported-sites) · [Contributing](#contributing)

</div>

Give mailogle an email address and it checks 13 sites in parallel, without
logging in to any of them. It also looks the address up in HudsonRock's
database of infostealer leaks.

![mailogle scanning test@gmail.com and printing a table of results](images/demo.gif?v=2)

> [!IMPORTANT]
> mailogle is for OSINT research, security assessments and checking your own
> footprint. Only scan addresses you're authorized to investigate.

## Install

You need Python 3.13 or newer.

```bash
git clone https://github.com/dincertekin/mailogle.git
cd mailogle
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

If you use Poetry, run `poetry install` instead of the last two lines and put
`poetry run` in front of the commands below.

## Usage

Run it from the project folder. It asks you to confirm the address before it
scans.

```bash
python mailogle.py someone@example.com              # check every site
python mailogle.py -m github someone@example.com    # check one site
python mailogle.py -o json someone@example.com      # also save the results
python mailogle.py -l                               # list the module names
```

| Option | What it does |
|---|---|
| `-m`, `--module <name>` | Check one site only, using a name from `-l` |
| `-o`, `--output json\|csv` | Save the results in the current folder |
| `-l`, `--list-modules` | List the available modules and exit |
| `-h`, `--help` | Show the help text |

### Reading the results

| Status | Meaning |
|---|---|
| `[+] Found` | The address has an account there. For HudsonRock, it appears in an infostealer leak. |
| `[-] Not found` | The site reports no account for the address. |
| `[!] Error` | The check couldn't finish, so it tells you nothing either way. The Notes column says why. |

Errors are normal. Sites rate-limit, block some IP addresses and change their
sign-up pages without notice. If one site fails every time, its module probably
needs an update, so please
[open an issue](https://github.com/dincertekin/mailogle/issues).

### Saved results

`-o json` writes a file named after the address, such as
`someone_example_com_results.json`:

```json
{
  "email": "someone@example.com",
  "results": [
    { "module": "Gravatar", "found": true, "detail": null },
    { "module": "Spotify", "found": false, "detail": null },
    { "module": "Instagram", "found": null, "detail": "Rate limited. Try again later." }
  ]
}
```

`found` is `null` when the check ended in an error. `-o csv` saves the same
`module`, `found` and `detail` fields as columns.

## Supported sites

Each check probes a public endpoint that reveals whether an email is registered,
without ever logging in. The method is the flow it borrows that signal from.

| Site | Method |
|---|---|
| Amazon | Login page |
| Apple TV | Login (Apple ID) |
| Facebook | Password recovery |
| GitHub | Sign-up |
| Gravatar | Avatar lookup |
| Instagram | Sign-up |
| MyFitnessPal | Sign-up |
| Netflix | Sign-up |
| Pinterest | Sign-up |
| Snapchat | Account lookup |
| Spotify | Sign-up |
| WordPress | Sign-up |
| X | Sign-up |
| HudsonRock | Infostealer-leak database |

## Contributing

New sites and fixes for broken ones are very welcome.

Each site is one small file in [`modules/`](modules). To add one:

1. Copy [`modules/_template.py`](modules/_template.py) to `modules/<site>.py`.
2. Rename the class, set `name`, and write `check()`. End it with
   `self.report(True)`, `self.report(False)` or `self.error("why")`.
3. Try it with `python mailogle.py -m <classname> you@example.com`, using the
   class name in lowercase. New modules are picked up automatically.
4. Add a test in [`tests/`](tests) and run the suite:

   ```bash
   pip install -r requirements-dev.txt
   pytest
   ```

Commit messages follow
[Conventional Commits](https://www.conventionalcommits.org), for example
`feat(modules): add Reddit` or `fix(amazon): update sign-in form parsing`.

## Credits

Inspired by [holehe](https://github.com/megadose/holehe). Released under the
[MIT License](LICENSE).
