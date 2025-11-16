# Multi-Agent Banking Pipeline with Fraud Detection

A production-ready multi-agent system for banking transaction fraud detection using the Model Context Protocol (MCP) with fault tolereance.

## Features

- **Multi-Agent Architecture**: Separate agents for data ingestion, processing, and fraud inference
- **MCP Integration**: Support for local and external MCP servers
- **REST API**: FastAPI-based web API with API key authentication
- **Flexible Data Sources**: Support for Kaggle datasets and local CSV files
- **Scalable Processing**: Chunked reading for large datasets
- **Production Ready**: Modular structure, proper error handling, and logging

## Project Structure

```
.
├── src/
│   ├── __init__.py
│   ├── config/          # Configuration and settings
│   ├── data/            # Data ingestion and loading
│   ├── models/          # ML models (fraud detection)
│   ├── mcp/             # MCP servers and clients
│   ├── api/             # FastAPI web API
│   ├── agents/          # Agent implementations
│   └── utils/           # Utility functions
├── tests/               # Test files
├── main.py              # Main entry point
├── requirements.txt     # Python dependencies
└── README.md            # This file
```

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd iitJ_sde_assignment
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. (Optional) For Kaggle dataset support:
```bash
pip install kagglehub
# Configure Kaggle credentials: https://github.com/Kaggle/kaggle-api
```

## Usage

### Running the Pipeline

Run the complete pipeline with default settings:
```bash
python main.py
```

Process a local CSV file:
```bash
python main.py --csv path/to/file.csv
```

Limit the number of rows processed:
```bash
python main.py --csv path/to/file.csv --max-rows 1000
```

### Running MCP Servers

Run the Data Source MCP server:
```bash
python main.py data-source
```

Run the Fraud Inference MCP server:
```bash
python main.py fraud-inference
```

### Running the Web API

Start the FastAPI web server:
```bash
python main.py web-api
```

With custom host and port:
```bash
python main.py web-api --api-host 127.0.0.1 --api-port 8000
```

The API will be available at:
- API: `http://localhost:8000`
- Documentation: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/health`

### API Authentication

The API uses Bearer token authentication. Set the API key via environment variable:
```bash
export FRAUD_DETECTION_API_KEY=your-secret-key
python main.py web-api
```

If not set, a random key will be generated (shown in console output).

### API Endpoints

- `POST /api/v1/predict` - Predict fraud score for a single transaction
- `POST /api/v1/explain` - Get fraud prediction with explanation
- `POST /api/v1/batch` - Process multiple transactions in batch
- `GET /health` - Health check endpoint

Example API request:
```bash
curl -X POST "http://localhost:8000/api/v1/predict" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "TRANSFER",
    "amount": 100000.0,
    "oldbalanceOrg": 500000.0,
    "newbalanceOrig": 400000.0,
    "oldbalanceDest": 0.0,
    "newbalanceDest": 100000.0,
    "nameOrig": "C1234567890"
  }'
```

## Configuration

Configuration is managed through environment variables:

- `EXTERNAL_DATA_SOURCE_MCP_URL` - URL for external data source MCP server
- `EXTERNAL_FRAUD_INFERENCE_MCP_URL` - URL for external fraud inference MCP server
- `FRAUD_DETECTION_API_KEY` - API key for web API authentication
- `API_HOST` - Host for web API server (default: 0.0.0.0)
- `API_PORT` - Port for web API server (default: 8000)

## Architecture

### Agents

1. **Data Ingestion Agent**: Fetches raw transaction data from Kaggle or local files
2. **Data Processing Agent**: Processes and cleans transaction data, adds tracking IDs
3. **Fraud Inference Agent**: Performs fraud detection and generates explanations

### MCP Servers

- **Data Source MCP Server**: Provides data ingestion capabilities
- **Fraud Inference MCP Server**: Provides fraud detection capabilities

### Models

- **FraudDetectorModel**: ML model for fraud score prediction and feature importance

## Development

### Running Tests

```bash
# Add tests to tests/ directory
pytest tests/
```

### Code Structure

The codebase follows a modular structure:
- Each module has a clear responsibility
- Dependencies are injected where possible
- Configuration is centralized
- Error handling is comprehensive

## License

[Add your license here]

## Contributing

[Add contribution guidelines here]



