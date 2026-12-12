<div style="font-family: Georgia, serif; font-size: 18px; line-height: 1.8; color: #333333; max-width: 750px; margin: 0 auto;">

# 🕵️‍♂️ Unmasking a Crypto Scam: How I Traced a Victim’s Bitcoin Across Two Blockchains to Binance

*By ILLURI KIRAN RAJ*

Investment fraud in the crypto space is a multi-billion dollar industry. Scammers build elaborate fake trading platforms, convince victims to deposit funds, and then vanish. But the money doesn't actually vanish, it moves. 

In this write-up, I document my independent OSINT (Open-Source Intelligence) investigation into a reported "Digielite Circle" investment scam. Using only free blockchain tools, I traced a victim's funds from a Bitcoin wallet, through a cross-chain bridge, across the TRON network, and straight to a Binance deposit address. 


https://chainabuse.com/report/5595ade6-0959-4097-b925-36a5a743a637?context=browse-chain&chain=BTC
<img width="990" height="1153" alt="image" src="https://github.com/user-attachments/assets/b4a52654-5403-4074-aac9-8cb3a16788cb" />


Here is the step-by-step breakdown of how the money was laundered.

---

## Phase 1: The Bitcoin Sweep

Every investigation starts with a lead. A report on Chainabuse identified a Bitcoin address (`bc1qcm78...`) used to collect victim deposits. 

When I pulled the transaction history into Excel, I noticed the classic pattern of a "collector wallet." The scammers were sweeping all the funds out almost immediately. 

By using Excel's `Text-to-Columns` feature to separate the destination addresses from the "change" addresses, I isolated the largest outgoing payout: **0.05 BTC**.

*The largest payout left the scam wallet and went to an unlabeled address.*
<img width="1856" height="345" alt="image" src="https://github.com/user-attachments/assets/0d9c7603-da02-440c-9b3b-8fc6f1502b5a" />


At first glance, the destination address was a massive Bitcoin wallet holding billions of dollars. But I realized this wasn't a scammer's wallet—it was a cross-chain swap service.
<img width="1105" height="443" alt="image" src="https://github.com/user-attachments/assets/9307b2ad-df5a-49c0-ab6d-ce4ea8878297" />

---

## Phase 2: The "Aha!" Moment (The OP_RETURN)

How does a scammer cash out Bitcoin when they want to hide? They swap it for a stablecoin like USDT. 

When I looked closely at the blockchain transaction, I found a hidden message attached to it called an `OP_RETURN`. It contained a literal instruction manual left by the scammer:

`jVp:to:USDT (TRON) :TUUhhmgh86b5nC74oGggVIXl9jh2eM6wscF`

<img width="571" height="261" alt="image" src="https://github.com/user-attachments/assets/6ada1f77-ccd5-4c45-9226-fa9b5c914782" />


This was the breakthrough. The scammers sent the Bitcoin to a swap service and told them: *"Send the USDT to this specific TRON address."* 

---

## Phase 3: Hiding in Plain Sight on TRON

Armed with the TRON address, I pivoted to Tronscan and Arkham Intelligence. 

The USDT landed in the scammer's wallet (`TUUhhm...`), but it didn't stay there. They instantly moved it to a consolidation wallet to mix it with other victims' money, and then moved it again to a massive master wallet (`TDyX8p8uDFaCAT6jrHeBd6SUTw7nwKvNB4`).
<img width="1273" height="250" alt="image" src="https://github.com/user-attachments/assets/18e0f6a2-bb8f-460c-a13e-a94d1ec566a5" />
Now this wallet has sent all of the funds to one single address- TXMLo84j24FAT6Rhe2U8m7rUfV731ScQd1
<img width="841" height="347" alt="image" src="https://github.com/user-attachments/assets/93587ba7-3458-4cf0-b41b-c152622cd566" />

Upon checking the address we have found that this address has sent many of the funds to this address -- TGRP2ogyi3NmV4YQY8axh6kerS5q2Q7Fwd
<img width="866" height="742" alt="image" src="https://github.com/user-attachments/assets/8b5b29a8-fc7d-4a6f-8d8d-0ef7f7720551" />

This master wallet was an industrial-scale laundering hub, holding over **$1.25 Million USDT**. 

---

## Phase 4: The Cash-Out

The final step of any laundering operation is the "off-ramp"—converting crypto back to cash. 

Looking at the transaction history of the $1.25M master wallet, the pattern was obvious. They were moving millions of dollars in USDT directly to a Binance Deposit address (`TGRP2...`). 
<img width="1393" height="785" alt="image" src="https://github.com/user-attachments/assets/1dc8e15c-45bc-4ff6-a6f4-33d8214c632d" />
<img width="1907" height="942" alt="image" src="https://github.com/user-attachments/assets/a119465a-d034-4405-b5f2-a83801f55086" />

*The trail ends at a regulated exchange.*

They attempted to "smurf" the funds—sending smaller amounts like $1,000 and $1,500 to Binance to avoid automated anti-money laundering alarms. But occasionally, they got greedy, dumping single transfers of over $1.2 Million directly into the exchange.

---

## The Conclusion: The KYC Wall

This is where the blockchain trail ends. The funds are now sitting inside a centralized exchange. 

Because Binance is a regulated financial institution, they require KYC (Know Your Customer) documentation. The criminals can hide their blockchain trails, but they cannot hide their identity from the exchange. 

**The Next Step:** This investigation produces actionable intelligence. The next phase requires law enforcement to issue a subpoena to Binance for the KYC data, IP logs, and bank withdrawal records associated with that deposit address.

### 🛠️ Tools Used for this Investigation
*   **Blockchain Explorers:** Mempool.space, Tronscan
*   **Intelligence Platforms:** Arkham Intelligence, Chainabuse
*   **Data & Visualization:** Excel, Hopline, AMLBot AI Tracer

---
*Disclaimer: All investigations are conducted using publicly available blockchain data for educational and research purposes. Findings are leads, not legal proof.*

</div>
