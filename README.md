# Nursing Shift Scheduler

A web-based nursing shift scheduling application that combines manual scheduling, customizable ward-specific rules, and mathematical optimization to generate practical nurse rosters.

Developed by a nursing student in South Korea, this project originated from real-world scheduling challenges observed during a nursing management practicum.


## Live Demo

[Launch Nursing Shift Scheduler](https://annamju1w-hub.github.io/nursing-shift-scheduler/)

## Background

During my nursing management practicum, a head nurse assigned me to create a monthly shift schedule for a hospital ward.

Although the hospital already had scheduling software, I observed that the head nurse still spent considerable time preparing schedules manually.

Unexpected absences, parental leave, staffing changes, and individual scheduling requirements make nursing schedules particularly complex.

This experience motivated me to explore how AI-assisted software development could make healthcare tools more flexible and accessible.

## Current Features (v0.11)

### Automatic Scheduling
- Constraint-based automatic shift scheduling using HiGHS
- Up to three distinct scheduling candidates
- Candidate comparison and manual selection
- Preservation of fixed assignments during generation
- Automatic staffing coverage and grade-based substitution

### Customizable Scheduling Rules
- Mandatory constraints, approval-based exceptions, and soft preferences
- Configurable minimum days off and night shift limits
- Consecutive working day and night shift restrictions
- Shift transition restrictions
- Previous-month scheduling history integration

### Fairness and Workload Distribution
- Balanced distribution of days off
- Balanced distribution of night shifts
- Individual days-off priorities
- Preferred days-off requests
- Adjustable optimization priorities

### Staff and Schedule Management
- Customizable staff names and group sizes
- Monthly shift pattern assignments (D/N or E/N)
- Dedicated night shift staff management
- Charge nurse scheduling rules
- Special activity assignments (education, conferences, etc.)
- Real-time scheduling conflict detection
- Manual editing with undo and redo

### Data Management
- Excel (.xlsx) export
- CSV export
- JSON save and load
- Offline operation without installation
- Client-side computation without a dedicated server

## Technology Stack

- HTML, CSS, JavaScript
- WebAssembly (WASM)
- HiGHS Optimization Solver
- Mixed-Integer Linear Programming (MILP)
- Web Workers

## Development Roadmap

### Completed

- [x] v0.1 – Initial scheduling interface and shift calculations
- [x] v0.2 – Customizable scheduling environment
- [x] v0.3 – Automatic scheduling and rule validation
- [x] v0.4 – Grade-based staff substitution
- [x] v0.5 – Configurable rules and exception approval
- [x] v0.6 – Dynamic staff management
- [x] v0.7 – Excel export
- [x] v0.8 – Balanced days-off distribution
- [x] v0.9 – Multiple scheduling candidates and comparison
- [x] v0.10 – Night shift fairness optimization
- [x] v0.11 – Charge nurse scheduling refinement

### Planned Improvements

- [ ] Excel import and external schedule validation
- [ ] Improved spreadsheet-style editing
- [ ] Long-term workload balancing across multiple months
- [ ] Weekend and public holiday fairness
- [ ] Customizable ward-specific staffing requirements
- [ ] Flexible staff group and shift type configuration
- [ ] Scheduling rule presets for different wards
- [ ] Improved scheduling feasibility analysis

### Long-Term Vision

- [ ] Support for multiple hospital and ward environments
- [ ] Advanced scheduling analytics
- [ ] AI-assisted natural language scheduling configuration


## Project Goal

My goal is to develop a scheduling tool that can adapt to changing conditions in healthcare environments.

I am interested in bridging the gap between healthcare expertise and software development through AI, allowing healthcare professionals to translate their practical needs into accessible software tools.

## Privacy and Disclaimer

All sample staff information is fictional.

This project is an early-stage educational prototype and is not intended for actual clinical staffing decisions.

## License

MIT License.
