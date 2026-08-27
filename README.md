# Single-Agent Skills / Skill cho một agent

Version 2.0.0 contains one Codex skill: `statem-single-agent`, a minimal profile for durable task
phases. StateM core remains an external dependency and is not bundled or forked.

**Tiếng Việt:** Phiên bản 2.0.0 chứa một skill Codex: `statem-single-agent`, một profile tối giản để
duy trì các phase của task. StateM core vẫn là dependency bên ngoài, không được bundle hoặc fork.

Use it only for long local work with at least three substantial phases or durable mutable state that
may outlive context. Do not use it for short work, ordinary compaction, delegation, token metering,
or any surface that cannot run the pinned Python dependency and write `.statem/`.

**Tiếng Việt:** Chỉ dùng cho công việc cục bộ dài có ít nhất ba phase thực chất hoặc state bền có
thể tồn tại lâu hơn context. Không dùng cho việc ngắn, compaction thông thường, giao việc, đo token
hoặc môi trường không thể chạy dependency Python đã pin và ghi `.statem/`.

## Research & provenance / Nghiên cứu & nguồn gốc

This public profile is an engineering adaptation. Labels describe how each public source was used;
they do not claim that this prompt profile implements the full formalism or inherits research
results.

**Tiếng Việt:** Profile công khai này là một bản điều chỉnh kỹ thuật. Các nhãn mô tả cách từng nguồn
công khai được sử dụng; chúng không có nghĩa profile prompt này triển khai toàn bộ hệ hình hay thừa
hưởng kết quả nghiên cứu.

| Skill | Public research and project basis / Nền tảng nghiên cứu và dự án công khai | Evidence boundary / Giới hạn bằng chứng |
|---|---|---|
| `statem-single-agent` | [StateM at the supported commit](https://github.com/henryqin1997/statem/tree/8c3309ad3e7b265e23a4db011ff98c5f6a132bd8) — deep-read / đọc toàn văn; [StateM paper](https://arxiv.org/abs/2608.15089) — abstract-only / chỉ đọc tóm tắt; [Statecharts: A Visual Formalism for Complex Systems](https://doi.org/10.1016/0167-6423%2887%2990035-9) — project inspiration / cảm hứng dự án | Upstream supports checked durable transitions; the paper abstract provides limited conceptual context. This thin sequential profile neither forks StateM core nor implements Statecharts hierarchy, concurrency, or broadcast semantics.<br>**VN:** Upstream hỗ trợ chuyển trạng thái bền có kiểm tra; tóm tắt paper chỉ cung cấp bối cảnh khái niệm có giới hạn. Profile tuần tự mỏng này không fork StateM core và cũng không triển khai cấu trúc phân cấp, xử lý đồng thời hoặc ngữ nghĩa broadcast của Statecharts. |

This README is repository documentation outside the plugin source, so it is visible on the
repository front page but is not installed or loaded as skill context.

**Tiếng Việt:** README là tài liệu nằm ngoài nguồn plugin nên hiện ngay trên trang chính của
repository, nhưng không được cài hoặc nạp vào context của skill.

## StateM setup / Cài dependency StateM

Install the supported upstream StateM `0.1.0` commit, then check the command. / Cài commit StateM
upstream `0.1.0` được hỗ trợ, rồi kiểm tra lệnh:

```powershell
python -m pip install "git+https://github.com/henryqin1997/statem.git@8c3309ad3e7b265e23a4db011ff98c5f6a132bd8"
python -m statem --help
```

If the check fails, do not use the skill until StateM is available.

**Tiếng Việt:** Nếu bước kiểm tra thất bại, không dùng skill cho đến khi StateM sẵn sàng.

## Install from GitHub / Cài từ GitHub

Add the GitHub marketplace and install the plugin. / Thêm marketplace GitHub rồi cài plugin:

```powershell
codex plugin marketplace add blavkgokuvnn/single-agent-skills
codex plugin add single-agent-skills@single-agent-skills
```

Start a new Codex task after installation so skill discovery refreshes.

**Tiếng Việt:** Sau khi cài, bắt đầu một task Codex mới để làm mới việc phát hiện skill.

Do not install this legacy plugin together with the complete `portable-agent-skills` bundle; both
expose `statem-single-agent`. Use this repository only for the StateM-only installation mode.

**Tiếng Việt:** Không cài plugin legacy này cùng bundle đầy đủ `portable-agent-skills`, vì cả hai
cùng cung cấp `statem-single-agent`. Chỉ dùng repository này cho chế độ cài riêng StateM.

## Update / Cập nhật

Refresh the marketplace, reinstall the plugin, and start a new task. / Làm mới marketplace, cài lại
plugin rồi bắt đầu một task mới:

```powershell
codex plugin marketplace upgrade single-agent-skills
codex plugin add single-agent-skills@single-agent-skills
```

## Uninstall / Gỡ cài đặt

Remove the plugin and marketplace. / Gỡ plugin và marketplace:

```powershell
codex plugin remove single-agent-skills@single-agent-skills
codex plugin marketplace remove single-agent-skills
```

## Migration from 1.x / Chuyển từ bản 1.x

Version 2.0.0 removes `anti-over-engineering`; this repository now owns only the StateM profile.
Install the standalone plugin first, then upgrade this marketplace so neither skill is lost during
migration:

**Tiếng Việt:** Phiên bản 2.0.0 loại `anti-over-engineering`; repository này giờ chỉ sở hữu profile
StateM. Hãy cài plugin độc lập trước, sau đó nâng cấp marketplace này để không mất skill nào trong
quá trình chuyển đổi:

```powershell
codex plugin marketplace add blavkgokuvnn/anti-over-engineering
codex plugin add anti-over-engineering@anti-over-engineering
codex plugin marketplace upgrade single-agent-skills
codex plugin add single-agent-skills@single-agent-skills
```

Start a new task and use `/skills` to confirm both `anti-over-engineering` and
`statem-single-agent` are available.

**Tiếng Việt:** Bắt đầu một task mới và dùng `/skills` để xác nhận cả `anti-over-engineering` lẫn
`statem-single-agent` đều sẵn sàng.

## Privacy / Quyền riêng tư

The plugin contains instructions and one YAML profile. It has no credentials, telemetry, or bundled
task data. StateM writes local runtime state to `.statem/`; keep that directory untracked and review
it before sharing a workspace.

**Tiếng Việt:** Plugin chứa hướng dẫn và một profile YAML; không có thông tin xác thực, telemetry
hay dữ liệu task được bundle. StateM ghi runtime state cục bộ vào `.statem/`; hãy giữ thư mục này
untracked và kiểm tra trước khi chia sẻ workspace.

## License / Giấy phép

This package is MIT licensed. StateM is an external Apache-2.0 dependency.

**Tiếng Việt:** Gói dùng giấy phép MIT. StateM là dependency Apache-2.0 bên ngoài.
