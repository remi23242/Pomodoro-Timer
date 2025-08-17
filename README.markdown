# Pomodoro Timer

A Pomodoro technique timer application built with Python using the `tkinter` library. The application features a tomato icon (symbolizing the Pomodoro technique), a countdown timer for work sessions, short breaks, and long breaks, and checkmarks to track completed cycles. The UI is customizable with color-coded labels for different phases.

## Table of Contents
- [Features](#features)
- [Files](#files)
- [Requirements](#requirements)
- [How to Run](#how-to-run)
- [Gameplay](#gameplay)
- [Future Improvements](#future-improvements)
- [License](#license)

## Features

- **Pomodoro Cycle**: Alternates between work sessions (1 minute), short breaks (5 minutes), and long breaks (20 minutes) every 4 cycles.
- **Timer Display**: Shows countdown in MM:SS format on a tomato background.
- **Checkmarks**: Displays "✔" marks for each completed work session (one per two cycles).
- **Color-Coded Phases**: Green for work, pink for short breaks, and red for long breaks.
- **Controls**: Start and reset buttons to manage the timer.

## Files

- `main.py`: Main script for the Pomodoro timer application.
- `day28/tomato.png`: Tomato image used as the timer background (replace with the provided tomato graphic if needed).

## Requirements

- Python 3.x
- `tkinter` module (included in standard Python library)
- A tomato image file (`tomato.png`) in the `day28` subdirectory

## How to Run

1. Ensure Python is installed on your system.
2. Clone the repository:
   ```bash
   git clone https://github.com/remi23242/Pomodoro-Timer.git
   ```
3. Navigate to the project directory:
   ```bash
   cd Pomodoro-Timer
   ```
4. Ensure `tomato.png` is in the `day28` subdirectory (use the provided tomato image or a similar PNG file).
5. Run the application:
   ```bash
   python main.py
   ```

## Gameplay

- The timer starts in "Work Time" mode (1 minute) when the "Start" button is clicked.
- After each work session, it switches to a "Short Break" (5 minutes) for odd cycles or a "Long Break" (20 minutes) after every 4th cycle.
- The countdown updates every second, displayed on a tomato graphic.
- Checkmarks ("✔") appear below the timer, incrementing after each work session.
- Click "Reset" to stop the timer, clear the display, and reset the cycle count.

## Future Improvements

- Add customizable session durations via input fields.
- Implement sound alerts for session transitions.
- Add a progress bar or visual indicator for remaining time.
- Include a task list or notes section for productivity tracking.
- Allow saving and loading timer settings.

## License

This project is open-source and available under the MIT License.