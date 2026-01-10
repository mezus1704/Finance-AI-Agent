# 📈 MarketPulse AI

Real-time financial news analysis powered by AI transformer models (DistilBART) with integrated sentiment analysis and interactive visualization.

## Features

- **Real-time News Fetching**: Retrieves latest financial news via NewsAPI
- **AI-Powered Summarization**: Uses DistilBART transformer for concise summaries
- **Sentiment Analysis**: Classifies market sentiment (Positive/Negative) with confidence scores
- **Interactive Dashboard**: Built with Streamlit for real-time visualization
- **Modular Architecture**: Clean, maintainable code structure

## Tech Stack

- **Python 3.8+**
- **Streamlit** - Interactive web interface
- **Hugging Face Transformers** - AI models (DistilBART, DistilBERT)
- **PyTorch** - Deep learning framework
- **NewsAPI** - Financial news data source
- **Plotly** - Data visualization

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd MarketPulse-AI
```

### 2. Create Virtual Environment
```bash
python -m venv venv

# Activate it:
# Windows:
venv\Scripts\activate

# Mac/Linux:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Get NewsAPI Key
1. Sign up at https://newsapi.org/register
2. Copy your API key
3. Create a `.env` file in the project root:
```
NEWSAPI_KEY=your_api_key_here
```

### 5. Run the Application
```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

## Project Structure

```
MarketPulse-AI/
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
├── .env                  # API keys (don't commit!)
├── utils/
│   ├── __init__.py       # Makes utils a Python package
│   ├── news_fetcher.py   # NewsAPI integration
│   ├── summarizer.py     # DistilBART summarization
│   └── sentiment.py      # Sentiment analysis
└── README.md            # This file
```

## Usage

1. **Configure Settings**: Use the sidebar to set your search query and number of articles
2. **Fetch News**: Click "Fetch & Analyze News"
3. **View Results**: Explore summaries, sentiment analysis, and visualizations

## Models Used

- **Summarization**: `sshleifer/distilbart-cnn-12-6` (DistilBART)
- **Sentiment Analysis**: `distilbert-base-uncased-finetuned-sst-2-english`

## Troubleshooting

**Issue**: "NewsAPI key not found"
- **Solution**: Make sure your `.env` file exists with `NEWSAPI_KEY=your_key`

**Issue**: Models downloading slowly
- **Solution**: First run downloads models from Hugging Face (1-2 GB). Be patient!

**Issue**: Out of memory
- **Solution**: Reduce number of articles or use CPU instead of GPU

## Future Enhancements

- Add historical trend analysis
- Include stock price correlations
- Support multiple news sources
- Add export functionality (PDF reports)
- Implement caching for faster performance

## License

MIT License

## Author

Your Name - mezus1704
