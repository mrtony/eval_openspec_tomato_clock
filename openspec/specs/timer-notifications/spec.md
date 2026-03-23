# Capability: timer-notifications

## Purpose

通知機制 — Web Audio API 提示音、瀏覽器桌面通知、頁面內通知備案方案。

## Requirements

### Requirement: Audio notification via Web Audio API
The system SHALL play a synthesized notification sound using the Web Audio API when the timer reaches zero.

#### Scenario: Work session ends
- **WHEN** the work timer reaches 00:00
- **THEN** the system SHALL play a pleasant chime sound synthesized via OscillatorNode

#### Scenario: Break session ends
- **WHEN** the break timer reaches 00:00
- **THEN** the system SHALL play a notification sound

#### Scenario: AudioContext initialization
- **WHEN** the user clicks the start button for the first time
- **THEN** the system SHALL initialize the AudioContext (to satisfy browser autoplay policies)

### Requirement: Browser desktop notification
The system SHALL send a browser Notification when the timer reaches zero, with appropriate message.

#### Scenario: Work session ends notification
- **WHEN** the work timer reaches 00:00
- **THEN** the system SHALL send a notification with the message "休息一下吧！"

#### Scenario: Break session ends notification
- **WHEN** the break timer reaches 00:00
- **THEN** the system SHALL send a notification with the message "開始專注！"

#### Scenario: Notification permission not granted
- **WHEN** the user has not granted notification permission
- **THEN** the system SHALL request permission on first timer start

### Requirement: In-page notification fallback
The system SHALL display an in-page notification banner as a fallback when browser notifications are unavailable or denied.

#### Scenario: Browser notification denied
- **WHEN** the timer reaches zero and notification permission is denied
- **THEN** the system SHALL display a visible banner/toast on the page with the notification message

#### Scenario: Banner auto-dismiss
- **WHEN** an in-page notification is displayed
- **THEN** it SHALL automatically dismiss after 5 seconds or when the user clicks it
