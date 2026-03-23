# Capability: timer-core

## Purpose

計時核心功能 — 倒數計時、開始/暫停/重置控制、工作與休息模式自動切換、長休息週期。

## Requirements

### Requirement: Countdown timer
The system SHALL display a countdown timer starting from the configured work duration (default 25 minutes) in MM:SS format.

#### Scenario: Timer counts down every second
- **WHEN** user clicks the start button
- **THEN** the timer SHALL decrement by 1 second each second, using Date.now() time-diff calculation for accuracy

#### Scenario: Timer displays zero-padded format
- **WHEN** the remaining time is 5 minutes and 3 seconds
- **THEN** the display SHALL show "05:03"

### Requirement: Start and pause
The system SHALL provide a single toggle button for start and pause.

#### Scenario: Start the timer
- **WHEN** the timer is stopped and user clicks the start/pause button
- **THEN** the timer SHALL begin counting down

#### Scenario: Pause the timer
- **WHEN** the timer is running and user clicks the start/pause button
- **THEN** the timer SHALL pause at the current remaining time

### Requirement: Reset timer
The system SHALL provide a reset button that stops the timer and resets to the current mode's full duration.

#### Scenario: Reset during countdown
- **WHEN** user clicks the reset button while the timer is running
- **THEN** the timer SHALL stop and reset to the full duration of the current mode (work or break)

#### Scenario: Reset while paused
- **WHEN** user clicks the reset button while the timer is paused
- **THEN** the timer SHALL reset to the full duration of the current mode

### Requirement: Auto-switch between work and break
The system SHALL automatically switch between work and break modes when the timer reaches zero.

#### Scenario: Work session ends
- **WHEN** the work timer reaches 00:00
- **THEN** the system SHALL switch to break mode and start the break timer automatically

#### Scenario: Break session ends
- **WHEN** the break timer reaches 00:00
- **THEN** the system SHALL switch to work mode and start the work timer automatically

### Requirement: Long break every 4 pomodoros
The system SHALL use a 15-minute long break (default) after every 4 completed work sessions, instead of the normal 5-minute short break.

#### Scenario: Fourth pomodoro completed
- **WHEN** the user completes the 4th work session (and 8th, 12th, etc.)
- **THEN** the break duration SHALL be the long break duration (default 15 minutes)

#### Scenario: Non-fourth pomodoro completed
- **WHEN** the user completes a work session that is not a multiple of 4
- **THEN** the break duration SHALL be the short break duration (default 5 minutes)

### Requirement: Status display
The system SHALL display the current mode as text: "專注中" during work sessions and "休息中" during break sessions.

#### Scenario: Work mode active
- **WHEN** the timer is in work mode
- **THEN** the status text SHALL display "專注中"

#### Scenario: Break mode active
- **WHEN** the timer is in break mode
- **THEN** the status text SHALL display "休息中"
