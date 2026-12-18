# Simple Stopwatch

A simple browser-based stopwatch with countdown, start, pause, resume, and reset controls.

## Features

- Start and run a stopwatch
- Countdown for up to 20 seconds before automatically starting
- Pause and resume without counting paused time
- Reset the stopwatch back to zero
- Large, high-contrast controls for easy use

## Use

Open `index.html` in a browser, or serve the repository with any static web server.

1. Choose **COUNTDOWN** to enter a countdown duration in seconds, or choose **START** to begin immediately.
2. Use **PAUSE** to stop the timer without losing elapsed time.
3. Use **START** again to resume from where it paused.
4. Use **RESET** to cancel the active interval and return the stopwatch to zero.

## States

The stopwatch uses four states:

- **Reset**: Occurs on boot or after the reset button is pressed.
- **Countdown**: Starts the countdown sequence.
- **Running**: Occurs after the start/countdown button is pressed.
- **Paused**: Occurs after the pause button is pressed.

|              | **Reset**        | **Countdown**           | **Running**      | **Paused**       |
|--------------|------------------|-------------------------|------------------|------------------|
| **Active**   | Countdown, Start | Reset                   | Pause, Reset     | Start, Reset     |
| **Inactive** | Pause, Reset     | Countdown, Start, Pause | Countdown, Start | Countdown, Pause |

## How It Works

- Every time **START** is pressed, the application sets a new `startTime` and starts the `updateTime` interval.
- The running display is calculated from `Date.now() - startTime` and formatted as `MM:SS:T`, where `T` is one decisecond.
- Reset cancels the stopwatch and countdown intervals.
- When paused, the application stores a new `pauseTime`.
- When resumed after a pause, it calculates the pause duration by subtracting `pauseTime` from the current time, then adds that duration to `startTime` so paused time is excluded.
- Resetting from pause does not perform any additional work.

## License

This project is licensed under the [MIT License](LICENSE).
