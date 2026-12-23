<!-- iotcircle:readme-overview:start -->
# Group Test Project

> This is a summary of the project\.

![Project hero image](<images/raspberry-pi-5-4.jpg>)

## Project at a Glance

| Item | Details |
|---|---|
| Student | Walid Nouicer |
| University | University of Oulu |
| Programme | Master's Programme |
| Country | Finland |
| Year | 2026 |
| Supervisor | Dinesh Sah |
| Topics | IoT, Embedded Systems |
| Hardware | Raspberry Pi Pico W |
| Software | C/C\+\+ |
| Status | Finished |

## Team contributions

- **Walid Nouicer** — software and dsign
- **Amardeep Kumar** — hardware and docs
<!-- iotcircle:readme-overview:end -->

## What did I build?
Describe the system in 3–5 sentences: what it does, who it is for, and the main technical idea.

## Why does it matter?
Describe the real problem or research motivation. Start with the need, not the technology.

## How does it work?
Add a system architecture figure and explain the data flow.

**Sensor / Input → Edge Device → Communication → Processing → Application / Output**

## Key Results
- Result or measurable achievement 1
- Result or measurable achievement 2
- Result or measurable achievement 3

<!-- iotcircle:readme-links:start -->
## See it in action
- **Repository:** [Repository](<https://github.com/Walid-N-bit/test-group-repo>)
- **Demo:** Not provided
- **Video:** [Video](<https://www.youtube.com/watch?v=Aq5WXmQQooo>)
- **Thesis / report:** Not provided
- **Resume / CV:** Not provided
<!-- iotcircle:readme-links:end -->

## Documentation
1. [Problem](docs/01-problem.md)
2. [Idea](docs/02-idea.md)
3. [System Design](docs/03-system-design.md)
4. [Hardware](docs/04-hardware.md)
5. [Software](docs/05-software.md)
6. [Build & Implementation](docs/06-build.md)
7. [Experiments](docs/07-experiments.md)
8. [Results](docs/08-results.md)
9. [Reflection](docs/09-reflection.md)

## Reproduce this project
1. Prepare the hardware.
2. Install the required software.
3. Configure the system.
4. Run the code.
5. Validate the output.

## What I learned
Summarize the most important lessons. See the detailed reflection for more.

---
### IoT Circle
This project follows the **IoT Circle** documentation model:

**Build → Document → Share → Be Visible.**

Replace all placeholder content before publishing.

## Submitting as a team

Use one repository, one website and one submission. For solo work leave `teammates` empty.
For a group, set `student` to the lead and edit these fields in project.json with everyone's permission.

```json
{
  "lead_contribution": "Built the sensor board and calibrated the probes",
  "teammates": [
    {"name": "Alex Chen", "contribution": "Implemented MQTT and tested reconnection"}
  ]
}
```

Run `python scripts/sync_project.py` and commit the generated files. Check Home, About and the README.
Never commit account emails. Each person should complete their IoT Circle profile first.
The lead selects Group on [Submit](https://iotcircle.org/join.html#submit) and enters up to nine teammates' account emails privately.
Each teammate opens [Account](https://iotcircle.org/account.html) and reviews their public credit before admin review.
A decline closes the submission so the lead can correct it and resubmit. Website credit does not grant GitHub access.
