# runtime-python

A Cojudge runtime plugin: run Python locally without Docker, using a portable
CPython 3.11 build from [python-build-standalone](https://github.com/astral-sh/python-build-standalone).

```bash
cojudge plugin install cojudge/runtime-python
```

Checking answers on problems also needs the grader (`cojudge/runtime-java`),
which is installed alongside. The Playground works without it.

CPython is downloaded at install time (pinned, sha256-verified); this repo
only holds the manifest.
