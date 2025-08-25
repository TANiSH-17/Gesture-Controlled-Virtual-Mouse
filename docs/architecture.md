### System Flowchart (Gesture Controlled Virtual Mouse + Proton)

```mermaid
flowchart TD
    subgraph UI[Frontend UI - Eel]
        A[index.html + main.js]
        A -->|user types/clicks| B[eel.getUserInput(msg)]
        A <-->|eel.expose| C[addUserMsg / addAppMsg]
    end

    subgraph App[Python UI Bridge]
        D[app.ChatBot.start()\n- eel.init(web)\n- eel.start(index.html)]
        E[Queue userinputQueue]
        F[@eel.expose getUserInput(msg)\n-> enqueue]
        D --> F
        F --> E
        D --> C
    end

    subgraph VA[Proton Voice Assistant]
        G[Proton.py main thread]
        H[record_audio()\nSpeechRecognition + Microphone]
        I[respond(voice_data)]
        J[pyttsx3 TTS reply()]
        G -->|Thread| D
        G -->|boot| J
        G -->|loop| H
        G -->|loop or GUI| K{ChatBot.isUserInput()?}
        K -->|yes| L[pop from Queue]
        K -->|no| H
        L --> I
        H --> I
        I --> J
        J --> C
    end

    subgraph GR[Gesture Recognition]
        M[Gesture_Controller.GestureController]
        N[OpenCV VideoCapture]
        O[MediaPipe Hands\nlandmarks]
        P[HandRecog\n- set_finger_state\n- get_gesture]
        Q[Controller.handle_controls]\n
        M --> N
        N --> O
        O -->|multi_handedness| M
        M --> P
        P --> Q
        Q -->|pyautogui| R[Mouse/Keyboard events]
        Q -->|pycaw| S[System Volume]
        Q -->|screen_brightness_control| T[Display Brightness]
        Q -->|scroll| R
    end

    subgraph OS[Host System]
        R
        S
        T
        U[webbrowser]
        V[os.startfile / file system]
    end

    I -->|"Proton launch gesture recognition"| M
    I -->|"Proton stop gesture recognition"| M
    I -->|"search ..."| U
    I -->|"location ..."| U
    I -->|"list/open/back"| V
    I -->|Ctrl+C/V| R
    I -->|"exit"| D
```

### Library Responsibilities
- SpeechRecognition: capture and transcribe microphone audio in `record_audio()`.
- pyttsx3: offline TTS for `reply()`; voices configured at startup.
- eel: Python <-> JS bridge; exposes `getUserInput` and pushes messages to the UI.
- OpenCV: camera frames acquisition and display window for gesture view.
- MediaPipe: hand detection and landmarks for gesture computation.
- pyautogui: cursor movement, clicks, drag, scroll, key combos.
- pycaw: master volume control for Windows.
- screen-brightness-control: brightness adjustments.
- webbrowser: open Google search and Maps.
- wikipedia (installed): available for future intents (not used in current flow).

### Runtime Entry Points
- Voice Assistant: run `python src/Proton.py`.
- Gesture Only: instantiate `GestureController` and call `start()`.

### Notes
- On "exit", Proton stops gesture mode if active and asks the UI to close.
- The UI runs on Eel with Chrome mode on `localhost:27005`.
