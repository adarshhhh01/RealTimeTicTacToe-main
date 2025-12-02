# Real-Time Tic-Tac-Toe

A classic Tic-Tac-Toe game that allows two players to compete against each other in real-time over the internet. This project uses Node.js with Socket.IO to enable real-time communication between clients.

## Features

-   **Real-Time Multiplayer:** Play against another person live.
-   **Player Matching:** Enter your name and find an opponent to start a game.
-   **Turn-Based Gameplay:** The UI clearly indicates whose turn it is to play.
-   **Win and Draw Detection:** The game automatically detects and announces a win, loss, or draw.
-   **Simple & Clean UI:** An intuitive and easy-to-use interface built with HTML and CSS.

## Technologies Used

-   **Frontend:**
    -   HTML5
    -   CSS3
    -   JavaScript
-   **Backend:**
    -   Node.js
    -   Socket.IO (for WebSocket communication)

## How to Play

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/RealTimeTicTacToe-main.git
    cd RealTimeTicTacToe-main
    ```

2.  **Install dependencies:**
    You will need Node.js installed. The server-side code (which is not included in the context but is necessary for this to work) would require dependencies. Typically, you would run:
    ```bash
    npm install
    ```

3.  **Start the server:**
    ```bash
    node your-server-file.js
    ```

4.  **Open the game in your browser:**
    Open `index.html` in two different browser tabs or on two different devices to simulate two players.

5.  **Start Playing:**
    -   Enter a unique name for each player and click "Search for a player".
    -   Once two players have joined, the game will start.
    -   Take turns clicking on the grid to place your 'X' or 'O'.
    -   The first player to get three in a row wins!

## Code Overview

### `index.html`
This file contains all the frontend logic for the game.
-   **HTML**: Defines the structure of the game board, input fields for player names, and display areas for game status (like whose turn it is).
-   **CSS**: Provides the styling for the game, including the layout, fonts, and colors, to create a visually appealing experience.
-   **JavaScript (Client-side)**:
    -   Connects to the Socket.IO server to handle real-time communication.
    -   Emits events when a player searches for a game (`find`) or makes a move (`playing`).
    -   Listens for events from the server to update the game board and UI (`find`, `playing`).
    -   Includes the logic for checking win, lose, or draw conditions after each move.
