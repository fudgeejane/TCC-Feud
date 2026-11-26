
# TCC Feud

TCC Feud is our own version of the popular Family Feud game, developed using Python. It is a desktop application created as an academic project at Tomas Claudio Colleges.

## About the Project

The application allows a game host to set up games, manage teams, edit questions, and run live game sessions. It is organized into separate modules for the application interface, game setup, live gameplay, and data storage.

## Features

- Game library for viewing and managing games
- Game editor for modifying game content
- Team management
- Team assignment to games
- Question management dialogs
- Live game controls
- Audience board display
- JSON-based storage for game and team data

## Technologies Used

- Python
- Qt for the desktop graphical user interface
- JSON for data storage

## Project Structure

```text
TCC-Feud/
├── assets/
├── database/
├── modules/
├── utils/
├── main.py
├── dev_run.py
└── main.spec
```

## Main Application Components

| Component | File | Description |
|---|---|---|
| Application | `main.py` | Starts the Qt application. |
| Game Library | `home.py` | Provides the home screen and access to game setup. |
| Game Editor | `modify_game.py` | Allows the host to edit games and launch gameplay. |
| Game Dialogs | `game_modal.py` | Handles game-related dialogs. |
| Team Assignment | `addteam_modal.py` | Handles team assignments. |
| Team Management | `teams_modal.py` | Provides team management functions. |
| Question Dialogs | `question_modal.py` | Handles question-related dialogs. |
| Game Controls | `play_game.py` | Controls the live game session. |
| Audience Board | `display_game.py` | Displays game information during gameplay. |
| Data Persistence | `db.py` | Loads and saves game and team data. |

## Installation and Setup

### Requirements

- Python 3
- Required Python packages

### 1. Clone the Repository

```bash
git clone https://github.com/fudgeejane/TCC-Feud.git
```

### 2. Navigate to the Project Folder

```bash
cd TCC-Feud
```

### 3. Install Dependencies

If a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python main.py
```

## Data Storage

TCC Feud uses JSON data to store game and team information. The database module handles loading and saving this information so it can be used by the application.

## Project Purpose

This project was created to apply our knowledge of Python programming and desktop application development. It gave us an opportunity to work with graphical user interfaces, modular programming, and data persistence while developing our own version of a familiar game.

## Developers

**TCC Feud Development Team**

Tomas Claudio Colleges

## Disclaimer

TCC Feud is an independently developed project inspired by the Family Feud game format. It is intended for educational purposes and is not affiliated with, endorsed by, or sponsored by the official Family Feud television show or its owners.
