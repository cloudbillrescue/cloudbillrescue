### Hi, I'm Fang He — Principal Infrastructure & Cloud Cost Consultant

10+ years hands-on experience in high-traffic internet & global gaming infrastructure (**990M+ monthly PV**, **8.45B Cloudflare requests/30d**).  
Founder of **[CloudBillRescue](https://www.cloudbillrescue.com)** ([中文官网](https://www.cloudbillrescue.com/zh/)) — helping SaaS, gaming, and AI teams cut AWS/Alibaba Cloud waste and fix database/backend bottlenecks **without touching production write access first**.

---

#### Core Focus
- **Cloud Cost Governance (FinOps)**: AWS CUR/FOCUS billing audits, EC2/EBS rightsizing, Data Transfer Out & NAT optimization, Marketplace fee leaks, Cloudflare traffic offloading
- **Database & Backend Rescue**: MongoDB (`COLLSCAN` / slow log governance), ClickHouse, MySQL, Redis, Go high-concurrency performance tuning
- **Safe Delivery Model**: Read-only initial triage → Risk-ranked engineering action plan (`Safe` / `Needs validation` / `High risk`) → Rollback-ready execution

---

#### Selected Production Track Record
| Workload / Area | Problem Uncovered | Verified Outcome |
| :--- | :--- | :--- |
| **Global Gaming (AWS + Cloudflare)** | Oversized compute, origin egress, legacy billing structure (8.45B CF req / 30d) | Annual AWS cost **$210K → $75K–$82K (~60% reduction, $120K+/yr saved)** |
| **AWS Marketplace Audit** | Hidden ProComputers CentOS 8 AMI charges inside a $25K/mo account | Identified **$1,025/wk (~$4,400/mo)** avoidable licensing leak |
| **MongoDB High-CPU Incident** | Repeated `COLLSCAN` from admin/config queries (10,817 slow logs / 49 min) | Eliminated **45.27B docs scanned & 730GB+ disk read** via 2 compound indexes |
| **AWS Network & Storage** | Unmapped Data Transfer Out (~$5,000/mo) & silent gp3 EBS spend ($3,700/mo) | Built traffic/volume ownership map & safe phased reduction plan |

---

#### Read-Only Assessment & Contact / 联系与只读初筛
If your cloud bill is growing faster than traffic (best ROI at US$2K+/month for cost audits, or any size for urgent database/API performance rescue):

- 🌐 **Website / 官网**: [cloudbillrescue.com](https://www.cloudbillrescue.com) | [中文站](https://www.cloudbillrescue.com/zh/)
- 💼 **LinkedIn**: [linkedin.com/in/cloudbillrescue](https://www.linkedin.com/in/cloudbillrescue/)
- ✉️ **Email**: `fang@cloudbillrescue.com` *(NDA supported before sharing billing or logs)*
- 💬 **WeChat / 微信** *(备注“云账单”或“数据库”)*: `Cloudbillrescue` 
