# Usage & Features

## Accessing the Web Interface
1. Start the Flask server with:
    ```bash
    python3 main.py
    ```
2. Open your browser and go to `http://localhost:5000` or `http://<your-ip>:5000`.

3. Choose your Bluetooth adapter.
4. CLI is self explaining

## Main Features
### Live Bluetooth Scan
- Displays Bluetooth devices detected in real-time.
- Shows device names and MAC addresses.

### Statistics
- Visualizes the scanning data over time using charts.
- Supports data analysis through the GPT API.

### Telegram Integration
- Sends notifications to a Telegram chat when new devices are found.


### Log Format
#### Every detected MAC Address receives an 
- individual number, 001, 002...
- Time stamp - DD HHMM MONTH - 03 1024 SEP
- MAC Address
- Detected Name

#### Example: 
- NUM DD HHMM MONTH MAC-ADDRESS NAME
- 001 03 1013 SEP 6X:55:44:3X:2X:11 [TV] Samsung Series (80)
- 002 03 1013 SEP 1X:22:33:4X:5X:66 MAC-BOOK
- 001 03 1024 SEP 1X:22:33:4X:5X:66 MAC-BOOK
- 002 03 1024 SEP 6X:55:44:3X:2X:11 [TV] Samsung Series (80)

