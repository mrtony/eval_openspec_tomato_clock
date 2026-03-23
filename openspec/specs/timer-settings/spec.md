# Capability: timer-settings

## Purpose

設定與持久化 — 自訂工作/休息時間、今日完成番茄數顯示、localStorage 資料持久化。

## Requirements

### Requirement: Customizable durations
The system SHALL allow users to customize work duration, short break duration, and long break duration.

#### Scenario: User changes work duration
- **WHEN** user sets work duration to 30 minutes via the settings UI
- **THEN** the next work session SHALL use 30 minutes as the countdown duration

#### Scenario: User changes short break duration
- **WHEN** user sets short break to 10 minutes
- **THEN** the next short break SHALL use 10 minutes

#### Scenario: User changes long break duration
- **WHEN** user sets long break to 20 minutes
- **THEN** the next long break SHALL use 20 minutes

#### Scenario: Settings persist across page reload
- **WHEN** user customizes durations and reloads the page
- **THEN** the custom durations SHALL be restored from localStorage

### Requirement: Today's completed pomodoro count
The system SHALL display the number of work sessions (pomodoros) completed today.

#### Scenario: Completing a work session
- **WHEN** the work timer reaches 00:00
- **THEN** the completed count SHALL increment by 1 and be displayed on the page

#### Scenario: Count persists across reload
- **WHEN** user reloads the page on the same day
- **THEN** the completed count SHALL be restored from localStorage

#### Scenario: Count resets on new day
- **WHEN** the page is loaded on a new calendar day
- **THEN** the completed count SHALL reset to 0

### Requirement: Default values
The system SHALL use sensible defaults when no custom settings exist.

#### Scenario: First visit defaults
- **WHEN** the user opens the app for the first time (no localStorage data)
- **THEN** work duration SHALL be 25 minutes, short break SHALL be 5 minutes, long break SHALL be 15 minutes
