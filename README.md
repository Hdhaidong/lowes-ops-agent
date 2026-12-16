# 🎯 Lowe's 运营官

> **Adventure Retail Agent 平台系列** · 建材垂直(HD 对标)

**一句话**:建材垂直(HD 对标)——21 模块通用 SOP 的该渠道实例,治理内联(审批/审计/决策审查)。

**系列**:[amazon](https://github.com/Hdhaidong/amazon-ops-agent) · [walmart](https://github.com/Hdhaidong/walmart-ops-agent) · [wayfair](https://github.com/Hdhaidong/wayfair-ops-agent) · [target](https://github.com/Hdhaidong/target-ops-agent) · [homedepot](https://github.com/Hdhaidong/homedepot-ops-agent) · [ebay](https://github.com/Hdhaidong/ebay-ops-agent) · [tiktok-us](https://github.com/Hdhaidong/tiktok-us-ops-agent) · 本仓

## 数据口径

知识口径,⬜ 关键项待核

## Agent 能做什么

21 模块通用运营(选品/上架/履约/日常/增长/报表)按本渠道模型适配;产出物料落盘;写操作过审批;全量审计。

## 快速开始

```ts
import { lowesopsAgent } from './agent/lowes-ops.ts'
const kernel = await createNativeKernelApp({ agents: [lowesopsAgent] })
```

内核部署见 [Adventure Retail Agent](https://github.com/Hdhaidong/adventureretail-agent)。

## License

MIT © 2026 Adventureretail
