<!--
把這個檔案複製一份、改名成題目(例如 thm-blue.md),然後照每一段填。
英文為主(給澳洲招聘方看);中文 _斜體提示_ 是給你看的，填完可刪。
重點不是記 flag，而是講清楚：① 漏洞為什麼存在 ② 怎麼利用 ③ 怎麼修。
-->

# [Target Name] — [Platform, e.g. TryHackMe / PortSwigger]

| | |
|---|---|
| **Platform** | TryHackMe / PortSwigger / HTB |
| **Difficulty** | Easy / Medium / Hard |
| **Category** | Web / Recon / Privilege Escalation / … |
| **Date** | 2026-XX-XX |
| **Skills** | Nmap, enumeration, SQLi, … |

## Summary
*_一兩句講整條攻擊路徑。例：Found an outdated web service during recon, exploited a SQL injection to bypass login, then escalated to root via a misconfigured SUID binary._*

## 1. Reconnaissance
*_你怎麼開始、掃到什麼。貼關鍵指令 + 輸出/截圖。_*

```bash
nmap -sV -sC <target-ip>
```

## 2. Enumeration
*_進一步挖掘，找到可利用的點。_*

## 3. The Vulnerability — why it exists
*_這是作品集最值錢的一段。說清楚這個漏洞的「成因」：什麼設計/設定/程式錯誤造成它。_*

- **Type:** e.g. SQL Injection (OWASP A03)
- **Root cause:** *_例：使用者輸入直接拼進 SQL 查詢，沒有參數化。_*

## 4. Exploitation — how to abuse it
*_一步一步怎麼利用，附證據(截圖/payload/回應)。_*

```
[payload / request]
```

*_(截圖放這，敏感資訊打碼)_*

## 5. Impact
*_被利用會怎樣？(拿到什麼資料 / 權限 / 控制權)_*

## 6. Remediation — how to fix it
*_如果你是防守方，怎麼擋掉。這段讓招聘方知道你不只會打，也懂防。_*

- *_例：改用參數化查詢 (prepared statements)；最小權限原則；輸入驗證。_*

## 7. Lessons learned
*_這題教會你什麼、下次會注意什麼。_*

---
> ⚠️ Only tested in an authorised lab environment. No real systems or data involved.
