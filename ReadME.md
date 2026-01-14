# Jobfinder AI

This project is an AI-powered tool designed to automate the process of analyzing CVs and resumes using Google's Gemini Pro models. It extracts text from PDF files and utilizes generative AI to provide insights, summaries, or matching capabilities.

## Features

- **Automated Text Extraction**: Efficiently extracts text from PDF resumes using `pdfplumber`.
- **Gemini AI Integration**: Leverages the `google-genai` SDK for advanced natural language processing.
- **Batch Processing**: Scans a directory for multiple CVs and processes them sequentially.
- **Environment Configuration**: Securely manages API keys using `.env` files.

## Project Structure

- `groupwork-jobfinder_google.ipynb`: Main Jupyter notebook containing the analysis logic.
- `cv_folder/`: Directory where PDF resumes should be placed for processing.
- `.env`: Configuration file for the Google API Key.
- `GEMINI.md`: Contextual documentation for AI agents.

## Getting Started

### Prerequisites

- Python 3.10+
- A Google Gemini API Key

### Installation

1. **Clone the repository** (or navigate to the project directory).
2. **Install dependencies**:
   The notebook handles dependency installation, but you can also install them manually:
   ```bash
   pip install google-genai pandas pdfplumber python-dotenv
   ```

### Configuration

Create a `.env` file in the root directory and add your Google API key:
```env
GOOGLE_API_KEY=your_api_key_here
```

### Usage

1. Place all candidate CVs (in PDF format) into the `cv_folder/` directory.
2. Open the `groupwork-jobfinder_google.ipynb` notebook.
3. Run all cells to execute the analysis.

## Development

The project is structured as a Jupyter notebook for easy experimentation and visualization of results. The core logic involves:
1. Loading environment variables.
2. Initializing the Gemini client.
3. Iterating through the `cv_folder/`.
4. Extracting text and sending it to the Gemini model for processing.
