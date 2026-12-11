# Personal Preferences

- Always verify links using `web_fetch` (or equivalent) to ensure they do not return a 404 before sharing them with the user.

# Python

Use uv exclusively for Python package management.

Use inline deps for Python files as given in
https://docs.astral.sh/uv/guides/scripts/#declaring-script-dependencies

e.g. `example.py`

```python
# /// script
# dependencies = [
#   "requests<3",
#   "rich",
# ]
# ///

import requests
from rich.pretty import pprint

resp = requests.get("https://peps.python.org/api/peps.json")
data = resp.json()
pprint([(k, v["title"]) for k, v in data.items()][:10])
```

Exception: when working in a Python package with a `pyproject.toml`

# Media

Use `gemini-api` for media creation (https://github.com/google-gemini/gemini-skills/blob/main/skills/gemini-api-cli/SKILL.md)
