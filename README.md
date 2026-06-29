# Flask DevOps Lab Version A and B Resolved

## Usage

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
/api/health returns a simple health check showing the app is running.
/api/config returns the app configuration from config.json.
/api/report returns diagnostic information such as hostname, Python version, and uptime.
