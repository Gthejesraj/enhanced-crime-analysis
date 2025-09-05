# Crime Data Analysis Project

A comprehensive data analysis project that processes, analyzes, and visualizes crime data using big data technologies and machine learning techniques.

## 📊 Project Overview

This project performs end-to-end analysis of crime data including data ingestion, cleaning, exploratory data analysis, spatial analysis, and predictive forecasting. The analysis covers street-level crimes, outcomes, and stop-and-search data to provide insights into crime patterns, hotspots, and trends.

## 🚀 Key Features

- **Data Pipeline**: Complete ETL pipeline using Apache Spark for processing large-scale crime datasets
- **Exploratory Data Analysis**: Comprehensive statistical analysis and visualizations
- **Spatial Analysis**: Crime hotspot detection using K-means clustering
- **Time Series Forecasting**: ARIMA-based crime prediction models
- **Interactive Dashboard**: Jupyter notebook-based analytics dashboard
- **Data Quality**: Robust data cleaning and validation processes

## 🛠️ Technologies Used

### Big Data & Processing
- **Apache Spark** - Distributed data processing and analytics
- **HDFS** - Distributed file system for data storage
- **PySpark** - Python API for Apache Spark

### Data Science & Machine Learning
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning algorithms
- **Statsmodels** - Statistical modeling (ARIMA)
- **Matplotlib/Seaborn** - Data visualization

### Development & Analysis
- **Python 3.x** - Primary programming language
- **Jupyter Notebooks** - Interactive data analysis
- **Git** - Version control

## 📁 Project Structure

```
crime-data-analysis/
├── data_ingestion/          # Data ingestion and preprocessing
│   └── ingest_all.py       # Main ingestion script
├── data_cleaning/          # Data cleaning and validation
│   └── clean_data.py       # Data cleaning pipeline
├── eda/                    # Exploratory Data Analysis
│   ├── 01_summary_stats.py # Statistical summaries
│   └── 02_visualizations.ipynb # Data visualizations
├── analysis/               # Advanced analytics
│   └── outcome_correlation.ipynb # Correlation analysis
├── spatial_analysis/       # Geographic analysis
│   ├── hotspots.py         # Hotspot detection
│   └── plot_clusters.ipynb # Cluster visualization
├── forecasting/            # Time series forecasting
│   ├── forecast.py         # ARIMA forecasting
│   ├── spatio_temporal_forecast.py # Advanced forecasting
│   └── plot_forecast.ipynb # Forecast visualization
└── dashboard/              # Analytics dashboard
    └── CrimeAnalyticsDemo.ipynb # Interactive dashboard
```

## 🔧 Setup & Installation

### Prerequisites
- Java 8 or higher
- Python 3.7+
- Apache Spark 3.x
- Hadoop HDFS

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/crime-data-analysis.git
   cd crime-data-analysis
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up Apache Spark and HDFS**
   - Download and configure Apache Spark
   - Set up Hadoop HDFS
   - Configure Spark to work with HDFS

4. **Prepare data**
   - Place crime data CSV files in HDFS under `/user/yashwanthreddy/crime/raw/`
   - Ensure data follows the expected format

## 🚀 Usage

### 1. Data Ingestion
```bash
python data_ingestion/ingest_all.py
```

### 2. Data Cleaning
```bash
python data_cleaning/clean_data.py
```

### 3. Exploratory Data Analysis
```bash
python eda/01_summary_stats.py
jupyter notebook eda/02_visualizations.ipynb
```

### 4. Spatial Analysis
```bash
python spatial_analysis/hotspots.py
jupyter notebook spatial_analysis/plot_clusters.ipynb
```

### 5. Forecasting
```bash
python forecasting/forecast.py
jupyter notebook forecasting/plot_forecast.ipynb
```

### 6. Interactive Dashboard
```bash
jupyter notebook dashboard/CrimeAnalyticsDemo.ipynb
```

## 📈 Key Insights

- **Crime Patterns**: Analysis of crime distribution by time, location, and type
- **Hotspot Detection**: Identification of high-crime areas using clustering algorithms
- **Trend Analysis**: Temporal patterns and seasonal variations in crime data
- **Predictive Modeling**: Forecasting future crime trends using ARIMA models
- **Outcome Analysis**: Correlation between crime types and resolution outcomes

## 🔍 Data Sources

The project analyzes three main types of crime data:
- **Street-level crimes**: Detailed crime incident records
- **Outcomes**: Resolution status of reported crimes
- **Stop and search**: Police stop and search records

## 📊 Outputs

- **Statistical Summaries**: Crime counts, distributions, and trends
- **Visualizations**: Interactive charts and maps
- **Forecasts**: Predictive models for future crime trends
- **Hotspot Maps**: Geographic clustering of crime incidents
- **Analytics Dashboard**: Comprehensive data exploration interface

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

- **Data Engineering**: ETL pipeline development and data processing
- **Data Science**: Statistical analysis and machine learning models
- **Visualization**: Interactive dashboards and data storytelling

## 📞 Contact

For questions or collaboration opportunities, please open an issue or contact the development team.

---

**Note**: This project is designed for educational and research purposes. Ensure compliance with data privacy regulations when working with real crime data.
