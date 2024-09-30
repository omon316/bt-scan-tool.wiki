# Installation & Setup

## Prerequisites
- **Python 3.x**: Ensure Python is installed.
- **pip**: The Python package installer should be available.

## Clone the Repository
1. Clone the GitHub repository:
    ```bash
    git clone https://github.com/omon316/bt-scan-web.git
    cd bt-scan-web
    ```

2. Install the Python dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3. Create a `config.json` file for your API keys:
    ```json
    {
      "telegram": {
        "api_token": "YOUR_API_TOKEN",
        "chat_id": "YOUR_CHAT_ID"
      }
    }
    ```

4. Start the web server:
    ```bash
    python3 main.py
    ```

Now you can access the web application in your browser via `http://localhost:5000`.
