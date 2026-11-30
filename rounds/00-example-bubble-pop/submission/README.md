# Bubble Pop

A calming bubble-popping app for infants. Colorful bubbles drift up a black screen and pop (with sound) when touched.

## Requirements

- Python 3 (comes pre-installed on macOS and most Linux systems)
- A modern web browser (Chrome, Safari, Firefox)
- A phone/tablet on the same Wi-Fi network (optional)

## How to Run

### macOS / Linux

1. Open **Terminal**
2. Navigate to this folder:
   ```
   cd path/to/bubble-pop
   ```
3. Start the server:
   ```
   python3 -m http.server 8080 --bind 0.0.0.0
   ```
4. Open your browser and go to:
   ```
   http://localhost:8080
   ```

### Accessing from a Phone or Tablet (same Wi-Fi)

1. Find your computer's local IP address:
   - **macOS:** System Settings → Wi-Fi → click your network → IP address (e.g. `192.168.1.42`)
   - **Linux:** Run `hostname -I` in Terminal
2. On your phone's browser, go to:
   ```
   http://<your-ip-address>:8080
   ```
   Example: `http://192.168.1.42:8080`

### Windows

1. Open **Command Prompt** or **PowerShell**
2. Navigate to this folder:
   ```
   cd path\to\bubble-pop
   ```
3. Start the server:
   ```
   python -m http.server 8080 --bind 0.0.0.0
   ```
4. Open your browser and go to:
   ```
   http://localhost:8080
   ```

## Stopping the Server

Press `Ctrl + C` in the Terminal / Command Prompt window.
