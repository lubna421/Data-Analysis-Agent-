# Groq Data Analysis Agent

An interactive, agentic data analysis application that leverages advanced LLM reasoning to help users explore, visualize, and understand their data using Groq's Llama 3.3 70B model.

## Overview

This repository contains a Streamlit application that demonstrates a complete workflow for data analysis:
1. **Data Upload**: Upload CSV files for analysis
2. **Natural Language Queries**: Ask questions about your data in plain English
3. **Automated Visualization**: Generate relevant plots and charts
4. **Transparent Reasoning**: Get detailed explanations of the analysis process

The implementation leverages the powerful Llama 3.3 70B model through Groq's fast inference API, enabling sophisticated data analysis and reasoning.

Learn more about Groq [here](https://groq.com/).

## Features

- **Agentic Architecture**: Modular agents for data insight, code generation, execution, and reasoning
- **Natural Language Queries**: Ask questions about your data—no coding required
- **Automated Visualization**: Instantly generate and display relevant plots
- **Transparent Reasoning**: Get clear, LLM-generated explanations for every result
- **Powered by Groq Llama 3.3 70B**: Fast inference with state-of-the-art reasoning capabilities

![Workflow](./assets/workflow.png)

## Requirements

- Python 3.10+
- Streamlit
- Groq API Key (free tier available - see [Installation](#installation) section for setup instructions)
- Required Python packages:
  - pandas
  - matplotlib
  - streamlit
  - requests

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ShashankSakilam/Groq-Data-Analysis-Agent.git
   cd Groq-Data-Analysis-Agent
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up your Groq API key:
   - Sign up or log in at [Groq Console](https://console.groq.com/)
   - Generate an API key
   - Set the API key in your environment:
     ```bash
     export GROQ_API_KEY=your_groq_api_key_here
     ```
   - Or add it to your `.env` file if you use one

## Usage

1. Run the Streamlit app:
   ```bash
   streamlit run data_analysis_agent.py
   ```

2. Download example dataset (optional):
   ```bash
   wget https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
   ```

3. Use the application:
   - Upload a CSV file (e.g., the Titanic dataset)
   - Ask questions in natural language
   - View results, visualizations, and detailed reasoning

## Example

![App Demo](./assets/data_analysis_agent_demo.png)

## Model Details

The Llama 3.3 70B model used in this project has the following specifications:
- **Parameters**: 70B
- **Features**: Advanced reasoning capabilities with fast inference
- **Use Cases**: Complex data analysis, code generation, multi-agent systems
- **Provider**: Groq - optimized for speed with free tier available

## Acknowledgments

- [Groq](https://groq.com/)
- [Meta Llama 3.3](https://llama.meta.com/)
- [Streamlit](https://streamlit.io/)
- [Pandas](https://pandas.pydata.org/)
- [Matplotlib](https://matplotlib.org/)


## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
