[English](README.md) | [Tiếng Việt](README.vi.md)

# Single-Agent Skills

Legacy compatibility package for StateM-only installs.

## Provenance

Engineering adaptation informed by [StateM at the supported commit](https://github.com/henryqin1997/statem/tree/8c3309ad3e7b265e23a4db011ff98c5f6a132bd8), the [StateM paper](https://arxiv.org/abs/2608.15089), and [Statecharts](https://doi.org/10.1016/0167-6423%2887%2990035-9). This README is not installed as skill context.

New users should use the canonical [StateM Single Agent](https://github.com/blavkgokuvnn/statem-single-agent) repository. This repository remains available so existing installations can migrate without a history rewrite.

## Existing installations

~~~text
codex plugin marketplace upgrade single-agent-skills
codex plugin add single-agent-skills@single-agent-skills
~~~

Do not install this legacy copy beside the standalone repository or [Portable Agent Skills](https://github.com/blavkgokuvnn/portable-agent-skills).

## Remove

~~~text
codex plugin remove single-agent-skills@single-agent-skills
codex plugin marketplace remove single-agent-skills
~~~

MIT licensed. StateM is an external Apache-2.0 dependency and is not bundled. Keep local .statem/ state untracked.
