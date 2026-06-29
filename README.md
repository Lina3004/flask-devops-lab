# Flask DevOps Lab Version A

## Usage

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
/api/health returns a simple health check showing the app is running.
/api/config returns the app configuration from config.json.
/api/report returns diagnostic information such as hostname, Python version, and uptime.

Then click the green **Commit changes...** button at the top right.

In the commit message box, write:

```text
docs: add root README usage documentation
