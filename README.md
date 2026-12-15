# Vaigai Parcel Service (VPS) Tool

JRBA Section 2 – Software Programmer | Register No: `<RegisterNumber>` | Name: `<YourName>`

A small Python tool for Vaigai Parcel Service (VPS), a courier company in Tiruchirappalli. It checks the daily bookings CSV, works out the charge for every parcel, finds the short#est van route between towns, exports a JSON report and includes a fixed monthly billing module. It uses only the Python standard library and `pytest`.

## Setup and run

Run every command from the top folder of this repository.

```
python -m venv .venv
.venv\Scripts\activate            # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m pytest
```

## Commands of `vps.py`

| Command | What it does | Exit codes |
|---|---|---|
| `python vps.py summary <bookings.csv>` | Prints 4 lines: valid bookings, rejected rows, total charge and count by service | 0 ok; 1 file not found or unreadable |
| `python vps.py export <bookings.csv> <output.json>` | Writes `valid_count`, `rejected`, `total_charge` and `parcels` to a JSON file and creates the output folder | 0 ok; 1 file not found or cannot write |
| `python vps.py route <from> <to> [--roads <file>]` | Prints the shortest route and km, for example `Tiruchirappalli -> Dindigul -> Madurai (165 km)`; prints `No route from <from> to <to>` if there is none | 0 ok or no route; 1 unknown town or file not found |

Errors are printed to stderr as `Error: ...` and never show a Python traceback.

Examples:

```
python vps.py summary data/bookings.csv
python vps.py export data/bookings.csv out/report.json
python vps.py route Tiruchirappalli Madurai
```

## What is in each task

| Task | Files | What it does |
|---|---|---|
| 1. Algorithms | `algorithms.py`, `COMPLEXITY.md`, `bench.py` | Hand-written `binary_search` and stable `merge_sort`, `find_duplicates`, `top_k_heaviest`, `build_graph` and `shortest_route` (Dijkstra with `heapq`). `COMPLEXITY.md` gives the Big-O of each function with a reason. `bench.py` times `x in list`, `binary_search` and `x in set` for n = 1,000 to 1,000,000. |
| 2. Classes | `models.py` | `Parcel` with `StandardParcel`, `ExpressParcel` and `FragileParcel` (which uses `super().charge()`), `InvalidStatusError`, `make_parcel()` and `Hub`. Input is validated with `ValueError` and status changes are tracked in `history`. |
| 3. Command-line tool | `vps.py`, `data/bookings.csv`, `data/roads.csv` | Reads the messy bookings file without crashing, rejects bad rows with the line number and reason, and provides the `summary`, `export` and `route` commands. |
| 4. Debugging and tests | `billing.py`, `tests/test_vps.py`, `BUGS.md`, `.github/workflows/tests.yml` | 6 bugs fixed in `billing.py`, each with its own test and "Fix:" commit. 23 tests cover all 4 modules, and GitHub Actions runs them on every push. |
| 5. Responsible AI use | Google Drive: `SP_<RegisterNumber>_AI_Log` and the Report | AI was used as a helper. Each prompt, how the answer was checked and whether it was correct are recorded in the AI Log. Code written with AI help is marked `# AI-assisted (...), checked by me`. |

## Project layout

```
algorithms.py        Task 1 - search, sort and route functions
COMPLEXITY.md        Task 1 - Big-O of each function
bench.py             Task 1 - timing experiment
models.py            Task 2 - parcel classes and Hub
vps.py               Task 3 - command-line tool
billing.py           Task 4 - billing module (bugs fixed)
BUGS.md              Task 4 - table of the 6 bugs
tests/test_vps.py    Task 4 - automated tests
data/roads.csv       road distances between towns
data/bookings.csv    sample bookings (with deliberate mistakes)
.github/workflows/tests.yml   runs the tests on GitHub Actions
requirements.txt     pytest
```

## Expected results with the sample data

- `summary data/bookings.csv`: 11 valid bookings, 7 rejected rows (lines 5, 9, 10, 12, 13, 18, 20), total charge Rs 2085.
- `route Tiruchirappalli Madurai`: 165 km via Dindigul.
- `route Tiruchirappalli Rameswaram`: no route (the two groups of towns are not connected).

## Notes

- Never commit `.venv/` or `out/` (they are in `.gitignore`).
- Everything outside this repository (Report, AI Log and demo video) is in the Google Drive folder `JRBA_Programmer_<CollegeCode>_<RegisterNumber>_<YourName>`.
