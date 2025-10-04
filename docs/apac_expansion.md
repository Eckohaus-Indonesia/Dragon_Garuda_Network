# APAC Expansion – Dragon & Garuda Network

This document outlines how the **Dragon & Garuda Network** methodology can be extended beyond China–Indonesia into other Asia-Pacific (APAC) markets.  
It serves as a *future scope note*, not part of the immediate prototype.

---

## 1. Core Framework

- **API Schema:** `/itinerary`, `/availability`, `/book`, `/order`  
- **CDN Logic:** regional delivery nodes aligned with consumer geography  
- **Payments:** localized providers (Alipay/WeChat in China, Midtrans/OVO/DANA in Indonesia, etc.)

The framework is designed to be **replicable** across bilateral or multilateral travel corridors.

---

## 2. Current Focus

- **China ↔ Indonesia**  
  - Products: Wanda Theme Parks ⇄ Indonesian National Parks  
  - Tech: Aliyun CDN (China), Telkomsigma/Digiserve/CDNetworks (Indonesia)  
  - Status: Prototype (mock APIs + account manager engagement)

---

## 3. Future Expansion Profiles

### South Korea ↔ Indonesia
- **Products:** City excursions (Seoul, Busan) ⇄ Indonesian destinations  
- **Tech:** Tencent CDN, SK Telecom/KT edge nodes  
- **Next Step:** Identify Tencent account manager (parallel to Aliyun engagement)

### Japan ↔ Indonesia
- **Products:** City excursions (Tokyo, Osaka) or Theme Parks (Fuji-Q, DisneySea) ⇄ Indonesian parks  
- **Tech:** NTT Docomo, KDDI, SoftBank CDNs  
- **Next Step:** Assess local telecom/CDN API availability

### Taiwan, Singapore, Hong Kong
- **Products:** City breaks, cultural tourism, short-haul itineraries ⇄ Indonesian destinations  
- **Tech:** Chunghwa (Taiwan), Singtel/StarHub (Singapore), PCCW/HKT (Hong Kong)  
- **Note:** Attractive for regional travelers; price range ~USD 100–200 flights

### Australia / New Zealand
- **Products:** Nature tours, city excursions (Sydney, Auckland) ⇄ Indonesia (Bali, Komodo, Borobudur)  
- **Tech:** Telstra, Optus, Spark NZ CDNs  
- **Note:** Longer haul, higher spend; 5–20 year horizon with rising income accessibility

---

## 4. Design Constraint

- To avoid sprawl, **all regional expansions remain under the Dragon & Garuda framework**.  
- Repo structure scales horizontally:

```
Dragon_Garuda_Network/
├── china/
├── indonesia/
├── korea/        # Future
├── japan/        # Future
├── taiwan/       # Future
├── singapore/    # Future
├── hongkong/     # Future
├── australia/    # Future
└── shared/
```
---

## 5. Next Step

- **Stay focused on China ↔ Indonesia** until Wanda / KSDAE feedback is received.  
- **Open Tencent communication** in parallel to prepare a Korea ↔ Indonesia pilot.  
- Only after traction, document APAC as a **regional strategy** in partner-facing materials.

