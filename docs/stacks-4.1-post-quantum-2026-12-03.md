---
layout: article
title: "還沒有抗量子，但也沒有被攻破"
date: 2026-12-03
lang: zh-Hant
description: "個人事實整理（截至 2026-12-03）：還沒有抗量子，但也沒有被攻破。12/2 美國政府公告講的是現行密碼系統與基礎設施，不是比特幣獨有危機；Stacks 4.1 不是後量子升級。不是官方文件，也不是投資建議。"
permalink: /docs/stacks-4.1-post-quantum-2026-12-03/
---

# 還沒有抗量子，但也沒有被攻破

- 整理日期：2026-12-03，台北時間（Asia/Taipei, UTC+8）
- 事實截止：技術與政府文件以 2026-12-03 查核為準；鏈上高度沿用 19:47 台北時間（本次未重抓）
- 標題／封面：「還沒有抗量子，但也沒有被攻破」
- 性質：個人事實整理，對應一支約 90 秒的說明短影音。不是官方文件，也不是投資建議。
- 怎麼讀：先看結論，再看問與答。每句事實後面都有來源連結。文末把「已確認」和「未確認」分開列出，並附事實核對表。

## 先看結論（截至 2026-12-03）

**還沒有抗量子，但也沒有被攻破。** 這是比較準確的一句話。

2026-12-02 美國政府的兩份公告，講的不是比特幣獨有的危機，而是所有還在用現行密碼學的系統。NSA 寫：國家安全系統、關鍵基礎設施，「以及現代科技幾乎每個面向」都依賴密碼學來保護通訊與可信系統。[來源：NSA 新聞稿，2026-12-02](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ONCD、NSA、CISA 的聯合聲明則寫，這些能力關係到「保護我們通訊系統與其他數位基礎設施」的密碼系統，並點名科技、通訊、金融服務、能源、醫療等關鍵產業。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) 兩份原文都沒有提到比特幣。

資源和討論變多，可以被看成整個世界一起升級密碼學的機會。這是整理者的判斷，不是政府原句；政府原文是要產業與政府共同加快升級。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

為什麼現在就要討論、提早準備？有三個清楚的理由：

1. **升級往往要花好幾年。** 以比特幣為例，BIP-361 寫：協調錢包、交易所、礦工和保管方，歷史上往往要花好幾年；分散的群體即使動機相近，也比較容易拖延；比特幣通過程式變更，歷史上常常要多年。[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) BIP-360 也提到，美國 CNSA 2.0 要求軟體與網路設備在 2030 年前、瀏覽器與作業系統在 2033 年前完成後量子升級；NIST 規劃在 2035 年後不再允許單純使用橢圓曲線。[來源：BIP-360 Motivation](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)
2. **對加密資料，存在「現在收集、以後解密」的風險。** NSA 原文說：對手已經在收集加密資訊，等能力出現後再解密。[來源：NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 這主要適用於銀行通訊、政府系統和一般網路連線這類**加密**資料。
3. **比特幣改規則要靠全網共識。** BIP-360 與 BIP-361 都標為共識層的軟分叉。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)

請把兩種風險分開：比特幣鏈上的交易是公開宣布的，公眾看得到有人把一筆金額付給另一個人，並不是一份以後再解開的密文。[來源：比特幣白皮書第 10 節](https://bitcoin.org/bitcoin.pdf) 所以不要說「比特幣交易會被解密」。比特幣這邊要留意的是：已經公開在鏈上的公鑰，將來若出現有足夠能力的量子電腦，可能被用來推出私鑰。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

銀行等由機構營運的系統，升級可以由擁有者與營運者在內部推動；比特幣除了全網要同意新規則，持有人通常還要把幣轉到新的地址類型。所以準確說法是**升級比較慢、比較需要協調**，不是「比特幣比較難被破」。[來源：NSA（擁有者與營運者轉換）](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [來源：BIP-360、BIP-361 的遷移說明](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

就今天能核對的事實：比特幣最受討論的方案 BIP-360（現名 P2MR）仍是草案，沒有啟用日期，本身也不含抗量子簽章。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) Stacks 4.1 不是後量子升級。[來源：Stacks Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) 聯合聲明說，近期進展「沒有立即而廣泛的威脅」，同時呼籲加快升級。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

一句話：**還沒有抗量子，也沒有被攻破。這是一起升級的機會，不必恐慌。**

## 問與答

### 為什麼現在就該討論、提早準備？

因為升級不是幾天就能做完的事，而且有些風險會在「還沒被破解的今天」就開始累積。

第一，升級往往要花好幾年。BIP-361 寫得直接：協調錢包、交易所、礦工和保管方，歷史上往往要花好幾年；分散的群體比較容易拖延；比特幣通過程式變更，歷史上常常要多年才被批准。[來源：BIP-361 Motivation](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 即使是政府與企業的時程，BIP-360 引用的 CNSA 2.0 也把軟體與網路設備寫在 2030 年、瀏覽器與作業系統寫在 2033 年，NIST 則規劃 2035 年後不再允許單純使用橢圓曲線。[來源：BIP-360 Motivation](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) 這不是叫人恐慌，而是說明：要準備，就得留出以年為單位的時間。

第二，對**加密**資料，有「現在收集、以後解密」的問題。NSA 新聞稿寫：對手已經在收集加密資訊，等能力出現後再解密。[來源：NSA，2026-12-02](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 銀行通訊、政府系統、日常的加密網路連線，屬於這類情況。資料一旦被存下來，之後即使你升級了算法，舊的密文仍可能被拿來試著解開。所以討論要提前，不是等「已經解開」那一天。

第三，比特幣改規則要靠全網共識，不能由單一總部發佈新版本就結束。BIP-360、BIP-361 的層級都是共識層軟分叉。[來源：BIP-360 標頭](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [來源：BIP-361 標頭](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 規則若要改變，還需要錢包、交易所、礦工和使用者一起跟上。這也是為什麼「現在討論」比「臨時趕工」合理。

這三點加起來，只支持「提早把事實講清楚、開始準備」，不支持「現在已經被攻破」或「必須立刻買賣」。

### 12 月 2 日的政府公告，是只針對比特幣嗎？

不是。

NSA 新聞稿建議國家安全系統的擁有者、營運者和供應商「立刻加速」轉換到後量子密碼，並寫：國家安全系統、關鍵基礎設施，「以及現代科技幾乎每個面向」都依賴密碼學來保護安全通訊與可信系統。[來源：NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

同一天，ONCD、NSA、CISA 的聯合聲明討論的是保護通訊系統與其他數位基礎設施的密碼系統；並寫到科技、通訊、金融服務、能源、醫療等關鍵產業。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) [同一份 PDF](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)

聯合聲明的評估是：近期 SI（聲明把 SI 寫成 Super Intelligence）進展，「對那些密碼學不構成立即而廣泛的威脅」，但業界與政府應盡快升級數位基礎設施與資安能力。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

我核對過兩份原文：都沒有提到比特幣，也沒有「六個月」這個數字。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) [來源：NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

所以：這是一次面向整個仍在使用現行密碼之系統的呼籲，包括銀行、政府和網路連線，不是一份「比特幣特報」。

### 「現在收集、以後解密」會不會發生在比特幣交易上？

不應該這樣說。請把兩件事分開。

「現在收集、以後解密」在 NSA 新聞稿裡，講的是對手收集**加密資訊（encrypted information）**，等能力出現後再解密。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 這適用於被加密保護的通訊與檔案，例如銀行與網路連線。

比特幣的設計相反：交易必須公開宣布。白皮書第 10 節寫，傳統銀行靠限制資訊存取來保護隱私；比特幣因為必須把交易公開宣布，不能用同一套方法。「公眾看得到有人把一筆金額付給另一個人」，只是不一定看得出是誰。[來源：https://bitcoin.org/bitcoin.pdf 第 10 節](https://bitcoin.org/bitcoin.pdf)

因此，鏈上並沒有一份「交易密文」等人將來解開。說「比特幣交易會被解密」，是把加密通訊的詞彙，套到已經公開的帳本上，這會誤導。

比特幣這邊真正被討論的風險是：**已經出現在鏈上的公鑰**。BIP-360 說明，密碼學相關的量子電腦若能有效運行 Shor 演算法，就可以從公鑰推出私鑰；「長期暴露」攻擊針對的是鏈上已暴露的資料，例如已暴露的公鑰，攻擊者有較長時間可以計算。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) BIP-360 並寫：P2PK、重複使用過的輸出、以及 Taproot（bc1p 開頭）對長期暴露是脆弱的；P2PKH、P2SH、P2WPKH、P2WSH 這類輸出，一旦腳本露出公鑰，也會變得脆弱。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

BIP-361 還寫：截至 2026-03-01，超過 34% 的比特幣已在鏈上露出公鑰，那些輸出在出現足夠強的量子電腦時可能被竊取。[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 這個「34%」是提案文中的數字，本文**沒有獨立重算**，只轉述來源。

以上都是「若未來出現足夠能力的機器」時的風險描述，不是說今天私鑰已經被推出。聯合聲明也沒有說現行密碼已被立即而廣泛地破解。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

### 銀行和比特幣誰比較危險？

兩邊目前都沒有被攻破的公開證據。比較有根據的差別，不是「誰比較難被破」，而是**誰比較慢完成升級、以及風險長在哪裡**。

先說「沒有被攻破」這一面。聯合聲明的評估是：近期進展對那些密碼學「不構成立即而廣泛的威脅」。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) 這份聲明涵蓋的是通訊與數位基礎設施，不是單指某一條鏈。NSA 同一天要國家安全系統立刻加速轉換，也沒有宣布哪一種現行算法已經被現場破解。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

再說升級怎麼做。銀行、政府這類由機構營運的系統，升級是系統擁有者與營運者的內部工作。NSA 的對象就是「擁有者、營運者和供應商」，要他們盤點密碼依賴、排出轉換計畫並開始執行。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 口語上有人會說「總部可以統一換金鑰」：這是為了好懂的比喻，**不是政府公告的原句**。各家銀行實際上如何輪換金鑰，本文沒有逐一查它們的技術文件。

比特幣不一樣。第一，改共識規則要全網一起升級，歷史上協調錢包、交易所、礦工和保管方往往要花好幾年。[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 第二，即使用戶端準備好了，持有人通常還要把幣轉到新的輸出類型。BIP-360 把遷移寫成：使用者可以把腳本樹遷到 P2MR，「只要求把幣移到一個簡單的簽章腳本」。[來源：BIP-360 Security](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) BIP-361 的時程表更把「誰必須行動」寫成「所有持有或接收 BTC 的人」；在它規劃的 B 階段之後，寄件人與收件人都需要已升級的錢包。[來源：BIP-361 Specification](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)

風險面上也不完全一樣。機構持有的加密通訊，要面對「現在收集、以後解密」。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 比特幣要面對的是已暴露公鑰的長期風險，以及地址重複使用會讓本來較安全的輸出類型也露出公鑰。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) 這兩種風險都該被認真對待，但不該混成同一句話。

所以，持平的說法是：

- 今天兩邊都還沒有被攻破的公開證據。
- 銀行等機構可以由營運單位在內部推動轉換，速度相對可以集中決策。
- 比特幣要先有全網共識，再由使用者把幣遷到新地址，所以升級較慢、協調成本較高。
- 這不是在比較「誰的密碼比較硬」，更不是投資建議。BIP-360 與 BIP-361 目前都還是草案，上面關於「搬到新地址」的句子，是在說明未來規則若通過會怎麼走，**不是叫讀者現在就操作**。

### 比特幣和 Stacks 已經抗量子了嗎？

還沒有。

比特幣目前討論最多的抗量子提案是 BIP-360，現在的名稱是 Pay-to-Merkle-Root（P2MR）。[來源：BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki)

截至 2026-12-03，BIP-360 的狀態是 Draft（草案），類型是共識層的軟分叉規格，文件裡沒有啟用日期。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [來源：BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki)

BIP-360 本身不包含抗量子簽章；它處理的是「長期暴露」這一類攻擊，短暴露與後量子簽章要另案。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

另一個提案 BIP-361（舊簽章退場）截至 2026-12-03 也是 Draft，類型是 Informational，而且它的前提是「另一個尚未出現的後量子簽章 BIP」。[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)

SHRINCS 是一個雜湊式簽章草案，截至 2026-12-03 在比特幣 BIP 清單裡沒有編號。[來源：BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki) [來源：SHRINCS 草案倉庫](https://github.com/SHRINCS/shrincs-bip)

Stacks 這邊，官方在 2026-11-11 寫過：工程師用 Lamport 一次性簽章，在主網完成一筆 sBTC 轉帳實驗。[來源：Stacks Labs，2026-11-11](https://www.stacks.co/blog/the-first-post-quantum-sbtc-transfer-on-stacks-mainnet)

同一篇官方文章寫明，這個做法沒有做協定升級；團隊接下來才要評估後量子簽章方案和遷移做法。[來源：同上](https://www.stacks.co/blog/the-first-post-quantum-sbtc-transfer-on-stacks-mainnet)

截至 2026-12-03，我在 SIP 清單裡沒有看到後量子相關的 SIP。[來源：SIP 清單](https://github.com/stacksgov/sips/blob/main/README.md)

比較準確的說法是：兩邊都有人在討論和研究，但都還沒有完成上線。

### Stacks 4.1 是後量子升級嗎？

不是。

Stacks 4.1（對應 SIP-046）的內容是：新合約預設使用新版 Clarity 7、把 sBTC 存款地址換成新格式（v2），以及移除已經失效的舊比特幣操作。[來源：Stacks Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) [來源：4.1.0 發佈說明](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0)

官方寫明：一般 STX 或 BTC 持有人不必做任何事；節點、礦工和簽署者必須在生效前升到 4.1.0，否則會跟不上鏈。[來源：Stacks Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) [來源：4.1.0 發佈說明](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0)

主網生效高度是比特幣區塊 979,500。[來源：4.1.0 發佈說明](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0)

官方估計時間約為 2026-12-09、大約 19:00 UTC，也就是約 2026-12-10 03:00 台北時間；確切時間取決於比特幣出塊速度。[來源：Stacks Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect)

截至 2026-12-03 19:47 台北時間，主網比特幣高度（burn_block_height）是 978,613，距離 979,500 大約還有 887 塊。[來源：Hiro 主網 API](https://api.hiro.so/v2/info)

測試網的 4.1 設定在測試網 burn 區塊 45,300。[來源：4.1.0 發佈說明](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0)

截至同一時刻，測試網 burn_block_height 是 45,221，節點版本已是 4.1.0，所以測試網 4.1 **尚未啟動**。[來源：Hiro 測試網 API](https://api.testnet.hiro.so/v2/info)

補充：官方論壇說明 sBTC 的 v2 存款是「標準的比特幣多重簽章」（Standard Bitcoin multisig）。[來源：Builders note，2026-11-11](https://forum.stacks.org/t/builders-note-these-sbtc-security-enhancements-ahead) 這仍是現行的比特幣簽章方式，不是後量子簽章——後一句是整理者的推論，不是官方原句。

另：v1 存款「最早」在 2026-12-19 才停止，這是最早日期，不是已確定的停用日。[來源：同上](https://forum.stacks.org/t/builders-note-these-sbtc-security-enhancements-ahead)

### 2030 路線圖現在走到哪？PoX-6 有沒有定案？

路線圖目前主要是方向，不是已經全部通過的升級。

2026-10-07，Stacks Labs 發表文章，介紹創辦人 Muneeb Ali 為 Stacks 規劃到 2030 的願景（原文用 vision），並把後續協定升級稱為 Satoshi Upgrades。[來源：Satoshi Upgrades，2026-10-07](https://www.stacks.co/blog/what-are-the-satoshi-upgrades-muneeb-alis-three-frontier-plan-for-stacks-through-2030)

這份願景有三個前沿：比特幣資本市場（Bitcoin Capital Markets）、合規隱私，以及後量子安全。[來源：同上](https://www.stacks.co/blog/what-are-the-satoshi-upgrades-muneeb-alis-three-frontier-plan-for-stacks-through-2030)

「現在只是方向」指的是：整份 2030 計畫尚未全部變成已通過、已上線的升級。已經在運行的部分（例如目前的比特幣質押／PoX-5）不在這句的否定範圍內。這是整理者對官方「vision／plan」用語的概括，不是官方原句。

PoX-6 是比特幣質押的下一個版本構想。官方在 2026-11-04 寫：「這裡的一切都在研究與開發中，不是核心工程師的承諾。」[來源：PoX-6，2026-11-04](https://www.stacks.co/blog/auction-based-self-custodial-bitcoin-staking-pox-6)

同一篇 FAQ 問「PoX-6 確認了嗎？」官方回答「沒有。」[來源：同上](https://www.stacks.co/blog/auction-based-self-custodial-bitcoin-staking-pox-6)

官方把「開放拍賣、讓任何人走自行保管路徑來質押 BTC」寫在 2027 年；同時寫明啟用高度要經過 SIP 流程決定，沒有確認日期。[來源：同上](https://www.stacks.co/blog/auction-based-self-custodial-bitcoin-staking-pox-6)

截至 2026-12-03，SIP 清單裡沒有 PoX-6 的 SIP。[來源：SIP 清單](https://github.com/stacksgov/sips/blob/main/README.md)

所以：2027 是官方寫下的目標，不是已經排定的上線日。

### 比特幣已經被攻破了嗎？AI 是不是破解了密碼學？

目前沒有證據顯示已被攻破，也不要把「政府要加速升級」說成「現在已經被破解」。

2026-12-02 聯合聲明寫：美國的前沿 SI 公司已揭露「影響部分現用密碼學安全」的發現；「我們目前的評估，在與這些科技公司諮商後，是近期 SI 進展對那些密碼學不構成立即而廣泛的威脅。」[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

同一份聲明也說，由於進展很快，業界和政府應盡快升級。[來源：同上](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

同一天，NSA 另發新聞稿，建議國家安全系統立刻加速轉換到後量子密碼，並寫這些發現「加上既有的量子運算疑慮，對保護敏感資訊的密碼系統構成重大威脅」。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

請注意：NSA 新聞稿的對象是國家安全系統；兩份文件都沒有點名是哪家公司、哪個演算法，也沒有提到比特幣。兩份文件的語氣看起來不一樣，路透社寫它當時無法調和，本文只引用原文，不替它們做額外解釋。[來源：路透，經 Investing.com 轉載](https://www.investing.com/news/stock-market-news/us-says-ai-advances-do-not-pose-immediate-and-widespread-threat-to-encryption-5062122)

政府所指的「私下揭露」是不是 2026-11-30 Anthropic 發表的格密碼論文，連路透也無法確認，因此本文不下結論。

### Muneeb 說的「六個月」是官方時程嗎？

不是。

Stacks 創辦人 Muneeb 在 2026-12-03 03:47 UTC（11:47 台北時間）發了一則長文貼文，評論當天的密碼學新聞。[來源：https://x.com/muneeb/status/2128335217626935665](https://x.com/muneeb/status/2128335217626935665)

在第三方轉載的全文裡，他寫到：接下來六個月非常重要；開源模型大約六個月後可能追上目前的前沿模型，實驗室私下揭露的內容也可能被重現；到那時，升級路徑需要走得更遠。他並認為比特幣需要加快腳步。[來源：ForkLog 引文](https://forklog.com/en/nsa-urges-faster-move-to-post-quantum-cryptography-after-ai-firms-discoveries/)

說明：X 的程式介面這次只回傳這則貼文的前段文字；後半全文來自 ForkLog 引文與第三方鏡像，三處內容一致，但不是由官方 API 的完整長文欄位直接驗證，因此標為「部分確認」。

我核對過 2026-12-02 的兩份政府原文，裡面都沒有「六個月」這個數字，也沒有提到比特幣。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) [來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

所以：「六個月很關鍵」應標成 **Muneeb 的說法／個人判斷**，不要說成政府時程，也不要說成「六個月後就會出事」。

他在同一則貼文裡還談到私下揭露「很可能不是格密碼論文」、以及一支可貢獻給 Bitcoin Core 的私人小團隊。這些是他的推測或無法公開查證的說法，本文不採用。

### 一般人最容易講錯的句子

1. 「這次是比特幣特有的危機。」——錯。公告涵蓋通訊、基礎設施與多個產業，沒有點名比特幣。
2. 「比特幣交易會被解密。」——錯。交易是公開宣布的；要留意的是已公開的公鑰。
3. 「比特幣比銀行更難被破。」——沒有根據。差別是升級速度與協調方式。
4. 「4.1 是為了抗量子。」——錯。
5. 「六個月後就會出事。」——那是 Muneeb 的個人推估，政府文件沒有這個數字。
6. 「BIP-360 已經通過或已啟用。」——錯。截至 2026-12-03 仍是 Draft。
7. 「PoX-6 明年一定上線。」——錯。2027 是官方目標，不是已確認的啟用日。
8. 「所以現在應該立刻搬幣／買賣。」——本文沒有這樣的建議；相關提案仍是草案。

## 已確認（截至 2026-12-03）

- 12/2 兩份政府公告的適用範圍是通訊、數位基礎設施、國家安全系統、關鍵基礎設施，以及科技、金融服務等產業；原文沒有提到比特幣。[NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- NSA 寫對手已在收集加密資訊、等能力出現後再解密；這是針對加密資料。[NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- 比特幣交易必須公開宣布，公眾看得到轉帳金額。[白皮書第 10 節](https://bitcoin.org/bitcoin.pdf)
- BIP-360 將主要量子風險說明為從已暴露公鑰推出私鑰；並列出對長期暴露脆弱的輸出類型，以及「露出公鑰後才變脆弱」的類型。[BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)
- BIP-361 寫：協調分散參與者歷史上往往要花好幾年；持有或接收 BTC 的人在其規劃時程中必須行動。[BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)
- BIP-360 現名 P2MR，狀態 Draft，本身不含抗量子簽章，沒有啟用日期。[BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki)
- BIP-361 狀態 Draft，且需要另一個尚未出現的後量子簽章 BIP。[BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)
- SHRINCS 在 BIP 清單裡沒有編號。[BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki)
- Stacks 的 Lamport 實驗不改共識、也不改 sBTC 保管；後續是評估。[Labs，2026-11-11](https://www.stacks.co/blog/the-first-post-quantum-sbtc-transfer-on-stacks-mainnet)
- SIP 清單未見後量子 SIP，也未見 PoX-6 SIP。[SIP 清單](https://github.com/stacksgov/sips/blob/main/README.md)
- 4.1 不是後量子升級；生效高度 979,500；一般持有人不必操作；官方估計約 12/10 03:00 台北時間。[Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) [4.1.0](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0)
- 2026-12-03 19:47 台北時間：主網 burn 高度 978,613；測試網 burn 高度 45,221，測試網 4.1 尚未啟動。[主網 API](https://api.hiro.so/v2/info) [測試網 API](https://api.testnet.hiro.so/v2/info)
- 2030 路線圖是 2026-10-07 發表的官方願景。[Satoshi Upgrades](https://www.stacks.co/blog/what-are-the-satoshi-upgrades-muneeb-alis-three-frontier-plan-for-stacks-through-2030)
- PoX-6 官方自稱為研究與開發、不是承諾；2027 為目標；還沒有 SIP。[PoX-6](https://www.stacks.co/blog/auction-based-self-custodial-bitcoin-staking-pox-6)
- 聯合聲明：沒有立即而廣泛的威脅，同時要加快升級；兩份政府原文都沒有「六個月」。[聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) [NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- sBTC v1 存款「最早」2026-12-19 才停止，不是已確定的停用日。[Builders note，2026-11-11](https://forum.stacks.org/t/builders-note-these-sbtc-security-enhancements-ahead)

## 未確認

- BIP-361 所寫「截至 2026-03-01，超過 34% 的比特幣已露出公鑰」：只確認提案文如此寫，本文未獨立計數。
- 「銀行總部統一換金鑰」：不是政府或 BIP 原句，是對「擁有者與營運者在內部推動轉換」的白話比喻；各銀行實際金鑰管理流程未查。
- 「資源和討論變多是一起升級的機會」：價值判斷，不是政府原話。
- Muneeb「未來六個月很關鍵」：他的個人預測，不是政府時程。
- Muneeb 對私下揭露內容的推測、以及私人團隊：「未核實」。
- Muneeb 長文後半：僅部分確認（媒體引文與鏡像）。
- 政府所指的私下揭露是不是 Anthropic 11/30 的論文：路透也無法確認。
- SIP-046「100% 贊成」：只有 Labs 的說法，沒有找到獨立公布的計票結果。
- 八家科技公司的聯合聲明、Blockstream 2027 計畫：只讀到媒體引文，本文未採用。

## 事實核對表（v2 新增與更新的項目）

| 主張 | 判定 | 來源 |
|---|---|---|
| 12/2 公告適用於通訊、基礎設施、國家安全系統與多個產業，不是只針對比特幣 | 確認 | https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities |
| 「現在收集、以後解密」針對加密資料，不是比特幣交易密文 | 確認 | https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ ；對照白皮書 https://bitcoin.org/bitcoin.pdf |
| 比特幣對應風險是已暴露公鑰可能在未來被推出私鑰 | 確認（為草案的技術說明，不是「已經發生」） | https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki |
| 升級往往要花好幾年；比特幣要全網共識與使用者遷移 | 確認（為 BIP 草案與歷史協調的表述） | https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki |
| 準確對照是「升級比較慢」，不是「比較難被破」 | 確認為概括 | 見上列 |
| BIP-361 的 34% 已露公鑰 | 未獨立核實 | https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki |
| 「銀行總部統一換金鑰」為原文 | 未確認（白話比喻） | 對照 https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ |

更完整的列項與 BIP／Stacks 既有事實，見口播稿 v3 的事實查核表。

## 12/10 主網 4.1 生效後，哪些句子要先改

請先用官方公告或 [主網 API](https://api.hiro.so/v2/info) 確認 `burn_block_height` 是否已經達到或超過 979,500，再改稿。不要只看時鐘。

應改成過去式、或刪掉「預計／即將／這週」的句子：

- 「這週的 Stacks 4.1……預計台北時間 12 月 10 日凌晨三點左右生效。」
- 結論與問與答裡所有「預計 12/10 03:00 左右生效」的表述。

建議一併重查、必要時另存新檔：測試網 4.1 是否已啟動；sBTC v1 是否已有確定停用日；BIP-360、BIP-361 狀態；SIP 清單是否出現後量子或 PoX-6 提案；政府是否有後續說明。

---
