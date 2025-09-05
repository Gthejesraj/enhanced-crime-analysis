# Quick Start Guide

## Prerequisites

Before running this project, ensure you have the following installed:

1. **Java 8 or higher**
   ```bash
   java -version
   ```

2. **Python 3.7+**
   ```bash
   python --version
   ```

3. **Apache Spark 3.x**
   - Download from [Apache Spark](https://spark.apache.org/downloads.html)
   - Extract and set `SPARK_HOME` environment variable

4. **Hadoop HDFS** (for data storage)
   - Download from [Apache Hadoop](https://hadoop.apache.org/releases.html)
   - Configure and start HDFS services

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/crime-data-analysis.git
   cd crime-data-analysis
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   export SPARK_HOME=/path/to/spark
   export JAVA_HOME=/path/to/java
   export HADOOP_HOME=/path/to/hadoop
   ```

## Running the Project

### Step 1: Prepare Data
Place your crime data CSV files in HDFS:
```bash
hdfs dfs -mkdir -p /user/yashwanthreddy/crime/raw
hdfs dfs -put your-crime-data.csv /user/yashwanthreddy/crime/raw/
```

### Step 2: Run Data Pipeline
```bash
# Data ingestion
python data_ingestion/ingest_all.py

# Data cleaning
python data_cleaning/clean_data.py

# Generate summary statistics
python eda/01_summary_stats.py
```

### Step 3: Explore Analysis
```bash
# Start Jupyter notebook
jupyter notebook

# Open and run:
# - eda/02_visualizations.ipynb
# - analysis/outcome_correlation.ipynb
# - dashboard/CrimeAnalyticsDemo.ipynb
```

### Step 4: Spatial Analysis
```bash
python spatial_analysis/hotspots.py
# Then open spatial_analysis/plot_clusters.ipynb
```

### Step 5: Forecasting
```bash
python forecasting/forecast.py
# Then open forecasting/plot_forecast.ipynb
```

## Expected Outputs

After running the complete pipeline, you should see:

- **Cleaned data** in HDFS under `/user/yashwanthreddy/crime/clean/`
- **Statistical summaries** in `/user/yashwanthreddy/crime/eda_output/`
- **Forecast results** in `forecasting/output/`
- **Cluster analysis** in HDFS under `/user/yashwanthreddy/crime/clusters`

## Troubleshooting

### Common Issues

1. **Spark connection errors**
   - Check if Spark is running
   - Verify `SPARK_HOME` environment variable
   - Ensure Java is properly installed

2. **HDFS connection errors**
   - Verify HDFS is running (`hdfs dfsadmin -report`)
   - Check HDFS configuration
   - Ensure proper permissions

3. **Memory issues**
   - Increase Spark driver memory: `--driver-memory 4g`
   - Adjust executor memory: `--executor-memory 2g`

4. **Python package errors**
   - Update pip: `pip install --upgrade pip`
   - Install packages individually if needed
   - Check Python version compatibility

### Getting Help

- Check the logs in each module's output directory
- Review the Jupyter notebooks for detailed error messages
- Ensure all dependencies are properly installed
- Verify data format matches expected schema

## Next Steps

Once you have the basic pipeline running:

1. Explore the Jupyter notebooks for detailed analysis
2. Customize the analysis for your specific data
3. Experiment with different ML models
4. Build additional visualizations
5. Deploy the dashboard for production use
