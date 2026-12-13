---
layout: article
title: "還沒有抗量子，但也沒有被攻破（截至 2026-12-13 沒有公開被證實的實際攻擊）"
date: 2026-12-13
lang: zh-Hant
description: "個人事實整理（更新至 2026-12-13）：還沒有抗量子，但也沒有被攻破；截至 2026-12-13 沒有公開被證實的實際攻擊。依現行的密碼學假設，傳統電腦無法從比特幣的公鑰推出私鑰；被討論的主要威脅，是將來足夠強的量子電腦。新增 12/4 比特幣開發者聯合聲明、Chrome 2027-03-15、OpenAI／Anthropic 2027 上半年、Stacks 後量子路線圖 2027 年 4 月。Stacks 4.1 不是後量子升級。另新增三層安全模型（密碼學、經濟激勵、分散驗證）與 12/9 至 12/12 開發者最新立場。不是官方文件，也不是投資建議。"
permalink: /docs/stacks-4.1-post-quantum-2026-12-03/
---

# 還沒有抗量子，但也沒有被攻破（截至 2026-12-13 沒有公開被證實的實際攻擊）

- 整理日期：2026-12-13，台北時間（Asia/Taipei, UTC+8）
- 事實截止：技術與政府文件以 2026-12-09 13:05 台北時間查核為準；三層安全模型相關的開發者發言更新至 2026-12-13；鏈上高度同此時刻（主網 burn 979,366；測試網 burn 47,266）。
- 標題／封面：「還沒有抗量子，但也沒有被攻破」（截至 2026-12-13 沒有公開被證實的實際攻擊）
- 性質：個人事實整理，對應一支約 90 秒的說明短影音。不是官方文件，也不是投資建議。
- 怎麼讀：先看結論，再看問與答。每句事實後面都有來源連結。文末把「已確認」和「未確認」分開列出，並附事實核對表。

## 先看結論（截至 2026-12-13）

**還沒有抗量子，但也沒有被攻破。** 截至 2026-12-13 沒有公開被證實的實際攻擊。這是比較準確的一句話。

2026-12-02 美國政府的兩份公告，講的不是比特幣獨有的危機，而是所有還在用現行密碼學的系統。NSA 寫：國家安全系統、關鍵基礎設施，「以及現代科技幾乎每個面向」都依賴密碼學來保護通訊與可信系統。[來源：NSA 新聞稿，2026-12-02](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ONCD、NSA、CISA 的聯合聲明則寫，這些能力關係到「保護我們通訊系統與其他數位基礎設施」的密碼系統，並點名科技、通訊、金融服務、能源、醫療等關鍵產業。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) 兩份原文都沒有提到比特幣。

資源和討論變多，可以被看成整個世界一起升級密碼學的機會。這是整理者的判斷，不是政府原句；政府原文是要產業與政府共同加快升級。[來源：ONCD／NSA／CISA 聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

同一天，亞馬遜、Anthropic、Apple、Cloudflare、Google、微軟、OpenAI 與 Oracle 也發表聯合聲明，支持美國政府的指引，盡快遷移到 NIST 後量子密碼標準，並寫他們正在協助把這項改變實作到網際網路上。[來源：OpenAI 刊登的聯合聲明，2026-12-02](https://openai.com/index/joint-statement-post-quantum-cryptography/) [來源：Anthropic 刊登的同一份聲明，2026-12-02](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography/) 這份聲明談的是網際網路與加密系統的遷移，原文沒有提到比特幣，也不是在替比特幣背書已經抗量子。

為什麼現在就要討論、提早準備？有三個清楚的理由：

1. **升級往往要花好幾年。** 以比特幣為例，BIP-361 寫：協調錢包、交易所、礦工和保管方，歷史上往往要花好幾年；分散的群體即使動機相近，也比較容易拖延；比特幣通過程式變更，歷史上常常要多年。[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) BIP-360 也提到，美國 CNSA 2.0 要求軟體與網路設備在 2030 年前、瀏覽器與作業系統在 2033 年前完成後量子升級；NIST 規劃在 2035 年後不再允許單純使用橢圓曲線。[來源：BIP-360 Motivation](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)
2. **對加密資料，存在「現在收集、以後解密」的風險。** NSA 原文說：對手已經在收集加密資訊，等能力出現後再解密。[來源：NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 這主要適用於銀行通訊、政府系統和一般網路連線這類**加密**資料。
3. **比特幣改規則要靠全網共識。** BIP-360 與 BIP-361 都標為共識層的軟分叉。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)

請把兩種風險分開：比特幣鏈上的交易是公開宣布的，公眾看得到有人把一筆金額付給另一個人，並不是一份以後再解開的密文。[來源：比特幣白皮書第 10 節](https://bitcoin.org/bitcoin.pdf) 所以不要說「比特幣交易會被解密」。比特幣這邊要留意的是：已經公開在鏈上的公鑰，將來若出現有足夠能力的量子電腦，可能被用來推出私鑰。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

銀行等由機構營運的系統，升級可以由擁有者與營運者在內部推動；比特幣除了全網要同意新規則，持有人通常還要把幣轉到新的地址類型。所以準確說法是**升級比較慢、比較需要協調**，不是「比特幣比較難被破」。[來源：NSA（擁有者與營運者轉換）](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [來源：BIP-360、BIP-361 的遷移說明](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

截至 2026-12-09 能核對的事實：比特幣最受討論的方案 BIP-360（現名 P2MR）仍是草案，沒有啟用日期，本身也不含抗量子簽章。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) Stacks 4.1 不是後量子升級。[來源：Stacks Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) 聯合聲明說，近期進展「沒有立即而廣泛的威脅」，同時呼籲加快升級。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

比特幣的安全也不是押在單一演算法上，而是密碼學、經濟激勵、分散驗證三層互相補位，並且可以靠社群共識升級密碼學；細節見問與答「比特幣的安全，是只靠單一演算法嗎？」。

一句話：**還沒有抗量子，也沒有被攻破。截至 2026-12-13 沒有公開被證實的實際攻擊。這是一起升級的機會，不必恐慌。**

## 問與答

### 為什麼現在就該討論、提早準備？

因為升級不是幾天就能做完的事，而且有些風險會在今天就開始累積（截至 2026-12-13 沒有公開被證實的實際攻擊）。

第一，升級往往要花好幾年。BIP-361 寫得直接：協調錢包、交易所、礦工和保管方，歷史上往往要花好幾年；分散的群體比較容易拖延；比特幣通過程式變更，歷史上常常要多年才被批准。[來源：BIP-361 Motivation](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 即使是政府與企業的時程，BIP-360 引用的 CNSA 2.0 也把軟體與網路設備寫在 2030 年、瀏覽器與作業系統寫在 2033 年，NIST 則規劃 2035 年後不再允許單純使用橢圓曲線。[來源：BIP-360 Motivation](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) 這不是叫人恐慌，而是說明：要準備，就得留出以年為單位的時間。

第二，對**加密**資料，有「現在收集、以後解密」的問題。NSA 新聞稿寫：對手已經在收集加密資訊，等能力出現後再解密。[來源：NSA，2026-12-02](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 銀行通訊、政府系統、日常的加密網路連線，屬於這類情況。資料一旦被存下來，之後即使你升級了算法，舊的密文仍可能被拿來試著解開。所以討論要提前，不是等「已經解開」那一天。

第三，比特幣改規則要靠全網共識，不能由單一總部發佈新版本就結束。BIP-360、BIP-361 的層級都是共識層軟分叉。[來源：BIP-360 標頭](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [來源：BIP-361 標頭](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 規則若要改變，還需要錢包、交易所、礦工和使用者一起跟上。這也是為什麼「現在討論」比「臨時趕工」合理。

這三點加起來，只支持「提早把事實講清楚、開始準備」，不支持「現在已經被攻破」或「必須立刻買賣」；截至 2026-12-13 沒有公開被證實的實際攻擊。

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

比特幣的設計相反：交易必須公開宣布。白皮書第 10 節寫，傳統銀行靠限制資訊存取來保護隱私；比特幣因為必須把交易公開宣布，不能用同一套方法。「公眾看得到有人把一筆金額付給另一個人」，只是不一定看得出是誰。[來源：比特幣白皮書第 10 節](https://bitcoin.org/bitcoin.pdf)

因此，鏈上並沒有一份「交易密文」等人將來解開。說「比特幣交易會被解密」，是把加密通訊的詞彙，套到已經公開的帳本上，這會誤導。

比特幣這邊真正被討論的風險是：**已經出現在鏈上的公鑰**。BIP-360 說明，密碼學相關的量子電腦若能有效運行 Shor 演算法，就可以從公鑰推出私鑰；「長期暴露」攻擊針對的是鏈上已暴露的資料，例如已暴露的公鑰，攻擊者有較長時間可以計算。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) BIP-360 並寫：P2PK、重複使用過的輸出、以及 Taproot（bc1p 開頭）對長期暴露是脆弱的；P2PKH、P2SH、P2WPKH、P2WSH 這類輸出，一旦腳本露出公鑰，也會變得脆弱。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

BIP-361 還寫：截至 2026-03-01，超過 34% 的比特幣已在鏈上露出公鑰，那些輸出在出現足夠強的量子電腦時可能被竊取。[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 這個「34%」是提案文中的數字，本文**沒有獨立重算**，只轉述來源。

以上都是「若未來出現足夠能力的機器」時的風險描述，不是說今天私鑰已經被推出。聯合聲明也沒有說現行密碼已被立即而廣泛地破解。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

### 銀行和比特幣誰比較危險？

兩邊目前都沒有被攻破的公開證據；截至 2026-12-13 沒有公開被證實的實際攻擊。比較有根據的差別，不是「誰比較難被破」，而是**誰比較慢完成升級、以及風險長在哪裡**。

先說「沒有被攻破」這一面（截至 2026-12-13 沒有公開被證實的實際攻擊）。聯合聲明的評估是：近期進展對那些密碼學「不構成立即而廣泛的威脅」。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) 這份聲明涵蓋的是通訊與數位基礎設施，不是單指某一條鏈。NSA 同一天要國家安全系統立刻加速轉換，也沒有宣布哪一種現行算法已經被現場破解。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

再說升級怎麼做。銀行、政府這類由機構營運的系統，升級是系統擁有者與營運者的內部工作。NSA 的對象就是「擁有者、營運者和供應商」，要他們盤點密碼依賴、排出轉換計畫並開始執行。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 口語上有人會說「總部可以統一換金鑰」：這是為了好懂的比喻，**不是政府公告的原句**。各家銀行實際上如何輪換金鑰，本文沒有逐一查它們的技術文件。

比特幣不一樣。第一，改共識規則要全網一起升級，歷史上協調錢包、交易所、礦工和保管方往往要花好幾年。[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 第二，即使用戶端準備好了，持有人通常還要把幣轉到新的輸出類型。BIP-360 把遷移寫成：使用者可以把腳本樹遷到 P2MR，「只要求把幣移到一個簡單的簽章腳本」。[來源：BIP-360 Security](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) BIP-361 的時程表更把「誰必須行動」寫成「所有持有或接收 BTC 的人」；在它規劃的 B 階段之後，寄件人與收件人都需要已升級的錢包。[來源：BIP-361 Specification](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)

風險面上也不完全一樣。機構持有的加密通訊，要面對「現在收集、以後解密」。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 比特幣要面對的是已暴露公鑰的長期風險，以及地址重複使用會讓本來較安全的輸出類型也露出公鑰。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) 這兩種風險都該被認真對待，但不該混成同一句話。

所以，持平的說法是：

- 截至 2026-12-13，兩邊都沒有公開被證實的實際攻擊。
- 銀行等機構可以由營運單位在內部推動轉換，速度相對可以集中決策。
- 比特幣要先有全網共識，再由使用者把幣遷到新地址，所以升級較慢、協調成本較高。
- 這不是在比較「誰的密碼比較硬」，更不是投資建議。BIP-360 與 BIP-361 目前都還是草案，上面關於「搬到新地址」的句子，是在說明未來規則若通過會怎麼走，**不是叫讀者現在就操作**。

### 比特幣和 Stacks 已經抗量子了嗎？

還沒有。

比特幣目前討論最多的抗量子提案是 BIP-360，現在的名稱是 Pay-to-Merkle-Root（P2MR）。[來源：BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki)

截至 2026-12-09，BIP-360 的狀態是 Draft（草案），類型是共識層的軟分叉規格，文件裡沒有啟用日期。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [來源：BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki)

BIP-360 本身不包含抗量子簽章；它處理的是「長期暴露」這一類攻擊，短暴露與後量子簽章要另案。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

另一個提案 BIP-361（舊簽章退場）截至 2026-12-09 也是 Draft，類型是 Informational，而且它的前提是「另一個尚未出現的後量子簽章 BIP」。[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)

SHRINCS 是一個雜湊式簽章草案，截至 2026-12-09 在比特幣 BIP 清單裡沒有編號。[來源：BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki) [來源：SHRINCS 草案倉庫](https://github.com/SHRINCS/shrincs-bip)

2026-12-04 05:22 台北時間，九位比特幣開發者以個人身分，在 Delving Bitcoin 發表聯合聲明，寫道：「We are making the availability of post-quantum signatures in Bitcoin our top priority.」（我們把讓比特幣可以使用後量子簽章列為最高優先）。他們說目前不知道有任何具體的攻擊，也沒有非公開的資訊；目標是在 2027 年 1 月底前擬出一組提案，包含後量子簽章方案、它如何整合進比特幣腳本，以及至少一種新的輸出類型；這些提案會公開審查，是否採用取決於比特幣使用者。這份聲明沒有設定啟用日期。[來源：Delving Bitcoin 聯合聲明，2026-12-04](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166)

Stacks 這邊，官方在 2026-11-11 寫過：工程師用 Lamport 一次性簽章，在主網完成一筆 sBTC 轉帳實驗。[來源：Stacks Labs，2026-11-11](https://www.stacks.co/blog/the-first-post-quantum-sbtc-transfer-on-stacks-mainnet)

同一篇官方文章寫明，這個做法沒有做協定升級；團隊接下來才要評估後量子簽章方案和遷移做法。[來源：同上](https://www.stacks.co/blog/the-first-post-quantum-sbtc-transfer-on-stacks-mainnet)

截至 2026-12-09，SIP 清單仍沒有後量子相關的 SIP。不過 Stacks Labs 在 2026-12-04 公布了後量子路線圖：STX 持有人與 Stacks 上的資產，目標在 2027 年 4 月前有後量子保護；路線圖也寫「未來幾週」會把這些升級帶進 SIP 流程，「已有一份草稿在進行中」。[來源：SIP 清單](https://github.com/stacksgov/sips/blob/main/README.md) [來源：Stacks 後量子路線圖，2026-12-04](https://www.stacks.co/blog/next-on-the-stacks-pq-roadmap-protected-block-production-and-assets-by-april-2027)

比較準確的說法是：兩邊都有人在討論和研究，但都還沒有完成上線。

### Stacks 4.1 是後量子升級嗎？

不是。

Stacks 4.1（對應 SIP-046）的內容是：新合約預設使用新版 Clarity 7、把 sBTC 存款地址換成新格式（v2），以及移除已經失效的舊比特幣操作。[來源：Stacks Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) [來源：4.1.0 發佈說明](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0)

官方寫明：一般 STX 或 BTC 持有人不必做任何事；節點、礦工和簽署者必須使用 4.1.0；官方在生效後的文章寫「If you haven't upgraded, do so now」。[來源：Stacks Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) [來源：4.1.0 發佈說明](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0) [來源：Stacks Labs，Stacks 4.1 is live](https://www.stacks.co/blog/stacks-4-1-is-live)

Stacks 4.1 已在比特幣區塊 979,500 生效，生效區塊時間為 2026-12-10 11:34（台北時間）。Stacks Labs 在〈Stacks 4.1 is live〉寫道：「Stacks 4.1 activated today at Bitcoin block 979,500。」[來源：Stacks Labs，Stacks 4.1 is live](https://www.stacks.co/blog/stacks-4-1-is-live) [來源：Hiro 主網 burn 區塊 979,500](https://api.hiro.so/extended/v2/burn-blocks/979500)

測試網的 4.1 已經生效。生效高度是測試網 burn 區塊 45,300；這個區塊的時間是 2026-12-04 01:07 台北時間（2026-12-03 17:07 UTC）。官方部落格時間軸上的「Nov 25, 2026: Testnet and staking testnet upgraded」，指的是測試網完成升級，不是 4.1 在測試網生效的日期。[來源：Stacks Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) [來源：4.1.0 發佈說明](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0) [來源：Hiro 測試網 burn 區塊 45,300](https://api.testnet.hiro.so/extended/v2/burn-blocks/45300)

截至 2026-12-09 13:05 台北時間，測試網 burn 高度是 47,266，已超過 45,300；測試網節點回報的版本是 4.1.0，目前的 epoch 是 Epoch41。[來源：Hiro 測試網 API](https://api.testnet.hiro.so/v2/info) [來源：Hiro 測試網 PoX 資料](https://api.testnet.hiro.so/v2/pox)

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

截至 2026-12-09，SIP 清單裡沒有 PoX-6 的 SIP。[來源：SIP 清單](https://github.com/stacksgov/sips/blob/main/README.md)

所以：2027 是官方寫下的目標，不是已經排定的上線日。

### 比特幣已經被攻破了嗎？AI 是不是破解了密碼學？

截至 2026-12-13 沒有公開被證實的實際攻擊，也不要把「政府要加速升級」說成「現在已經被破解」。

2026-12-02 聯合聲明寫：美國的前沿 SI 公司已揭露「影響部分現用密碼學安全」的發現；「我們目前的評估，在與這些科技公司諮商後，是近期 SI 進展對那些密碼學不構成立即而廣泛的威脅。」[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

同一份聲明也說，由於進展很快，業界和政府應盡快升級。[來源：同上](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

同一天，NSA 另發新聞稿，建議國家安全系統立刻加速轉換到後量子密碼，並寫這些發現「加上既有的量子運算疑慮，對保護敏感資訊的密碼系統構成重大威脅」。[來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

請注意：NSA 新聞稿的對象是國家安全系統；兩份文件都沒有點名是哪家公司、哪個演算法，也沒有提到比特幣。本文只引用原文，不替兩份文件的語氣做額外解釋。[來源：NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

OpenAI 與 Anthropic 在 2026-12-05 發表的聯合聲明說，他們各自發現的弱點「與 Anthropic 近期的格密碼論文無關」，並說政府 12 月 2 日的公告指的就是這些發現。具體是哪一種密碼學、哪一個演算法，沒有公開。[來源：OpenAI／Anthropic 聯合聲明，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography) [來源：OpenAI 刊登的同一份聲明](https://openai.com/index/joint-statement-recent-advances-cryptography/)

另外，也有人把討論收成「AI 會猜出比特幣的密碼」。截至 2026-12-13 沒有公開被證實的實際攻擊顯示比特幣簽章已被偽造或破解。OpenAI 與 Anthropic 12/5 說，他們在測試未發布的模型時，各自發現某些保護網際網路的密碼學有數學上的弱點，這些弱點一直存在；他們說不影響 NIST 的後量子標準，也不是對大眾的立即威脅，但沒有點名是哪一種演算法。[來源：OpenAI／Anthropic 聯合聲明，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography) 比特幣開發者在 12/8 06:53 台北時間的設計提案裡寫到，他們對 secp256k1（比特幣使用的橢圓曲線）的離散對數問題「信心似乎在下降」。這是他們的原話，不代表已有攻擊被證實；這個弱點是否適用於比特幣、強度多大，目前沒有公開資料，屬於未確認。[來源：Delving Bitcoin 設計提案，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)

要準備的風險有兩種：一是將來若出現足夠強的量子電腦，可能從鏈上已公開的公鑰推出私鑰；二是這次被提到的數學弱點，如果適用於比特幣的曲線，也可能被傳統電腦利用，但後者的細節還沒公開。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [來源：ONCD／NSA／CISA 聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)

### Muneeb 說的「六個月」是官方時程嗎？

不是。

Stacks 創辦人 Muneeb 在 2026-12-03 03:47 UTC（11:47 台北時間）發了一則長文貼文，評論當天的密碼學新聞。[來源：Muneeb 的 X 貼文](https://x.com/muneeb/status/2128335217626935665)

他在這則貼文裡寫到：接下來六個月非常重要；開源模型大約六個月後可能追上目前的前沿模型，實驗室私下揭露的內容也可能被重現；到那時，升級路徑需要走得更遠。他並認為比特幣需要加快腳步。[來源：Muneeb 的 X 貼文，2026-12-03](https://x.com/muneeb/status/2128335217626935665)

我核對過 2026-12-02 的兩份政府原文，裡面都沒有「六個月」這個數字，也沒有提到比特幣。[來源：聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) [來源：NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

所以：「六個月很關鍵」應標成 **Muneeb 的說法／個人判斷**，不要說成政府時程，也不要說成「六個月後就會出事」。

他在同一則貼文裡還談到私下揭露「很可能不是格密碼論文」、以及一支可貢獻給 Bitcoin Core 的私人小團隊。「很可能不是格密碼論文」這一點，後來與 12/5 OpenAI／Anthropic 聯合聲明所說「這些弱點與 Anthropic 近期的格密碼論文無關」一致；私人小團隊的說法仍無法公開查證，本文不採用。[來源：OpenAI／Anthropic 聯合聲明，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography)

不同機構後來各自訂了時間，都不是「六個月」這個數字：

- **比特幣開發者：** 九位開發者 12/4 說，目標在 2027 年 1 月底前擬出一組後量子提案；沒有啟用日期。[來源：Delving Bitcoin，2026-12-04](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166)
- **Google Chrome：** 自 2027 年 3 月 15 日起，Chrome 打算不再信任使用 ECDSA P-256（secp256r1）的憑證機構金鑰。這是網站憑證的事，不是比特幣的事。[來源：Google 安全部落格，頁面日期 2026-12-03](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- **OpenAI 與 Anthropic：** 把自家系統的遷移，從好幾年後提前到 2027 年上半年，關鍵系統更早完成。[來源：OpenAI／Anthropic 聯合聲明，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography)
- **Stacks：** 後量子路線圖的目標是 2027 年 4 月（區塊簽章與後量子 vault）。[來源：Stacks 後量子路線圖，2026-12-04](https://www.stacks.co/blog/next-on-the-stacks-pq-roadmap-protected-block-production-and-assets-by-april-2027)

### 為什麼要提早準備後量子升級：四點說明

**1. 依現行的密碼學假設，傳統電腦無法從比特幣的公鑰推出私鑰；被討論的主要威脅，是將來足夠強的量子電腦。**
Glassnode 的研究寫：「Under current cryptographic assumptions, a public key can be safely known because deriving the private key from it is computationally infeasible.」（依現行密碼學假設，公鑰可以被知道，因為從它推出私鑰在計算上不可行。）同一段接著寫，量子方面的疑慮是：足夠強的「密碼學相關量子電腦」，使用 Shor 演算法，原則上可以從已知的公鑰還原私鑰。[來源：Glassnode 研究，2026-05-20](https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/) BIP-360 也把密碼學相關量子電腦的主要威脅，寫成可能打破保護比特幣簽章的關鍵密碼學假設，並說明 Shor 演算法能讓量子電腦比傳統方法快指數級地解離散對數問題。[來源：BIP-360 Motivation](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)

**2. 這個「安全」有前提：沒有出現新的數學弱點。**
OpenAI 與 Anthropic 在 2026-12-05 的聯合聲明說，他們在測試未發布的模型時，各自發現「某些保護網際網路的密碼學」有弱點，這些弱點「在底層數學裡，而且一直存在」；他們說不影響 NIST 的後量子標準，也不是對大眾的立即威脅，但沒有點名是哪一種演算法。[來源：OpenAI／Anthropic 聯合聲明，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography) 比特幣開發者 12/8 的設計提案也寫到，對 secp256k1 的離散對數問題「信心似乎在下降」。[來源：Delving Bitcoin，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) 這個弱點是否適用於比特幣的曲線，目前沒有公開資料（未確認）。所以本文只說「截至 2026-12-13 沒有公開被證實的實際攻擊」，不說「絕對安全」。九位比特幣開發者 12/4 的聯合聲明也寫：「We are not aware of any concrete attacks, and have no non-public information, but feel the time to act is now.」（我們不知道有任何具體的攻擊，也沒有非公開的資訊，但認為現在就是行動的時候。）[來源：Delving Bitcoin 聯合聲明，2026-12-04](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166)

**3. 升級要花好幾年，所以不能等量子電腦出現才開始。**
BIP-361 寫：「Coordinating wallets, exchanges, miners and custodians historically takes years.」（協調錢包、交易所、礦工和保管方，歷史上往往要花好幾年。）[來源：BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) 12/4 的開發者聯合聲明說，他們打算在 2027 年 1 月底前擬出一組提案，而且「這些提案會公開審查，是否採用取決於比特幣使用者」；聲明沒有設定啟用日期。[來源：Delving Bitcoin 聯合聲明，2026-12-04](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166)

**4. 公鑰已經公開在鏈上的幣，是將來最早可能被鎖定的部分，因此更需要提早準備。**
BIP-360 把「長期暴露」攻擊說明為：針對鏈上已暴露資料（例如已暴露的公鑰）的攻擊，攻擊者有很長的時間可以計算，這很可能是最早出現的量子攻擊。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) Glassnode 在 2026-11-10 的官方貼文寫：全部比特幣的 35.4%（712 萬枚）有可見的公鑰，是將來量子電腦可能鎖定的部分；其中 25.8% 的供應量因地址重複使用而暴露；「Moving those coins to a fresh address ends this exposure.」（把這些幣移到新地址，就能結束這種暴露。）[來源：Glassnode 官方 X 貼文，2026-11-10](https://x.com/glassnode/status/2120148394287280471) Glassnode 較早的研究（2026-05-20）寫的是 604 萬枚（30.2%）。[來源：Glassnode 研究，2026-05-20](https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/)
請注意：這是在說明「將來若出現足夠強的量子電腦」時，哪些幣比較早暴露，**不是叫讀者現在就搬幣**。要轉到哪一種新的地址類型，取決於將來通過的規則；BIP-360、BIP-361 目前都還是草案。

### 比特幣的安全，是只靠單一演算法嗎？

不是。比特幣的安全不是押在單一演算法上，而是密碼學、經濟激勵、分散驗證三層互相補位，並且可以靠社群共識以軟分叉升級密碼學。截至 2026-12-13 沒有公開被證實的實際攻擊；但多位 Bitcoin Core 開發者已把更換簽章列為最高優先。比特幣的韌性來自「可以被檢驗、可以被升級」，不是「保證不會被破」。以下整理 Bitcoin Core 開發者、密碼學家與產業先進的第一手發言，是個人整理，不是他們的共同聲明。

**第一層：密碼學。** 簽章證明「這筆錢是持有人授權花出的」，雜湊把區塊與腳本串起來。Bitcoin Core 開發者 Pieter Wuille 解釋，如果地址放的是公鑰的雜湊，公鑰要到花錢的那一刻才會公開；但他也直說，這個常被提到的優點「最多只是邊際效果，最差還會給人錯誤的安全感」，因為地址常被重複使用、公鑰也常被分享，花錢時還是會露出來。[來源：Pieter Wuille，2020](https://bitcoin.stackexchange.com/revisions/95133/3) 所以重點是：密碼學能不能換。Adam Back 提醒，比特幣以前就換過雜湊（從 P2SH 的 RIPEMD-160 到 P2WSH 的 SHA-256），也加過新的簽章（Schnorr）。[來源：Adam Back，2026-12-09](https://x.com/adam3us/status/2130371207677546855) Satoshi 在 2010 年也寫過，如果 SHA-256 完全被破，大家可以約定出事前的誠實鏈，鎖定它，再換新的雜湊函數繼續走。[來源：Satoshi Nakamoto，Bitcointalk，2010](https://bitcointalk.org/index.php?topic=191.msg1585#msg1585)

**第二層：經濟激勵。** 白皮書寫道，只要誠實節點合計掌握的算力多過任何合謀的攻擊者節點，系統就是安全的；手上有大量算力的人，照規則挖礦拿到新幣，通常比破壞系統和自己財富的有效性更划算。[來源：比特幣白皮書第 6 節](https://bitcoin.org/bitcoin.pdf) Adam Back 的說法是「比特幣靠的是經濟博弈，不是一廂情願」。[來源：Adam Back，2025-09-19](https://x.com/adam3us/status/1968995718267376085) 不過 Jameson Lopp 的博弈分析也補上誠實的一面：這個激勵不是無條件的，在手續費低或礦工算力低時，礦工有誘因繼續誠實延伸區塊鏈；但掌握超過一半網路算力的礦工，不需要多少誘因就可能重組區塊鏈。[來源：Jameson Lopp，2026-05-21](https://blog.lopp.net/quantum-attack-game-theory/)

**第三層：分散驗證。** Pieter Wuille 寫道，網路上「經濟上有分量的全節點」決定了網路的規則；礦工的工作是做出符合這些規則的區塊，違規的區塊會被網路拒絕，礦工也就失去那些區塊的收入。[來源：Pieter Wuille，2017](https://bitcoin.stackexchange.com/posts/51403/revisions) Andreas Antonopoulos 也說，權威且獨立地驗證交易，就是自己跑節點的原因。[來源：Andreas Antonopoulos，2018](https://www.youtube.com/watch?v=KAhY2ymI-tg) Jameson Lopp 則提醒，決定比特幣未來的不是節點數量，而是經濟多數的節點；如果經濟上有分量的節點因集中而變少，協定的治理會變得更集中、更脆弱。[來源：Jameson Lopp，2024-11-03](https://blog.lopp.net/on-ossification/)

**三層合起來看。** 要偷錢，得先破簽章；要改寫歷史，得付出算力成本；要改規則，還得讓經濟上有分量的全節點接受。Wuille 也說明，軟分叉需要算力多數，加上經濟上有分量的節點採用執行新規則的程式；特定軟體的開發者並不能直接控制這兩邊。[來源：Pieter Wuille，2017](https://bitcoin.stackexchange.com/posts/51403/revisions) Matt Corallo 在 12/11 也重申，這類變更必須像其他提案一樣，是社群同意的軟分叉。[來源：Matt Corallo，2026-12-11](https://x.com/TheBlueMatt/status/2131358907545031038)

**但「有韌性」不等於「不會被破」。** 三層不是三個彼此獨立的保險：如果簽章層真的被破，全節點只能檢查簽章是否有效，經濟激勵也擋不住公鑰已經暴露的幣被盜。十位開發者 12/8 的密碼學升級設計提案也寫到，比特幣誕生時帶著一組密碼學假設，至今沒有任何一個被移除。[來源：Delving Bitcoin 設計提案，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)

12/9 到 12/12，開發者之間的看法有明顯分歧：

- **Tim Ruffing（Bitcoin 簽章函式庫維護者之一）12/12：** 寫道我們其實不知道情況有多糟，但很嚴重的攻擊「完全在可能範圍內」，主張盡快離開 secp256k1；如果等到有證明才行動，就會由對方決定比特幣何時遷移。他也寫，發現新攻擊本身，不代表今天就有人能破解金鑰。[來源：Tim Ruffing，Delving Bitcoin，2026-12-12](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588)
- **Jonas Nick（Bitcoin 開發者）12/9：** 寫道他不再認為 AI 找到 secp256k1 實用攻擊是「非常不可能」，應該為那種情況做準備；同時說這不是呼籲倉促的軟分叉，但現在該在比特幣生態裡建立共識。[來源：Jonas Nick，2026-12-09](https://x.com/n1ckler/status/2130680475710550502)
- **Jameson Lopp 12/7：** 在文章中認為，近期的橢圓曲線（ECC）疑慮看起來是被過度渲染的 FUD。這是他的判斷。[來源：Jameson Lopp，2026-12-07](https://blog.lopp.net/kill-the-curve-or-no-coin-left-behind/)
- **Robin Linus 12/8：** 在設計提案的討論串裡寫，沒有附上可獨立驗證證據的「密碼學緊急狀況」說法，應被視為對比特幣社會層的潛在攻擊。[來源：Robin Linus，Delving Bitcoin，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)
- **Matt Corallo（Bitcoin Core 開發者）12/11：** 也寫到，讓所有人現在就改用真正的後量子密碼學，很可惜並不實際。[來源：Matt Corallo，2026-12-11](https://x.com/TheBlueMatt/status/2131358907545031038)

這些看法對急迫程度不同，共同點是：如果簽章層真的出事，經濟激勵擋不住「公鑰已經暴露」的幣被盜，所以不重複使用地址，加上密碼學能夠升級，才是關鍵。比特幣的特點是升級比較慢，因為要協調錢包、礦工、交易所與使用者；換來的是規則不會被單方面改寫。這是在說升級方式，不是說比特幣比較難被破。

### 一般人最容易講錯的句子

1. 「這次是比特幣特有的危機。」——錯。公告涵蓋通訊、基礎設施與多個產業，沒有點名比特幣。
2. 「比特幣交易會被解密。」——錯。交易是公開宣布的；要留意的是已公開的公鑰。
3. 「比特幣比銀行更難被破。」——沒有根據。差別是升級速度與協調方式。
4. 「4.1 是為了抗量子。」——錯。
5. 「六個月後就會出事。」——那是 Muneeb 的個人推估，政府文件沒有這個數字。
6. 「BIP-360 已經通過或已啟用。」——錯。截至 2026-12-09 仍是 Draft。[來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)
7. 「PoX-6 明年一定上線。」——錯。2027 是官方目標，不是已確認的啟用日。
8. 「所以現在應該立刻搬幣／買賣。」——本文沒有這樣的建議；相關提案仍是草案。
9. 「AI 會猜出比特幣的密碼／AI 快要破解簽章。」——截至 2026-12-13 沒有公開被證實的實際攻擊。OpenAI 與 Anthropic 12/5 說他們發現某些現用密碼學的數學弱點，但沒有點名演算法；這個弱點是否適用於比特幣，目前沒有公開資料。要準備的風險有兩種：將來量子電腦可能從已公開的公鑰推出私鑰，以及這次被提到的數學弱點若適用於比特幣曲線、也可能被傳統電腦利用。[來源：OpenAI／Anthropic 聯合聲明，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography) [來源：BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [來源：Delving Bitcoin 設計提案，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)
10. 「比特幣的安全靠三層防護，所以不會被破。」——前半句可以成立：安全是密碼學、經濟激勵、分散驗證三層互相補位。後半句不成立：如果簽章層真的被破，另外兩層擋不住公鑰已暴露的幣被盜；開發者之間對急迫程度也有分歧。比較準確的是：韌性來自「可以被檢驗、可以被升級」，不是「保證不會被破」。

## 已確認（截至 2026-12-13）

- 12/2 兩份政府公告的適用範圍是通訊、數位基礎設施、國家安全系統、關鍵基礎設施，以及科技、金融服務等產業；原文沒有提到比特幣。[NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- NSA 寫對手已在收集加密資訊、等能力出現後再解密；這是針對加密資料。[NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- 比特幣交易必須公開宣布，公眾看得到轉帳金額。[白皮書第 10 節](https://bitcoin.org/bitcoin.pdf)
- BIP-360 將主要量子風險說明為從已暴露公鑰推出私鑰；並列出對長期暴露脆弱的輸出類型，以及「露出公鑰後才變脆弱」的類型。[BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)
- BIP-361 寫：協調分散參與者歷史上往往要花好幾年；持有或接收 BTC 的人在其規劃時程中必須行動。[BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)
- BIP-360 現名 P2MR，狀態 Draft，本身不含抗量子簽章，沒有啟用日期。[BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki)
- BIP-361 狀態 Draft，且需要另一個尚未出現的後量子簽章 BIP。[BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki)
- SHRINCS 在 BIP 清單裡沒有編號。[BIP 清單](https://raw.githubusercontent.com/bitcoin/bips/master/README.mediawiki)
- Stacks 的 Lamport 實驗不改共識、也不改 sBTC 保管；後續是評估。[Labs，2026-11-11](https://www.stacks.co/blog/the-first-post-quantum-sbtc-transfer-on-stacks-mainnet)
- 截至 2026-12-09，SIP 清單仍沒有後量子 SIP，也沒有 PoX-6 SIP；Stacks Labs 12/4 公布後量子路線圖，目標 2027 年 4 月，並說一份 SIP 草稿在進行中。[SIP 清單](https://github.com/stacksgov/sips/blob/main/README.md) [Stacks 後量子路線圖，2026-12-04](https://www.stacks.co/blog/next-on-the-stacks-pq-roadmap-protected-block-production-and-assets-by-april-2027)
- 4.1 不是後量子升級；主網生效高度 979,500；一般持有人不必操作；已在區塊 979,500 生效，生效區塊時間 2026-12-10 11:34（台北時間）。[Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) [4.1.0](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0) [主網 API](https://api.hiro.so/v2/info) [Stacks 4.1 is live](https://www.stacks.co/blog/stacks-4-1-is-live)
- 2026-12-09 13:05 台北時間：主網 burn 高度 979,366（生效前的快照）；2026-12-11 13:40 台北時間主網 burn 高度 979,646；主網 epoch：Epoch41；測試網 burn 高度 47,266。測試網 4.1 已在 burn 區塊 45,300 生效（該區塊時間 2026-12-04 01:07 台北時間）；官方時間軸的 2026-11-25 是測試網完成升級的日期。[Hiro 測試網 burn 區塊 45,300](https://api.testnet.hiro.so/extended/v2/burn-blocks/45300) [主網 API](https://api.hiro.so/v2/info) [測試網 API](https://api.testnet.hiro.so/v2/info) [Labs，2026-12-03](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect)
- 2030 路線圖是 2026-10-07 發表的官方願景。[Satoshi Upgrades](https://www.stacks.co/blog/what-are-the-satoshi-upgrades-muneeb-alis-three-frontier-plan-for-stacks-through-2030)
- PoX-6 官方自稱為研究與開發、不是承諾；2027 為目標；還沒有 SIP。[PoX-6](https://www.stacks.co/blog/auction-based-self-custodial-bitcoin-staking-pox-6)
- 聯合聲明：沒有立即而廣泛的威脅，同時要加快升級；兩份政府原文都沒有「六個月」。[聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) [NSA](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- 2026-12-02，亞馬遜、Anthropic、Apple、Cloudflare、Google、微軟、OpenAI 與 Oracle 發表聯合聲明，支持盡快遷移到 NIST 後量子密碼標準，並寫正在協助把改變實作到網際網路上；原文沒有提到比特幣，也不是在替比特幣背書已經抗量子。[OpenAI 刊登](https://openai.com/index/joint-statement-post-quantum-cryptography/) [Anthropic 刊登](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography/)
- 截至 2026-12-13 沒有公開被證實的實際攻擊。OpenAI 與 Anthropic 12/5 說各自發現某些現用密碼學的數學弱點，演算法沒有公開；要準備的風險有兩種：將來量子電腦可能從已暴露公鑰推出私鑰，以及這次的數學弱點若適用於比特幣曲線、也可能被傳統電腦利用。[OpenAI／Anthropic，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography) [比特幣開發者聯合聲明，2026-12-04](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166) [BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki)
- OpenAI 與 Anthropic 12/5 聯合聲明：他們發現的弱點與 Anthropic 近期的格密碼論文無關；政府 12/2 公告指的是這些發現；演算法沒有公開。[OpenAI／Anthropic，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography)
- 九位比特幣開發者 12/4 聯合聲明：後量子簽章是最高優先；目標 2027 年 1 月底前擬出一組提案；他們說目前不知道有任何具體攻擊。[Delving Bitcoin](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166)
- Chrome 自 2027-03-15 起，打算不再信任使用 ECDSA P-256 的憑證機構金鑰。[Google 安全部落格](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- OpenAI 與 Anthropic 把自家系統的遷移提前到 2027 年上半年。[OpenAI／Anthropic，2026-12-05](https://www.anthropic.com/news/joint-statement-cryptography)
- sBTC v1 存款「最早」2026-12-19 才停止，不是已確定的停用日。[Builders note，2026-11-11](https://forum.stacks.org/t/builders-note-these-sbtc-security-enhancements-ahead)
- Glassnode 官方：2026-05-20 研究寫 604 萬枚 BTC（30.2%）的公鑰已可見；2026-11-10 官方 X 貼文寫 712 萬枚（35.4%）。兩者都是 Glassnode 自己發布的數字，日期不同。[Glassnode 研究](https://research.glassnode.com/measuring-bitcoins-quantum-exposed-supply/) [Glassnode X，2026-11-10](https://x.com/glassnode/status/2120148394287280471)
- 12/4 聯合聲明由九位開發者以個人身分署名，包括 Pieter Wuille（@sipa）與 Matt Corallo（@MattCorallo）；他們打算在 2027 年 1 月底前擬出一組提案。[Delving Bitcoin](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166)
- 比特幣的安全不是押在單一演算法上：白皮書以誠實算力多數與經濟誘因說明安全性，節點只接受有效區塊。[比特幣白皮書](https://bitcoin.org/bitcoin.pdf)
- Pieter Wuille 2020：地址放公鑰的雜湊，公鑰在花錢前不會公開；但他認為這個優點「最多只是邊際效果，最差還會給人錯誤的安全感」。[Pieter Wuille，2020](https://bitcoin.stackexchange.com/revisions/95133/3)
- Pieter Wuille 2017：網路規則由「經濟上有分量的全節點」決定；違規區塊會被拒絕，礦工失去收入；軟分叉需要算力多數加上經濟上有分量的節點採用。[Pieter Wuille，2017](https://bitcoin.stackexchange.com/posts/51403/revisions)
- Satoshi 2010：若 SHA-256 完全被破，大家可以約定出事前的誠實鏈，再換新雜湊繼續。[Bitcointalk，2010](https://bitcointalk.org/index.php?topic=191.msg1585#msg1585)
- Adam Back 12/9：比特幣以前換過雜湊（P2SH 的 RIPEMD-160 到 P2WSH 的 SHA-256），也加過 Schnorr 簽章。[Adam Back，2026-12-09](https://x.com/adam3us/status/2130371207677546855)
- Adam Back 2025：比特幣靠經濟博弈，不是一廂情願。[Adam Back，2025-09-19](https://x.com/adam3us/status/1968995718267376085)
- Jameson Lopp 2026-05-21：經濟激勵有邊界，超過一半算力的礦工不需要多少誘因就可能重組區塊鏈。[Jameson Lopp，2026-05-21](https://blog.lopp.net/quantum-attack-game-theory/)
- Andreas Antonopoulos 2018：權威且獨立地驗證交易，是自己跑節點的原因。[Andreas Antonopoulos，2018](https://www.youtube.com/watch?v=KAhY2ymI-tg)
- Jameson Lopp 2024：決定未來的是經濟多數的節點；有分量的節點變少，治理會更集中、更脆弱。[Jameson Lopp，2024-11-03](https://blog.lopp.net/on-ossification/)
- 十位開發者 12/8 設計提案：比特幣的密碼學假設至今沒有任何一個被移除。[Delving Bitcoin，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)
- Robin Linus 12/8：沒有可獨立驗證證據的「密碼學緊急狀況」說法，應被視為對比特幣社會層的潛在攻擊。[Delving Bitcoin，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)
- Jonas Nick 12/9：不再認為 AI 找到 secp256k1 實用攻擊是「非常不可能」，應為那種情況做準備；但不是呼籲倉促軟分叉。[Jonas Nick，2026-12-09](https://x.com/n1ckler/status/2130680475710550502)
- Matt Corallo 12/11：這類變更必須像其他提案一樣，是社群同意的軟分叉；讓所有人現在就改用真正的後量子密碼學並不實際。[Matt Corallo，2026-12-11](https://x.com/TheBlueMatt/status/2131358907545031038)
- Tim Ruffing 12/12：很嚴重的攻擊「完全在可能範圍內」，主張盡快離開 secp256k1；同時寫發現新攻擊本身不代表今天就有人能破解金鑰。[Delving Bitcoin，2026-12-12](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588)
- Jameson Lopp 12/7：認為近期的 ECC 疑慮看起來是被過度渲染的 FUD（他的判斷）。[Jameson Lopp，2026-12-07](https://blog.lopp.net/kill-the-curve-or-no-coin-left-behind/)

## 未確認

- BIP-361 所寫「截至 2026-03-01，超過 34% 的比特幣已露出公鑰」：只確認提案文如此寫，本文未獨立計數。
- 「銀行總部統一換金鑰」：不是政府或 BIP 原句，是對「擁有者與營運者在內部推動轉換」的白話比喻；各銀行實際金鑰管理流程未查。
- 「資源和討論變多是一起升級的機會」：價值判斷，不是政府原話。
- Muneeb「未來六個月很關鍵」：他的個人預測，不是政府時程。
- Muneeb 提到的「可貢獻給 Bitcoin Core 的私人小團隊」：未核實。
- SIP-046「100% 贊成」：只有 Labs 的說法，沒有找到獨立公布的計票結果。
- OpenAI／Anthropic 所說的數學弱點，是否適用於比特幣的 secp256k1 曲線、強度多大：演算法沒有公開，未確認。
- 主網 4.1 的生效區塊高度 979,500 與生效區塊時間 2026-12-10 11:34（台北時間）：已確認，來源是官方〈Stacks 4.1 is live〉與 Hiro 的 burn 區塊資料。
- 12/9 到 12/12 開發者對 secp256k1 風險急迫程度的分歧：各自的發言已核對原文，但哪一方判斷正確，目前沒有公開可驗證的證據，本文不下結論。
- 「三層互相補位」是整理者綜合多份第一手來源的概括，不是某一位開發者的原句。

## 事實核對表

| 主張 | 判定 | 來源 |
|---|---|---|
| 12/2 公告適用於通訊、基礎設施、國家安全系統與多個產業，不是只針對比特幣 | 確認 | [NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) |
| 「現在收集、以後解密」針對加密資料，不是比特幣交易密文 | 確認 | [NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ；對照白皮書 [比特幣白皮書](https://bitcoin.org/bitcoin.pdf) |
| 比特幣對應風險是已暴露公鑰可能在未來被推出私鑰 | 確認（為草案的技術說明，不是「已經發生」） | [BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) |
| 升級往往要花好幾年；比特幣要全網共識與使用者遷移 | 確認（為 BIP 草案與歷史協調的表述） | [BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) [BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) |
| 準確對照是「升級比較慢」，不是「比較難被破」 | 確認為概括 | [NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) [BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) |
| BIP-361 的 34% 已露公鑰 | 未獨立核實 | [BIP-361](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki) |
| 「銀行總部統一換金鑰」為原文 | 未確認（白話比喻） | 對照 [NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) |
| 八家公司 12/2 聯合聲明支持盡快遷移到 NIST 後量子標準；原文未提比特幣，不是替比特幣背書已抗量子 | 確認 | [OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/) [Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography/) |
| 截至 2026-12-13 沒有公開被證實的實際攻擊 | 確認（為開發者聯合聲明與兩家 AI 公司聲明的表述；「沒有公開」不等於「已證明沒有弱點」） | [Delving Bitcoin](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166) [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) |
| 要準備的風險有兩種：將來量子電腦可能從已暴露公鑰推出私鑰；這次的數學弱點若適用於比特幣曲線，也可能被傳統電腦利用 | 量子一項確認（BIP-360 的技術說明）；數學弱點是否適用於比特幣：未確認 | [BIP-360](https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki) [Delving Bitcoin](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) |
| OpenAI／Anthropic 12/5：弱點與 Anthropic 近期的格密碼論文無關；政府 12/2 公告指的是這些發現 | 確認 | [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) |
| 比特幣開發者 12/4：後量子簽章最高優先；2027 年 1 月底前擬出提案 | 確認 | [Delving Bitcoin](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166) |
| Chrome 自 2027-03-15 起不再信任 ECDSA P-256 憑證機構金鑰 | 確認 | [Google 部落格](https://blog.google/security/keeping-https-connections-safe-in-chrome/) |
| OpenAI／Anthropic 自家遷移提前到 2027 年上半年 | 確認 | [Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) |
| Stacks 後量子路線圖目標 2027 年 4 月；SIP 草稿在進行中；SIP 清單尚無後量子 SIP | 確認 | [Stacks 部落格](https://www.stacks.co/blog/next-on-the-stacks-pq-roadmap-protected-block-production-and-assets-by-april-2027) [SIP 清單](https://github.com/stacksgov/sips/blob/main/README.md) |
| 測試網 4.1 已在 burn 區塊 45,300 生效；該區塊時間 2026-12-04 01:07 台北時間（UTC 12/3 17:07）。官方時間軸的 2026-11-25 是測試網完成升級的日期 | 確認 | [stacks-core](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0) [Hiro 測試網區塊](https://api.testnet.hiro.so/extended/v2/burn-blocks/45300) [Stacks 部落格](https://www.stacks.co/blog/stacks-4-1-clarity-7-what-to-expect) |
| 主網 4.1 已生效；生效區塊高度 979,500；生效區塊時間 2026-12-10 11:34（台北時間） | 確認 | [stacks-core](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0) [Hiro 主網 burn 區塊 979,500](https://api.hiro.so/extended/v2/burn-blocks/979500) [Stacks 4.1 is live](https://www.stacks.co/blog/stacks-4-1-is-live) |
| 比特幣的安全不是押在單一演算法上，而是密碼學、經濟激勵、分散驗證三層互相補位 | 確認為對多份第一手來源的整理（整理者的概括） | [比特幣白皮書](https://bitcoin.org/bitcoin.pdf) [Pieter Wuille，2017](https://bitcoin.stackexchange.com/posts/51403/revisions) |
| Wuille 2020：雜湊地址能延後公鑰曝光，但保護「最多只是邊際效果」 | 確認 | [Pieter Wuille，2020](https://bitcoin.stackexchange.com/revisions/95133/3) |
| 比特幣以前換過雜湊、加過 Schnorr 簽章；Satoshi 2010 提過雜湊被破時換新雜湊 | 確認（為 Back 與 Satoshi 的原話） | [Adam Back，2026-12-09](https://x.com/adam3us/status/2130371207677546855) [Bitcointalk，2010](https://bitcointalk.org/index.php?topic=191.msg1585#msg1585) |
| 白皮書：誠實算力多數則系統安全；照規則挖礦通常比破壞系統划算 | 確認 | [比特幣白皮書](https://bitcoin.org/bitcoin.pdf) |
| 經濟激勵有邊界：高額誘因下重組可能划算 | 確認（為 Lopp 的分析） | [Jameson Lopp，2026-05-21](https://blog.lopp.net/quantum-attack-game-theory/) [Adam Back，2025-09-19](https://x.com/adam3us/status/1968995718267376085) |
| 規則由經濟上有分量的全節點執行；軟分叉需要算力多數與節點採用 | 確認 | [Pieter Wuille，2017](https://bitcoin.stackexchange.com/posts/51403/revisions) [Andreas Antonopoulos，2018](https://www.youtube.com/watch?v=KAhY2ymI-tg) [Jameson Lopp，2024-11-03](https://blog.lopp.net/on-ossification/) |
| Matt Corallo 12/11：變更要走社群同意的軟分叉；全員立刻改用後量子密碼學並不實際 | 確認 | [Matt Corallo，2026-12-11](https://x.com/TheBlueMatt/status/2131358907545031038) |
| 12/8 設計提案：比特幣的密碼學假設至今沒有任何一個被移除 | 確認 | [Delving Bitcoin，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) |
| Tim Ruffing 12/12：嚴重攻擊完全在可能範圍內，主張盡快離開 secp256k1；發現新攻擊不代表今天就能破解金鑰 | 確認（為 Ruffing 的立場） | [Tim Ruffing，2026-12-12](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588) |
| Jonas Nick 12/9：不再認為 AI 找到實用攻擊「非常不可能」，但不是呼籲倉促軟分叉 | 確認（為 Nick 的立場） | [Jonas Nick，2026-12-09](https://x.com/n1ckler/status/2130680475710550502) |
| Jameson Lopp 12/7：近期 ECC 疑慮看起來被過度渲染 | 確認（為 Lopp 的判斷，非定論） | [Jameson Lopp，2026-12-07](https://blog.lopp.net/kill-the-curve-or-no-coin-left-behind/) |
| Robin Linus 12/8：沒有可獨立驗證證據的緊急說法，應視為對社會層的潛在攻擊 | 確認（為 Linus 的立場） | [Delving Bitcoin，2026-12-08](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) |
