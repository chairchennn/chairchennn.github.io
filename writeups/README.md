# Writeups

靶機 / CTF / Web lab 的解題紀錄。每解完一題,就產出一篇 writeup —— 這是作品集的主體。

## 怎麼開始(不會寫就看這兩個)

1. **先看範例:** [`EXAMPLE-sqli-login-bypass.md`](./EXAMPLE-sqli-login-bypass.md) —— 一篇寫好的高品質 writeup 長這樣。
2. **套模板:** 複製 [`_TEMPLATE.md`](./_TEMPLATE.md),改名成你的題目(例如 `thm-blue.md`),照每一段填。

## 一篇好 writeup 的骨架(7 段)

1. **Summary** — 一兩句講整條攻擊路徑
2. **Reconnaissance** — 怎麼開始、掃到什麼
3. **The Vulnerability (why)** — 漏洞的**成因**(最值錢的一段)
4. **Exploitation (how)** — 一步步怎麼利用 + 證據
5. **Impact** — 被利用會怎樣
6. **Remediation** — 怎麼修(讓人知道你也懂防)
7. **Lessons learned** — 學到什麼

> 核心:不要只記 flag。能講清楚「漏洞為什麼存在、怎麼利用、怎麼修」,才是招聘方要的。

## 已完成

<!-- 完成一篇就在這裡加一行，例如： -->
<!-- - [SQLi Login Bypass](./sqli-login-bypass.md) — PortSwigger / Web -->

_(開始動手吧!第一篇目標:W1 的 Nmap 掃描分析。)_

> ⚠️ 只寫授權環境(TryHackMe、PortSwigger、自架靶場)的內容,不要上傳真實系統的敏感資訊或未授權取得的資料。
