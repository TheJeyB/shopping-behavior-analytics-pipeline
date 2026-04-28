# Customer Shopping Behavior Analysis

📊 A comprehensive data analysis project exploring **3,900 customer transactions** across multiple product categories to identify trends, optimize marketing strategies, and improve customer engagement.

**Author:** HADJADJ Mohammed  
**Date:** March 2026  
**Language:** 🇬🇧 English | 🇫🇷 Français (see `docs/` folder for French versions)

## 📋 Project Overview & Business Context

A leading retail company needed to understand its customers' shopping behavior to improve sales, customer satisfaction, and long-term loyalty. This project delivers comprehensive insights through a multi-layer analysis approach:

### Business Objectives
- ✅ Segment customers based on demographic and behavioral data
- ✅ Analyze purchase trends and product preferences
- ✅ Evaluate discount impact on sales volume and customer loyalty
- ✅ Understand retention drivers and repeat purchase patterns
- ✅ Optimize marketing campaigns for personalized targeting
- ✅ Provide data-driven recommendations for business growth

### Dataset Overview
| Metric | Value |
|--------|-------|
| **Number of Records** | 3,900 transactions |
| **Number of Variables** | 18 attributes |
| **Missing Values** | 37 (Review Rating column) |
| **Average Purchase Amount** | $59.76 USD |
| **Customer Age Range** | 18-70 years |
| **Subscription Rate** | 27% subscribers, 73% non-subscribers |
| **Customer Loyalty** | 79.9% loyal customers |

## 📁 Project Structure

```
├── data/
│   └── customer_shopping_behavior.csv                    # 3,900 transaction records
├── sql/
│   └── customer_behavior_sql_queries.sql                # 10 analytical SQL queries
├── notebooks/
│   └── Customer_Shopping_Behavior_Analysis.ipynb        # Python EDA & feature engineering
├── dashboards/
│   └── customer_behavior_dashboard.pbix                 # Interactive Power BI dashboard
├── docs/                                                 # Documentation & reports
│   ├── PROJECT_STRUCTURE.md                             # Detailed project documentation
│   ├── Problem_Statement_EN.pdf                         # Business problem (English)
│   ├── Problem_Statement_FR.pdf                         # Business problem (Français)
│   ├── Analysis_Report_EN.pdf                           # Complete analysis report (English)
│   └── Analysis_Report_FR.pdf                           # Complete analysis report (Français)
├── requirements.txt                                      # Python dependencies
├── .gitignore
└── README.md                                            # This file
```

## 🚀 Getting Started

### Prerequisites
- **Python 3.8+** (with pandas, numpy, matplotlib, seaborn, plotly)
- **Jupyter Notebook** or JupyterLab
- **Power BI Desktop** (for interactive dashboard)
- **PostgreSQL** or MySQL database (for SQL queries)
- **Git** for version control

### Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd DATA_ANALYSIS_PROJECT
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up database (PostgreSQL example):**
   ```sql
   CREATE DATABASE customer_analysis;
   -- Import customer_shopping_behavior.csv into PostgreSQL
   ```

### Project Workflow

```mermaid
graph LR
    A["Raw Data (CSV)"] --> B["Python: Clean & Prepare"]
    B --> C["Database: PostgreSQL"]
    C --> D["SQL: Analyze & Query"]
    D --> E["Power BI: Visualize"]
    B --> F["Jupyter: EDA & Features"]
    F --> G["Insights & Reports"]
    E --> G
```

## 📝 How to Use

### 1. Explore the Data
```bash
jupyter notebook notebooks/Customer_Shopping_Behavior_Analysis.ipynb
```
- Review data quality and cleaning process
- Examine exploratory statistics and distributions
- View feature engineering techniques

### 2. Run SQL Queries
Execute queries in PostgreSQL to validate findings:
```bash
psql -U your_user -d customer_analysis -f sql/customer_behavior_sql_queries.sql
```

Key queries available for:
- Revenue analysis by demographics
- Customer segmentation metrics
- Product performance ranking
- Discount impact assessment

### 3. View Power BI Dashboard
- Open `dashboards/customer_behavior_dashboard.pbix` in Power BI Desktop
- Connect to PostgreSQL data source
- Interact with filters and drill-downs
- Export reports for presentations

### 4. Read Detailed Reports
- **For business context:** See `docs/Problem_Statement_[EN/FR].pdf`
- **For complete analysis:** See `docs/Analysis_Report_[EN/FR].pdf`
- **For technical details:** See `docs/PROJECT_STRUCTURE.md`

## 📊 Analysis Components & Methodology

### 1. Data Preparation & Cleaning (Python)
**Jupyter Notebook: `notebooks/Customer_Shopping_Behavior_Analysis.ipynb`**

- Data loading and structural validation
- Missing value imputation (Review Rating: 37 missing values → filled with category median)
- Column standardization (snake_case format)
- Feature engineering: Age groups (18-25, 26-35, 36-45, 46-55, 56-65, 65+)
- Redundancy elimination (promo_code_used dropped due to correlation with discount_applied)
- Database integration: Exported cleaned data to PostgreSQL

### 2. SQL Analysis (PostgreSQL)
**SQL File: `sql/customer_behavior_sql_queries.sql`**

**10 Key Business Questions Analyzed:**

| # | Query | Finding |
|---|-------|---------|
| 1 | Revenue by Gender | Male customers: $157,890 | Female: $75,191 (2x more) |
| 2 | High-Spending Discount Users | 839 customers with discounts spending >$59.76 average |
| 3 | Top 5 Rated Products | Gloves (3.86★), Sandals (3.84★), Boots (3.82★), Hat (3.80★), Skirt (3.78★) |
| 4 | Shipping Type Comparison | Express: $60.48 avg | Standard: $58.46 avg (+3.5% premium) |
| 5 | Subscribers vs Non-Subscribers | Subs: $62,645 revenue | Non-Subs: $170,436 (73% of total) |
| 6 | Discount-Dependent Products | Hat (50%), Sneakers (49.7%), Coat (49.1%), Sweater (48.2%), Pants (47.4%) |
| 7 | Customer Segmentation | Loyal: 3,116 (79.9%), Returning: 701 (18%), New: 83 (2.1%) |
| 8 | Top 3 Products/Category | Accessories: Jewelry, Sunglasses, Belt | Clothing: Blouse, Pants, Shirt |
| 9 | Repeat Buyers & Subscriptions | 27.5% subscription rate among >5 prior purchases |
| 10 | Revenue by Age Group | Young Adults: $62,143 | Middle-aged: $59,197 | Seniors: $55,763 |

### 3. Power BI Dashboard
**File: `dashboards/customer_behavior_dashboard.pbix`**

**Key Dashboard Features:**
- 📊 KPI Metrics: 3.9K customers, $59.76 avg purchase, 3.75/5 avg rating
- 🎯 Interactive Filters: Subscription Status, Gender, Category, Shipping Type
- 📈 Distribution Charts: Revenue by category, sales by age group
- 👥 Demographic Analysis: Subscriber breakdown (27% vs 73%)
- 🔄 Shipping Performance: Standard vs Express comparison

### 4. Data Dictionary
**Variable Categories:**

**Customer Demographics:** Age, Gender, Location, Subscription Status  
**Purchase Details:** Item Purchased, Category, Purchase Amount, Season, Size, Color  
**Shopping Behavior:** Discount Applied, Previous Purchases, Purchase Frequency, Review Rating, Shipping Type

## 📄 Documentation Files

All project documentation is available in the `docs/` folder:
- **Problem_Statement_EN.pdf** - English business problem statement
- **Problem_Statement_FR.pdf** - French version (Français)
- **Analysis_Report_EN.pdf** - Complete English analysis report with findings
- **Analysis_Report_FR.pdf** - French version (Français)
- **PROJECT_STRUCTURE.md** - Technical documentation of project organization

## 🎯 Key Insights & Findings

### Revenue & Demographics
- 💰 **Male customers generate 2x more revenue** ($157,890 vs $75,191) - opportunity for gender-specific marketing
- 📍 **Young Adults (18-35) produce highest revenue** ($62,143) with declining revenue in older age groups
- 👥 **Non-subscribers dominate revenue** (73% of total) despite lower individual spend - market expansion opportunity

### Customer Loyalty & Segments
- ⭐ **79.9% of customers are Loyal** (>5 prior purchases) - strong retention base
- 📈 **Only 2.1% are New customers** - indicates market maturity or acquisition focus needed
- 🔄 **27.5% of repeat buyers subscribe** - significant untapped subscription potential

### Product Performance
- ⭐ **Top-rated products** (Gloves 3.86★, Sandals 3.84★, Boots 3.82★) correlate with high sales
- 🏷️ **Clothing heavily discount-dependent**: Hat (50%), Sneakers (49.7%), Coat (49.1%)
- 👟 **Footwear leads in category**: Sandals, Shoes, Sneakers with strong ratings

### Shopping Behavior
- 🚚 **Express shipping customers spend 3.5% more** ($60.48 vs $58.46) - premium service justifies premium positioning
- 🎁 **839 customers spend above average despite discounts** - discounts don't drive down spending
- 💳 **Minimal subscription premium** ($59.49 vs $59.87) - suggests non-price barriers to conversion

## 💡 Strategic Recommendations

### 1. **Boost Subscription Conversion** 🎯
- **Finding:** Only 27% subscribers but 27.5% conversion among loyal customers
- **Action:** Create targeted subscription campaigns for repeat buyers
  - Offer exclusive perks: early access, free shipping, loyalty points
  - Implement A/B testing on subscription messaging
  - Set goal: Increase subscription rate from 27% to 35%

### 2. **Optimize Discount Strategy** 💰
- **Finding:** 50% of Hat purchases use discounts; potential margin erosion
- **Action:** Shift from discounts to alternative strategies
  - Bundle popular items to increase basket size
  - Use limited-time offers instead of permanent discounts
  - Analyze price elasticity for discount-dependent products

### 3. **Leverage High-Rated Products** ⭐
- **Finding:** Gloves, Sandals, Boots have ratings >3.82 and strong sales
- **Action:** Build marketing campaigns around top-rated items
  - Feature customer reviews prominently
  - Create social proof campaigns
  - Develop product bundles with high-rated items

### 4. **Targeted Demographic Marketing** 👥
- **Finding:** Young adults spend more; gender disparities in revenue
- **Action:** Segment marketing by demographics
  - Increase ad spend targeting 18-35 age group
  - Develop gender-specific product lines and messaging
  - Create age-based email campaigns with relevant products

### 5. **Expand Customer Acquisition** 🚀
- **Finding:** Only 2.1% new customers indicates low acquisition or market saturation
- **Action:** Implement new customer growth programs
  - Launch welcome campaigns with incentives
  - Analyze new customer retention rates
  - Set target: Increase new customer acquisition by 25%

### 6. **Promote Premium Shipping** 🚚
- **Finding:** Express shipping users spend $2+ more per transaction
- **Action:** Encourage premium shipping adoption
  - Highlight benefits (faster delivery, better service)
  - Offer free express shipping thresholds
  - Bundle express shipping with high-margin products

## 📚 Documentation

### Detailed Reports (Available in `/docs/`)
- 📄 **Problem_Statement_EN.pdf** - Business context, objectives, and deliverables
- 📄 **Problem_Statement_FR.pdf** - Version française
- 📊 **Analysis_Report_EN.pdf** - Complete analysis with visualizations and recommendations
- 📊 **Analysis_Report_FR.pdf** - Version française
- 📋 **PROJECT_STRUCTURE.md** - Technical documentation of project organization

## 🛠️ Tech Stack & Tools

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Data Preparation** | Python, pandas, numpy | Cleaning, transformation, feature engineering |
| **Database** | PostgreSQL | Structured data storage and SQL analysis |
| **Analysis** | SQL | Business intelligence queries |
| **Visualization** | Power BI | Interactive dashboards and KPI tracking |
| **Notebooks** | Jupyter | Interactive Python analysis and documentation |
| **Libraries** | matplotlib, seaborn, plotly | Statistical visualization |
| **Version Control** | Git, GitHub | Code collaboration and tracking |

## 📊 Success Metrics

The project successfully delivers:
- ✅ **Completeness:** All deliverables per specifications
- ✅ **Accuracy:** Reproducible analyses with validated results
- ✅ **Clarity:** Professional visualizations and documentation
- ✅ **Business Impact:** Actionable recommendations for growth
- ✅ **Traceability:** Well-documented and versioned code

## 🔄 Next Steps & Roadmap

### Phase 1: Implementation ✅ (Completed)
- ✓ Data preparation and cleaning
- ✓ SQL query development
- ✓ Power BI dashboard creation
- ✓ Analysis report generation

### Phase 2: Validation (Recommended)
- A/B testing of marketing recommendations
- Subscription campaign pilot
- Discount strategy trials
- ROI tracking

### Phase 3: Monitoring (Ongoing)
- KPI dashboard integration
- Monthly performance tracking
- Customer cohort analysis
- CRM system integration

## 📧 Project Information

**Author:** HADJADJ Mohammed  
**Project Date:** March 2026  
**Status:** ✅ Complete & Ready for Deployment  

**For Support or Questions:**
- Review detailed reports in `/docs/`
- Check technical documentation in `PROJECT_STRUCTURE.md`
- Examine code comments in notebooks and SQL files

## 📄 License

This project is maintained as proprietary analysis. All datasets and insights derived are confidential.

---

### 🌍 Language Support

This project documentation is available in:
- 🇬🇧 **English** (this file, `Problem_Statement_EN.pdf`, `Analysis_Report_EN.pdf`)
- 🇫🇷 **Français** (`Problem_Statement_FR.pdf`, `Analysis_Report_FR.pdf`)

Select your preferred language in the `/docs/` folder.
