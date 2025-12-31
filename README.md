# 🏏 CricketXI-PowerBI-Dashboard

> **Build Your Dream T20 Cricket Team Using Data Analytics**

A comprehensive Power BI data analysis project that helps you select the best 11-player team from the **ICC Men's T20 Cricket World Cup 2022** using real match statistics and performance metrics.

---

## 📊 Project Overview

CricketStatsX11 is a data-driven approach to cricket team selection. By analyzing player statistics from the T20 World Cup 2022, this interactive Power BI dashboard enables users to evaluate players across multiple performance dimensions and build their ultimate dream team.

### 🎯 Objective

Analyze and visualize cricket player statistics to identify and select the optimal playing XI based on:
- Batting performance (Average, Strike Rate, Boundary %)
- Bowling effectiveness (Economy Rate, Wickets, Average)
- All-round capabilities
- Match-winning contributions

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Python (Pandas)** | Data cleaning and JSON to CSV conversion |
| **Power Query** | Data transformation and shaping |
| **DAX (Data Analysis Expressions)** | Calculating cricket statistics (Batting Average, Strike Rate, Bowling Economy, etc.) |
| **Power BI** | Interactive dashboard creation and visualization |

---

## 📁 Project Structure

```
CricketXI-PowerBI-Dashboard/
│
├── CricketXI.pbix        # Main Power BI dashboard file
├── dashboard_Screenshots.pdf    # Visual preview of the dashboard (PDF)
├── README.md                    # Project documentation
│
├── screenshots/                 # Dashboard preview images
│   ├── dashboard_page_1.png
│   ├── dashboard_page_2.png
│   └── ... (9 images total)
│
└── t20_csv_files/              # Processed data files
    ├── batingSummary.csv       # Batting statistics for all players
    ├── bowlingSummary.csv      # Bowling statistics for all players
    ├── matchSummary.csv        # Match-by-match summary data
    └── playerSummary.csv       # Overall player information
```

---

## 📈 Dashboard Features

The Power BI dashboard provides:

- **🏏 Batting Analysis**: Strike rates, averages, boundary percentages, and innings breakdown
- **🎯 Bowling Analysis**: Economy rates, wicket tallies, and bowling averages
- **⚡ All-Rounder Metrics**: Combined batting and bowling performance scores
- **📊 Interactive Filters**: Filter players by role, team, or performance thresholds
- **🏆 Team Selection View**: Build and visualize your best XI

### Suggested Team Composition
| Role | Count |
|------|-------|
| Openers | 2 |
| Middle Order Batsmen | 3 |
| Finisher | 1 |
| Spin Bowling All-Rounders | 2 |
| Fast Bowlers | 3 |

---

## 📸 Dashboard Preview

<p align="center">
  <img src="screenshots/dashboard_page_1.png" alt="Player Statistics Dashboard" width="100%">
</p>

<p align="center">
  <img src="screenshots/dashboard_page_6.png" alt="Team Selection View" width="100%">
</p>

> 💡 *More screenshots available in the `screenshots/` folder and `dashboard_Screenshots.pdf`*

---

## �🚀 Getting Started

### Prerequisites

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free download from Microsoft)
- OR access to [Power BI Web Service](https://app.powerbi.com/)

### Installation & Usage

1. **Clone or Download** this repository:
   ```bash
   git clone https://github.com/Koushik890/CricketXI-PowerBI-Dashboard.git
   ```

2. **Open the Dashboard**:
   - Launch **Power BI Desktop**
   - Open `CricketXI.pbix`

3. **Explore & Analyze**:
   - Use the interactive filters to explore player statistics
   - Compare players across different metrics
   - Build your own best XI team!

### Quick Preview

Don't have Power BI? Check out `dashboard_Screenshots.pdf` for a visual preview of the dashboard.

---

## 📊 Data Sources

The dataset contains statistics from the **ICC Men's T20 World Cup 2022**, including:

| File | Records | Description |
|------|---------|-------------|
| `playerSummary.csv` | All players | Basic player info and team details |
| `batingSummary.csv` | Batting records | Runs, strike rate, averages, boundaries |
| `bowlingSummary.csv` | Bowling records | Wickets, economy, overs bowled |
| `matchSummary.csv` | All matches | Match results and team performances |

---

## 🔧 Key DAX Measures

Some of the key DAX measures used in this project:

```dax
// Batting Average
Batting Average = DIVIDE([Total Runs], [Dismissals], 0)

// Strike Rate
Strike Rate = DIVIDE([Total Runs], [Balls Faced], 0) * 100

// Bowling Economy
Economy Rate = DIVIDE([Runs Conceded], [Overs Bowled], 0)

// Bowling Average
Bowling Average = DIVIDE([Runs Conceded], [Wickets Taken], 0)
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is open source and available for educational and analytical purposes.

---

## 👤 Author

**Koushik**

- GitHub: [@Koushik890](https://github.com/Koushik890)

---

## ⭐ Show Your Support

If you found this project helpful, give it a ⭐ on GitHub!

---

<p align="center">
  Made with ❤️ for Cricket & Data Analytics
</p>
