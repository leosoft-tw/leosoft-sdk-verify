# LeoSoft — Industrial Equipment Software SDKs

**Built by an equipment-side software engineer with about 16 years of hands-on experience on real production machines.**

LeoSoft delivers ready-to-integrate software SDKs for semiconductor and factory equipment:
equipment-to-host communication over **SECS/GEM**, and **AI-AOI machine-vision inspection**.
Software only, delivered remotely.

---

## Products

### GEM200 SDK — SECS/GEM equipment communication
- Equipment-side SECS/GEM over HSMS-SS, covering **SEMI E4 / E5 / E30 / E37**.
- Communication state model, online/offline control states, status and equipment constants, dynamic event reports, alarms, remote commands, trace data and spooling.
- Ships with local host test tools so your engineers can verify messages before connecting to the factory host.
- .NET, integrates into C# / VB.NET equipment software.

### GEM300 SDK — 300 mm fab automation
- Everything in GEM200, plus the 300 mm automation standards (E40 process jobs, E87 carrier management, E90 substrate tracking, E94 control jobs, E116 equipment performance tracking).
- For equipment makers supplying 300 mm production lines.

### AI-AOI SDK — machine-vision inspection
- High-precision shape matching / positioning and defect detection with OpenCV-based and AI inspection pipelines.
- Every NG result reports the **reason, measured value, threshold and location**, so operators can review it quickly.
- Uncertain results are kept for human review instead of being passed as OK.
- Integrates into C# / VB.NET machine software. Software SDK only — no cameras, optics or hardware.

---

## Field-proven track record

- **SECS/GEM (GEM200):** field-verified against factory hosts at Tier-1 fabs and OSATs, including **TSMC, ASE, Chipbond, Amkor and SPIL**.
- **Vision inspection:** infrared die inspection system running on distributed industrial PCs with multiple infrared cameras, reaching **40,000 UPH** with a pass/fail decision in **under 90 ms per die** in mass production. *(Actual throughput depends on the line, optics and parts.)*

---

## Why LeoSoft

| | |
|---|---|
| Equipment-side experience | About 16 years writing complete machine software, not generic outsourcing. |
| Standards-based | SECS/GEM implemented against the SEMI standards and checked on real hosts. |
| Explainable inspection | NG results carry reason, value, threshold and location. |
| Remote delivery | Software delivered remotely; integrate it with your own equipment team. |
| Licensing | Per-machine licensing with a 30-day trial available on request. |

---

## Continuous quality dashboard

This repository also serves as the public **LeoSoft SDK quality dashboard**.
Automated builds and tests of the SDKs run here on Windows and Linux (.NET 8 and .NET 10).
Only a **pass/fail count summary** is published. No SDK source code, customer data,
test details or internal configuration is stored or published in this repository.

---

## Get in touch

- **Website:** [leosoft-hub.pages.dev](https://leosoft-hub.pages.dev)
- **SECS/GEM (GEM200 / GEM300):** [leosoft-secs-gem.pages.dev](https://leosoft-secs-gem.pages.dev)
- **AI-AOI:** [leosoft-ai-aoi.pages.dev](https://leosoft-ai-aoi.pages.dev)
- **LINE:** [@076cbubi](https://line.me/R/ti/p/@076cbubi)

Quotes, licensing and 30-day trials: please use the contact options on the website or LINE.

---

## 繁體中文摘要

LeoSoft 由約 16 年設備端實戰經驗的軟體工程師打造，提供工業設備軟體 SDK：
GEM200／GEM300（SECS/GEM，SEMI E4／E5／E30／E37）與 AI-AOI 影像檢測。
SECS/GEM 曾於 TSMC、ASE、Chipbond、Amkor、SPIL 等一線晶圓廠與封測廠實測；
紅外線晶粒檢測量產達 40,000 UPH、每顆 90 ms 內判定。
本倉庫同時作為 SDK 持續驗證品質看板，只公開通過／失敗數量摘要，不含原始碼或客戶資料。
聯絡方式請見上方官網或 LINE。
