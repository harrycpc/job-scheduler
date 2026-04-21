# Job Scheduler

A simple job scheduler demo with:
- A Python backend that models and executes jobs concurrently
- A minimal Node.js Express server that runs the Python app and returns its output

This project is useful for learning:
- Object-oriented design in Python (base class + subclasses)
- Basic task lifecycle management (pending/completed/failed)
- Thread-based concurrent execution
- Calling Python from a Node.js API

## Project Structure

```text
.
├── server.js                 # Express API entrypoint
├── package.json              # Node dependencies/scripts
├── backend/
│   ├── app.py                # Builds jobs, runs executor, prints summary
│   ├── models.py             # Job, EmailJob, DataProcessingJob
│   ├── task_manager.py       # Tracks jobs by status
│   ├── executor.py           # Runs jobs in threads
│   └── errors.py             # Custom job execution exception
└── myenvpy/                  # Local Python virtual environment (optional)
```

## Prerequisites

- Node.js 18+
- Python 3.10+

Check versions:

```bash
node -v
python --version
```

## Setup

1. Install Node dependencies

```bash
npm install
```

2. (Optional but recommended) activate Python virtual environment

```bash
source myenvpy/bin/activate
```

If you do not have one yet:

```bash
python -m venv myenvpy
source myenvpy/bin/activate
```

## Run

### Option A: Run through Node API

Start the server:

```bash
npm start
```

Then call the endpoint:

```bash
curl http://localhost:3000/
```

The endpoint executes `backend/app.py` and returns the printed output.

### Option B: Run Python directly

```bash
cd backend
python app.py
```

## What the Scheduler Does

- Builds a small list of demo jobs:
	- Email jobs
	- Data processing jobs
- Registers all jobs as `pending`
- Executes jobs concurrently with threads
- Simulates occasional failures
- Updates status in `TaskManager`:
	- `pending` -> `completed`
	- `pending` -> `failed`
- Prints a final summary count

Example summary:

```text
=== SUMMARY ===
Pending:   0
Completed: 3
Failed:    1
```

## Notes

- If `python` is not recognized on your machine, update `PY` command in `server.js` to `python3`.
- Random failures are intentional in `executor.py` to demonstrate error handling.

## Future Improvements

- Add unit tests for job status transitions
- Add retry policy for failed jobs
- Add job priority and queue ordering
- Add a JSON API response format instead of plain text
