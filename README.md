# MiniOS — CPU Process Scheduling Simulator

A browser-based Operating Systems course project that demonstrates four CPU scheduling algorithms.

## Features
- Add/remove processes with process ID, arrival time, burst time and priority.
- FCFS, non-preemptive SJF, non-preemptive Priority, and Round Robin scheduling.
- Gantt chart including CPU idle periods.
- Completion, turnaround, waiting and response time for each process.
- Average waiting/turnaround/response times and CPU utilization.
- Example dataset and input validation.

## Run
1. Download or clone this repository.
2. Open `index.html` in Chrome, Firefox, Edge or Safari.
3. Press **Load example** or enter your own processes.
4. Select an algorithm and press **Run simulation**.
5. Change the time quantum when using Round Robin.

No server, package installation, or internet connection is required.

## Definitions
- Turnaround Time = Completion Time − Arrival Time
- Waiting Time = Turnaround Time − Burst Time
- Response Time = First CPU Start Time − Arrival Time
- CPU Utilization = Total CPU Busy Time / Total Elapsed Time × 100%

## Algorithm assumptions
- FCFS: non-preemptive; ties are resolved by input order.
- SJF: non-preemptive; shortest burst among arrived processes is selected.
- Priority: non-preemptive; smaller priority number means higher priority.
- Round Robin: preemptive time slicing; arrivals during a time slice enter the ready queue before the unfinished process is re-queued.

## Suggested GitHub upload
Create a new public repository named `MiniOS-CPU-Scheduling-Simulator`, upload `index.html` and this README, then copy the repository URL into the technical report. Do not claim a repository link until you have actually created it.

## Video demo plan (about 3 minutes)
1. 0:00–0:25 — Introduce MiniOS and the problem of CPU scheduling.
2. 0:25–0:55 — Add processes or load the example dataset.
3. 0:55–1:25 — Run FCFS and explain the Gantt chart.
4. 1:25–1:55 — Run SJF and Priority; compare average waiting time.
5. 1:55–2:25 — Run Round Robin and change the time quantum.
6. 2:25–2:50 — Explain waiting, turnaround, response time and CPU utilization.
7. 2:50–3:00 — Summarize what the project demonstrates.

## Limitations / possible extensions
This is an educational simulator, not a replacement for a real kernel scheduler. SJF and Priority are non-preemptive in this version. Possible extensions include preemptive SJF (SRTF), preemptive Priority, starvation/aging demonstrations, exportable results, and algorithm comparison charts.
