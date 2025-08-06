# AI Meme Generator 🤖🎭

An intelligent meme generation system that creates contextually relevant memes using machine learning. Instead of scraping content, this project trains custom models to understand meme templates and generate appropriate text based on user input.

## 🚀 Features

- **Template Selection**: AI-powered template matching based on context and user input
- **Smart Text Generation**: Context-aware meme text generation using fine-tuned language models
- **Automated Composition**: Intelligent text positioning and image composition
- **Legal & Ethical**: Uses properly licensed templates and respects copyright

## 🏗️ Architecture

The system consists of three main components:

### 1. Template Selection Model
- Takes user input and context
- Matches to appropriate meme template using semantic similarity
- Returns template with metadata (text positions, context type)

### 2. Text Generation Model
- Fine-tuned language model for meme-specific text generation
- Understands meme formats and humor patterns
- Generates contextually appropriate text for selected templates

### 3. Image Composition Engine
- Overlays generated text onto selected template
- Handles text positioning, sizing, and styling
- Outputs final meme image

## 📊 Dataset Structure

```python
{
    "template_id": "drake_pointing",
    "template_name": "Drake Pointing",
    "image_path": "./templates/drake.jpg",
    "text_positions": [
        {"x": 250, "y": 100, "max_width": 300, "type": "top"},
        {"x": 250, "y": 400, "max_width": 300, "type": "bottom"}
    ],
    "context_type": "preference/choice",
    "usage_examples": ["comparing two options", "showing preference"]
}
```

## 🛠️ Tech Stack

### Core Dependencies
```bash
# Image Processing
pip install Pillow opencv-python

# Machine Learning
pip install transformers torch sentence-transformers

# API Integration (optional)
pip install openai

# Utilities
pip install requests pandas numpy
```

### Optional Local Models
```bash
# For local LLM inference
pip install ollama
```

## 📁 Project Structure

```
meme-generator-ai/
├── data/
│   ├── templates/          # Meme template images
│   ├── labels/            # Template metadata and labels
│   └── training/          # Training datasets
├── models/
│   ├── template_matcher/   # Template selection model
│   ├── text_generator/    # Fine-tuned text generation
│   └── embeddings/        # Pre-computed embeddings
├── src/
│   ├── data_processing/   # Dataset creation and processing
│   ├── model_training/    # Training scripts
│   ├── generation/        # Meme generation pipeline
│   └── utils/            # Helper functions
├── api/                   # REST API (optional)
├── tests/
└── examples/
```

## 🚦 Getting Started

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/meme-generator-ai.git
cd meme-generator-ai
pip install -r requirements.txt
```

### 2. Download Templates
```bash
python src/data_processing/download_templates.py
```

### 3. Train Models (Optional)
```bash
# Train template selection model
python src/model_training/train_template_matcher.py

# Fine-tune text generation model
python src/model_training/train_text_generator.py
```

### 4. Generate Memes
```python
from src.generation import MemeGenerator

generator = MemeGenerator()
meme = generator.create_meme(
    context="I love Python but JavaScript is complicated",
    style="comparison"
)
meme.save("my_meme.jpg")
```

## 📊 Data Sources (Legal)

- **Imgflip API**: Popular meme templates with usage rights
- **Creative Commons**: Open-licensed meme collections  
- **Know Your Meme**: Template documentation and context
- **Custom Templates**: User-submitted content with proper licensing

## 🎯 Pipeline Flow

1. **Input Processing**: User provides context, topic, or comparison
2. **Template Matching**: Embed user input, find semantically similar templates
3. **Text Generation**: Generate appropriate meme text for selected template
4. **Image Composition**: Overlay text with proper positioning and styling
5. **Output**: Return final meme image

## 🔧 Configuration

```python
# config.py
MODEL_CONFIG = {
    "template_matcher": "sentence-transformers/all-MiniLM-L6-v2",
    "text_generator": "gpt-3.5-turbo",  # or local model
    "similarity_threshold": 0.7,
    "max_text_length": 100
}

IMAGE_CONFIG = {
    "output_format": "JPEG",
    "text_color": "white",
    "text_stroke": "black",
    "font_family": "Impact"
}
```

## 📈 Performance Metrics

- **Template Accuracy**: Measure relevance of selected templates
- **Text Quality**: Human evaluation of generated text humor/relevance  
- **Generation Speed**: End-to-end meme creation time
- **User Satisfaction**: Feedback on generated memes

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

### Development Guidelines
- Follow PEP 8 style guidelines
- Add tests for new features
- Update documentation
- Respect copyright and licensing requirements

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚖️ Legal Considerations

- All templates sourced from legal, properly licensed sources
- Respects copyright and fair use guidelines
- No unauthorized scraping of social media platforms
- Users responsible for ensuring appropriate use of generated content

## 🙏 Acknowledgments

- Imgflip for providing template API
- Hugging Face for transformer models
- Creative Commons community for open-licensed content
- Contributors and beta testers

## 📞 Support

- **Issues**: GitHub Issues tab
- **Discussions**: GitHub Discussions
- **Email**: your.email@example.com

---

**Note**: This project prioritizes ethical AI development and legal compliance. Always verify licensing and usage rights for templates and generated content.
