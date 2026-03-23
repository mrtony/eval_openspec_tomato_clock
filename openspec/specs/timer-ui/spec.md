# Capability: timer-ui

## Purpose

介面呈現 — 大字倒數顯示、圓形進度環、紅/綠主題色切換、全螢幕友善佈局。

## Requirements

### Requirement: Large countdown display
The timer digits SHALL be displayed in a very large font size (minimum 4rem), centered on the page, easily readable from a distance.

#### Scenario: Timer is visible at a glance
- **WHEN** the page is loaded
- **THEN** the countdown digits SHALL be the most prominent element, displayed in large monospace or tabular-nums font

### Requirement: Circular progress ring
The system SHALL display an SVG circular progress ring around the countdown timer that represents the remaining time proportion.

#### Scenario: Full duration remaining
- **WHEN** the timer is at full duration (just started or reset)
- **THEN** the progress ring SHALL be fully filled (100%)

#### Scenario: Halfway through
- **WHEN** half the time has elapsed
- **THEN** the progress ring SHALL show 50% filled

#### Scenario: Timer complete
- **WHEN** the timer reaches zero
- **THEN** the progress ring SHALL be empty (0%)

### Requirement: Work theme (red)
The system SHALL use a red color theme during work sessions.

#### Scenario: Work mode active
- **WHEN** the timer is in work mode
- **THEN** the progress ring, status text, and accent colors SHALL use red tones (e.g., #e74c3c)

### Requirement: Break theme (green)
The system SHALL use a green color theme during break sessions.

#### Scenario: Break mode active
- **WHEN** the timer is in break mode
- **THEN** the progress ring, status text, and accent colors SHALL use green tones (e.g., #2ecc71)

### Requirement: Smooth theme transition
The system SHALL smoothly transition between work and break color themes using CSS transitions.

#### Scenario: Switching from work to break
- **WHEN** the timer switches from work to break mode
- **THEN** the color theme SHALL transition smoothly (CSS transition, ~0.5s)

### Requirement: Large clear buttons
The start/pause and reset buttons SHALL be large and easy to tap/click, with clear visual distinction.

#### Scenario: Buttons are accessible
- **WHEN** the page is loaded
- **THEN** the buttons SHALL have minimum 48px touch target and clear labels

### Requirement: Fullscreen-friendly layout
The layout SHALL be vertically and horizontally centered, suitable for fullscreen focus use.

#### Scenario: Fullscreen viewing
- **WHEN** the user views the page in fullscreen
- **THEN** all content SHALL be centered with appropriate spacing, using the full viewport
