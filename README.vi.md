[English](README.md) | [Tiếng Việt](README.vi.md)

# Skill cho một agent

Gói tương thích cũ dành cho bản cài chỉ có StateM.

## Nguồn gốc

Đây là bản điều chỉnh kỹ thuật dựa trên [StateM tại commit được hỗ trợ](https://github.com/henryqin1997/statem/tree/8c3309ad3e7b265e23a4db011ff98c5f6a132bd8), [paper StateM](https://arxiv.org/abs/2608.15089) và [Statecharts](https://doi.org/10.1016/0167-6423%2887%2990035-9). README này không được cài làm context của skill.

Người cài mới nên dùng repository chuẩn [StateM Single Agent](https://github.com/blavkgokuvnn/statem-single-agent). Repository này được giữ lại để bản cài cũ có thể chuyển đổi mà không viết lại lịch sử.

## Bản cài hiện có

~~~text
codex plugin marketplace upgrade single-agent-skills
codex plugin add single-agent-skills@single-agent-skills
~~~

Không cài bản legacy này cùng repository riêng hoặc [Portable Agent Skills](https://github.com/blavkgokuvnn/portable-agent-skills).

## Gỡ

~~~text
codex plugin remove single-agent-skills@single-agent-skills
codex plugin marketplace remove single-agent-skills
~~~

Giấy phép MIT. StateM là dependency Apache-2.0 bên ngoài và không được bundle. Hãy giữ state cục bộ .statem/ ở trạng thái untracked.
