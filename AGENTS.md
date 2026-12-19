# AGENTS.md

## Kaggle / W&B skills (`.agents/skills/`)

Trước khi làm, gọi skill khớp với việc; nhiều việc khớp nhiều skill thì gọi đủ.

| việc | skill |
|---|---|
| sinh notebook, upload dataset nguồn/checkpoint, quota, push kernel, nối tiếp session, pull output | `kaggle-training-notebook` (`.agents/skills/kaggle-training-notebook`) |
| chọn account/slot, push kernel, xem kernel nào chạy ở đâu (kernel registry), nối phiên ≥15 phút, QUEUED lâu | `kaggle-push` (`.agents/skills/kaggle-push`) |
| Kaggle MCP (`mcp__kaggle__*`), đọc status/output/quota qua MCP theo account, đổi account MCP, push qua MCP | `kaggle-mcp` (`.agents/skills/kaggle-mcp`) |
| theo dõi run đang chạy, health, tiến độ W&B | `wandb-training-monitor` (`.agents/skills/wandb-training-monitor`) |

- **Kaggle kernel push** — use the project skill `kaggle-push` (`.agents/skills/kaggle-push`) and its guarded local entry points for kernel writes. Chọn account và xem kernel nào đang chạy ở đâu bằng kernel registry của skill đó (`kernel_registry.py slots|active|show`), không quét status hàng loạt.
