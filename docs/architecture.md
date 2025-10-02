## Authentication & Access Layer

This project anticipates integration with **regional identity providers** and **CDN-backed session layers**.  
While not yet implemented, the following are the likely integration points:

- **China Flow (china/)**  
  - Primary audience: Chinese consumers accessing Indonesian National Parks.  
  - Likely OAuth providers: **WeChat OAuth**, **Alipay login**, possible **Trip.com account integration**.  
  - CDN routing: **Aliyun CDN** or **Tencent Cloud CDN**, Beijing/Shanghai edge nodes.  
  - Implication: straightforward due to mature, centralized platforms.

- **Indonesia Flow (indonesia/)**  
  - Primary audience: Indonesian consumers accessing Wanda theme parks.  
  - Likely OAuth providers: **Google OAuth**, **Facebook Login**, possible **OVO/DANA/GoPay account login** for local payment-linked sessions.  
  - CDN routing: **Telkomsigma**, **CDNetworks (Jakarta edge)**, fallback **Cloudflare**.  
  - Implication: requires a stronger **communicative approach** with domestic partners, since integration is less standardized.

---

### Notes
- OAuth is not a launch requirement, but **must be highlighted early** to show the expected identity flows.  
- CDN choices follow the same directional split:  
  - China → CN-native infra first.  
  - Indonesia → ID-local infra first, global CDN fallback.  
- This allows partners to understand **where login happens, who owns the session, and which CDN cache serves the authenticated content**.
