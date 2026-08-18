# Instagram Follow Request Canceller

## Setup

### 1. Install Python

Install Python 3.10 or newer.

Verify the installation:

```bash
python --version
```

On Windows, you can also use:

```bash
py --version
```

### 2. Install Google Chrome

Install Google Chrome and make sure it opens normally.

You do not need to manually download ChromeDriver when using a recent version of Selenium.

### 3. Download the project

Clone the repository or download it as a ZIP file from GitHub.

The project should contain:

```text
instagram-request-canceller/
├── cancel_requests.py
├── requirements.txt
└── .gitignore
```

### 4. Install Python dependencies

Open a terminal inside the project folder and run:

```bash
pip install -r requirements.txt
```

Alternatively:

```bash
python -m pip install -r requirements.txt
```

### 5. Get your Instagram data export

Request/download your Instagram data export through Instagram's account settings.

Make sure you have the HTML file containing your pending follow requests.

Rename it to:

```text
pending_follow_requests.html
```

Place it in the same folder as `cancel_requests.py`:

```text
instagram-request-canceller/
├── cancel_requests.py
├── pending_follow_requests.html
├── requirements.txt
└── .gitignore
```

### 6. Run the program

Open a terminal in the project folder and run:

```bash
python cancel_requests.py
```

Or on Windows:

```bash
py cancel_requests.py
```

### 7. Log into Instagram

Chrome will open automatically.

Log into Instagram **manually** in the browser.

After logging in, return to the terminal and press:

```text
Enter
```

The program will then process the usernames from the export.

### 8. Important

Do not upload your personal:

```text
pending_follow_requests.html
```

to GitHub.

Do not put your Instagram username, password, cookies, session information, or authentication tokens inside the Python code.

Keep the export file local to your computer.

### 9. Troubleshooting

If Python is not recognized:

```bash
python --version
```

If that fails on Windows, try:

```bash
py --version
```

If the dependencies are missing:

```bash
python -m pip install -r requirements.txt
```

If Chrome does not start, make sure Google Chrome is installed and updated.

If the script cannot find the export file, verify that:

```text
pending_follow_requests.html
```

is in the same directory as:

```text
cancel_requests.py
```
