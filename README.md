# ✈️ AI Travel Planner

An intelligent travel planning application that creates personalized itineraries using AI-powered research and recommendations. Built with Google's Gemini AI and SerpAPI for real-time travel information.

## 🚀 Features

- **Personalized Planning**: Custom itineraries based on your preferences
- **Real-time Research**: Live web search for current travel information
- **Multi-Agent AI**: Specialized agents for research and planning
- **Flexible Preferences**: Budget, travel style, accommodation, and interests
- **Interactive UI**: Clean Streamlit interface for easy planning

## 🛠️ Tech Stack

- **Python 3.8+**
- **Streamlit** - Web interface
- **Agno** - AI agent framework
- **Google Gemini AI** - Content generation
- **SerpAPI** - Real-time web search
- **python-dotenv** - Environment management

## 📋 Prerequisites

- Python 3.8 or higher
- Google Gemini API key
- SerpAPI key

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd 95-travel-planner
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file in the project root:
   ```env
   GOOGLE_API_KEY=your_gemini_api_key_here
   SERP_API_KEY=your_serpapi_key_here
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

## 🎯 How to Use

1. **Enter API Keys**: Input your Gemini and SerpAPI keys
2. **Set Preferences**: Choose destination, duration, budget, and travel style
3. **Select Interests**: Pick from nature, culture, adventure, and more
4. **Generate Plan**: Click "Generate My Travel Itinerary"
5. **Get Results**: Receive a detailed, personalized travel plan

## 🏗️ Architecture

The application uses a multi-agent approach:

- **Researcher Agent**: Searches for relevant travel information using SerpAPI
- **Planner Agent**: Creates detailed itineraries based on research and preferences

## 📁 Project Structure

```
95-travel-planner/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── README.md          # Project documentation
├── LICENSE            # MIT License
└── .gitignore         # Git ignore rules
```

## 🔧 Configuration

### API Keys Setup

1. **Google Gemini API**:
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Add to your `.env` file

2. **SerpAPI**:
   - Sign up at [SerpAPI](https://serpapi.com/)
   - Get your API key from the dashboard
   - Add to your `.env` file

## 🎨 Customization

You can customize the application by:

- Modifying agent instructions in `app.py`
- Adding new travel preferences
- Extending the research capabilities
- Customizing the UI styling

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙋‍♂️ Author

**Jyoti** - *AI Developer*

## 🔗 Links

- [Google Gemini AI](https://ai.google.dev/)
- [SerpAPI](https://serpapi.com/)
- [Streamlit](https://streamlit.io/)
- [Agno Framework](https://github.com/agno-ai/agno)

---

⭐ **Star this repository if you found it helpful!**
