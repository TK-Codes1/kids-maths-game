# Math Masters - Educational Game App

An educational mobile app developed to help children improve their mental arithmetic skills.

## Features

- **Interactive Math Game**: Solve 10 random arithmetic problems in each game.
- **Multiple Operations**: Addition, subtraction, multiplication, and division.
- **Three Difficulty Levels**: 
  - Practice Mode (No time limit)
  - Skilled (20 seconds per question)
  - Expert (10 seconds per question)
- **Engaging UI**: Colorful interface with visual feedback.
- **Sound Effects**: Audio feedback for correct/incorrect answers and achievements.
- **Score Tracking**: Keep track of performance.

## Implementation Details

- **Platform**: Android
- **Language**: Kotlin
- **UI Framework**: Jetpack Compose

## Game Flow

1. **Home Screen**: Select difficulty level and start the game.
2. **Game Screen**: Answer 10 math problems.
   - Each problem is randomly generated.
   - Answers are validated immediately.
   - Time limit applies based on selected difficulty.
3. **Result Screen**: View final score and choose to play again or return to menu.

## Architecture

- **MVVM Pattern**: Used for clean separation of concerns.
- **Jetpack Compose**: Modern UI toolkit for responsive interface.
- **StateFlow**: For reactive state management.

## Extensibility

The app is designed to be easily extended with:
- Additional difficulty levels
- New problem types
- User profiles and history tracking
- Educational content

## Sound Files

Currently, the app includes placeholder text files for sounds. Replace them with actual sound files:
- `correct_answer` - For correct answers
- `wrong_answer` - For incorrect answers
- `success` - For high scores
- `game_over` - For end of game
- `button_click` - For button interactions

## How to Use

1. Clone the repository
2. Open in Android Studio
3. Replace placeholder sound files with actual audio files
4. Run on an emulator or physical device

## Educational Value

This app helps children:
- Practice basic arithmetic operations
- Develop mental math skills
- Learn to work under time constraints (higher levels)
- Build confidence through immediate feedback 