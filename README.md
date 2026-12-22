# 📞 Call Center Performance Dashboard | Excel

An interactive Excel dashboard that analyzes 4,991 customer calls to measure how well a call center answers, resolves and satisfies its customers.
##  OverView
<img width="2606" height="1254" alt="Screenshot 2026-12-10 152048" src="https://github.com/user-attachments/assets/116efdae-5712-4aa7-a5b4-72d3c244fc2d" />


## Agents
<img width="2796" height="1160" alt="Screenshot 2026-12-10 152133" src="https://github.com/user-attachments/assets/38f22239-9b93-4ebc-b218-f1ff9fadb874" />

## Calls
<img width="2700" height="1118" alt="Screenshot 2026-12-10 152204" src="https://github.com/user-attachments/assets/39c394c0-a384-43d8-8d8b-59a10eb8c72b" />


## 🎯 Business Question
How well does the call center answer and resolve customer calls, and where can service improve?

## 📁 Dataset
- **Records:** 4,991 calls (January to March) handled by 8 agents
- **Key fields:** Call ID, Agent, Topic, Day, Month, Answered (Y/N), Resolved, Speed of Answer, Talk Duration, Satisfaction Rating

## 🛠️ Tools & Techniques
- **Data Model & DAX Measures:** 7 measures including Total Calls, Answer Rate, Resolution Rate, Avg Speed of Answer, Avg Talk Duration, Total Agents and Avg Satisfaction Rating
- **Pivot Tables:** summarizing calls by agent, topic, day and month
- **Slicers:** interactive filtering by month and day across all charts
- **Charts & KPIs:** gauge, radar, treemap, line and bar charts across 4 pages

## 📊 Dashboard Pages
| Page | Focus |
|---|---|
| Home Page | Landing page and navigation |
| Overview | KPIs, calls by day, topics, agent satisfaction, answer rate |
| Agents | Calls, resolution rate and call duration per agent |
| Calls | Satisfaction and talk duration by agent, calls by month |

## 📌 Key KPIs
| KPI | Value |
|---|---|
| Total Calls | 4,991 |
| Answer Rate | 81% |
| Resolution Rate | 90% |
| Satisfaction Rating | 3.4 |
| Avg Talk Duration | 3.7 |
| Avg Speed of Answer | 67.5 |

## 🔍 Key Insights
- **19% of calls went unanswered** (81% answer rate), the biggest service gap.
- **Volume peaks on Monday (770) and Saturday (768)**, and in January (1,763 calls).
- **Topics are evenly spread** (973 to 1,021 calls each), led by Streaming and Technical Support.
- **Agents perform consistently:** resolution 89% to 91%, satisfaction from 3.33 (Joe) to 3.47 (Martha).

**Recommendation:** add agent coverage on peak days and in January to raise the answer rate.

## 📂 Repository Structure
```
├── Call-Center-Dashboard.xlsm   # Interactive dashboard (macro-enabled)
├── overview.png
├── agents.png
├── calls.png
└── README.md
```

## 🚀 How to Use
1. Download `Call-Center-Dashboard.xlsm`.
2. Open it in Microsoft Excel and click **Enable Content / Enable Macros**.
3. Use the slicers and navigation buttons to explore each page.

## 👤 Author
**Mohamed Hany** | Data Analyst
[LinkedIn](https://linkedin.com/in/mohamed-hany-203a86381) 
