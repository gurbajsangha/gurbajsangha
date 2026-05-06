# LucidLink: Geopolitical Risk & Supply Chain Monitor

**LucidLink** is an automated "Impact Engine" designed to bridge the gap between global kinetic conflicts and local economic consequences. By correlating real-time conflict data with regional supply chain vulnerabilities, the tool provides actionable intelligence for the "Common Man" in Northern British Columbia.



## 🌟 The Vision
In remote regions like **Fort St. John**, global disruptions often manifest as sudden price hikes or shortages before residents understand why. LucidLink monitors global "Trigger Regions" to provide early warnings for four critical pillars:
1.  **Fuel:** Monitoring the Strait of Hormuz and energy corridors.
2.  **Food:** Tracking disruptions in global "breadbasket" regions.
3.  **Medicine:** Analyzing risks to Active Pharmaceutical Ingredient (API) hubs.
4.  **Tech:** Identifying threats to semiconductor and electronics logistics.

## 🛠️ Technical Architecture
This project demonstrates a full-cycle data engineering and security pipeline:
*   **Data Ingestion:** Automated **POST requests** to the **ACLED API** using **OAuth 2.0** for secure, programmatic access.
*   **Security:** Implementation of `.env` files and `python-dotenv` to ensure zero-exposure of sensitive API credentials.
*   **Data Processing:** Utilizing **Pandas** for cleaning, filtering, and applying geographic bounding boxes to conflict data.
*   **Analysis:** A custom **Link Engine** that translates kinetic intensity (fatalities/event types) into a 3-tier alert system (High, Moderate, Low).

## 🚀 Alert Levels
| Status | Impact | Community Advice |
| :--- | :--- | :--- |
| **🔴 High** | Severe Disruption | Immediate supply chain break expected; prioritize essential spending. |
| **🟡 Moderate** | Market Volatility | Potential delays/hikes; check local stock and prepare early. |
| **🟢 Low** | Stability | Supply lines are stable; no immediate action required. |

## 💻 Installation & Setup
To run this project locally, you will need a **myACLED** account with programmatic access.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/LucidLink.git
   ```
2. **Install dependencies:**
   ```bash
   pip install requests pandas python-dotenv
   ```
3. **Configure Environment Variables:**
   Create a `.env` file in the root directory:
   ```text
   ACLED_CLIENT_ID=your_id_here
   ACLED_CLIENT_SECRET=your_secret_here
   ```
4. **Run the Authenticator:**
   ```bash
   python authenticate.py
   ```

## 🛡️ Cybersecurity Focus
As a project born from an interest in **SOC (Security Operations Center)** operations, LucidLink emphasizes:
*   **Threat Intelligence:** Converting raw OSINT (Open Source Intelligence) into localized risk assessments.
*   **Least Privilege:** Using OAuth tokens instead of master passwords for all API interactions.
*   **Automation:** Reducing "alert fatigue" by filtering for high-impact kinetic events within specific geo-fenced coordinates.

---
**Author:** Gurbaj — *Operations Manager & Aspiring Cybersecurity Analyst*  
**Location:** Fort St. John, BC
