# VOCALYZE---A-Voice-Assistant-
#Take Action
import os 
import time
import re
import datetime as dt
import pyautogui as pg
from difflib import get_close_matches




# ------- CONFIG -------
WAKE_WORDS = ("shivaji", "computer")  # Keep only the correct words
BEEP = True
SCREENSHOT_DIR = os.path.join(os.path.expanduser("~"), "Pictures", "VoiceShots")
os.makedirs(SCREENSHOT_DIR, exist_ok=True)
pg.FAILSAFE = True

# ------- Helper functions -------
def say_ready():
    if BEEP:
        print('\a', end='', flush=True)

def nowstamp():
    return dt.datetime.now().strftime("%Y-%m-%d_%H-%M-%S")

WAKE_WORD_ALIASES = {
    "shivaji": ["shivaji"],
    "computer": ["computer"]
}

def contains_wake(text):
    text = text.lower().strip()
    words = text.split()

    for word in words[:2]:  # Check first two words
        for correct_wake, variants in WAKE_WORD_ALIASES.items():
            if word in variants:
                return correct_wake  # Always return canonical wake word
    return None


# ------- ACTIONS -------
def maximize_window():
    pg.hotkey('alt', 'space'); time.sleep(0.05); pg.press('x')

def minimize_window():
    pg.hotkey('alt', 'space'); time.sleep(0.05); pg.press('n')

def close_window():
    pg.hotkey('alt', 'f4')

def switch_window():
    pg.keyDown('alt'); pg.press('tab'); time.sleep(0.15); pg.keyUp('alt')

def snap_left():
    pg.hotkey('winleft', 'left')

def snap_right():
    pg.hotkey('winleft', 'right')

def volume_up():
    pg.press('volumeup')

def volume_down():
    pg.press('volumedown')

def volume_mute():
    pg.press('volumemute')

def brightness_up():
    for _ in range(2):
        pg.press('brightnessup')

def brightness_down():
    for _ in range(2):
        pg.press('brightnessdown')

def take_screenshot():
    path = os.path.join(SCREENSHOT_DIR, f"snap_{nowstamp()}.png")
    pg.screenshot(path)
    print(f"[Saved] {path}")

def open_app(name):
    name = name.lower()
    if "chrome" in name:
        os.startfile("chrome")
    elif "notepad" in name:
        os.system("start notepad")
    elif "calculator" in name or "calc" in name:
        os.system("start calc")
    else:
        print(f"[Info] Unknown app: {name}")

def scroll_up():
    pg.scroll(500)

def scroll_down():
    pg.scroll(-500)

def scroll_top():
    pg.hotkey('ctrl', 'home')

def scroll_bottom():
    pg.hotkey('ctrl', 'end')

# ------- COMMANDS map -------
COMMANDS = [
    (re.compile(r"\b(maximize|full\s*screen)\b"), maximize_window),
    (re.compile(r"\b(minimi[sz]e|minimize)\b"), minimize_window),
    (re.compile(r"\b(close|shut\s*(the)?\s*window)\b"), close_window),
    (re.compile(r"\b(switch|next)\s*(window|app)?\b"), switch_window),
    (re.compile(r"\b(snap|dock)\s*left\b"), snap_left),
    (re.compile(r"\b(snap|dock)\s*right\b"), snap_right),

    (re.compile(r"\b(volume)\s*(up|increase)\b"), volume_up),
    (re.compile(r"\b(volume)\s*(down|decrease)\b"), volume_down),
    (re.compile(r"\b(mute|unmute)\b"), volume_mute),

    (re.compile(r"\b(brightness)\s*(up|increase|higher)\b"), brightness_up),
    (re.compile(r"\b(brightness)\s*(down|decrease|lower)\b"), brightness_down),

    (re.compile(r"\b(screenshot|screen\s*shot|take\s*a\s*shot)\b"), take_screenshot),

    (re.compile(r"\b(scroll\s*up|page\s*up)\b"), scroll_up),
    (re.compile(r"\b(scroll\s*down|page\s*down)\b"), scroll_down),
    (re.compile(r"\b(scroll\s*top|go\s*top|to\s*top)\b"), scroll_top),
    (re.compile(r"\b(scroll\s*bottom|go\s*bottom|to\s*bottom)\b"), scroll_bottom),

    (re.compile(r"\bopen\s+(.+)$"), open_app),
]

def handle_command(text):
    lower = text.lower().strip()
    for w in WAKE_WORDS:
        if lower.startswith(w):
            lower = lower[len(w):].strip(",. :-")
            break
    if not lower:
        return False

    for pattern, func in COMMANDS:
        m = pattern.search(lower)
        if m:
            if func is open_app:
                func(m.group(1))
            else:
                func()
            return True
    print(f"[Info] No match for: '{lower}'")
    return False

    #MAIN FILE 
    import tkinter as tk
from tkinter import scrolledtext
from PIL import Image, ImageTk  # Pillow for images
import threading
import va
import actions


class VoiceAssistantGUI:
    def __init__(self, root):
        self.root = root
        self.root.title("🌈 AI Voice Assistant")
        self.root.geometry("650x600")

        # --- Background Image ---
        self.bg_image = Image.open("AI-sound-waves.jpg")  # your background image
        self.bg_image = self.bg_image.resize((650, 600), Image.Resampling.LANCZOS)
        self.bg_photo = ImageTk.PhotoImage(self.bg_image)

        self.bg_canvas = tk.Canvas(self.root, width=650, height=600, highlightthickness=0)
        self.bg_canvas.pack(fill="both", expand=True)
        self.bg_canvas.create_image(0, 0, image=self.bg_photo, anchor="nw")

        # --- Avatar Image ---
        self.avatar_img_idle = ImageTk.PhotoImage(Image.open("pngtree-a-2d-pixel-art-illustration-depicting-menacing-futuristic-robot-in-an-png-image_16264958.png").resize((120, 120)))
        self.avatar_img_listen = ImageTk.PhotoImage(Image.open("pngtree-robot-companion-listening-to-music-png-image_14695318.png").resize((120, 120)))

        self.avatar_label = tk.Label(self.bg_canvas, image=self.avatar_img_idle, bg="#0f172a")
        self.avatar_label.place(relx=0.5, y=20, anchor="n")

        # --- Status Label ---
        self.status_label = tk.Label(
            self.bg_canvas,
            text="🤖 Ready",
            font=("Arial Rounded MT Bold", 16, "bold"),
            bg="#2563eb",
            fg="white",
            pady=10
        )
        self.status_label.place(relx=0.5, y=160, anchor="n")

        # --- Scrolled Text Output ---
        self.output_text = scrolledtext.ScrolledText(
            self.bg_canvas,
            wrap=tk.WORD,
            font=("Consolas", 11),
            bg="#1e293b",
            fg="#e2e8f0",
            insertbackground="white",
            relief="flat",
            borderwidth=10
        )
        self.output_text.place(relx=0.5, rely=0.35, relwidth=0.9, relheight=0.5, anchor="n")
        self.output_text.insert(tk.END, "✨ AI Assistant Initialized...\n")
        self.output_text.configure(state="disabled")

        # --- Buttons Frame ---
        button_frame = tk.Frame(self.bg_canvas, bg="#0f172a")
        button_frame.place(relx=0.5, rely=0.9, anchor="n")

        # Buttons with images
        mic_icon = ImageTk.PhotoImage(Image.open("images.png").resize((30, 30)))
        stop_icon = ImageTk.PhotoImage(Image.open("images (1).png").resize((30, 30)))
        exit_icon = ImageTk.PhotoImage(Image.open("1828490.png").resize((30, 30)))

        self.listen_button = tk.Button(
            button_frame, image=mic_icon, text=" Speak", compound="left",
            command=self.start_listening, font=("Arial Rounded MT Bold", 12),
            bg="#22c55e", fg="white", relief="flat", padx=15, pady=5, cursor="hand2"
        )
        self.listen_button.image = mic_icon
        self.listen_button.pack(side="left", padx=10)

        self.stop_button = tk.Button(
            button_frame, image=stop_icon, text=" Stop", compound="left",
            command=self.stop_listening, font=("Arial Rounded MT Bold", 12),
            bg="#ef4444", fg="white", relief="flat", padx=15, pady=5, cursor="hand2"
        )
        self.stop_button.image = stop_icon
        self.stop_button.pack(side="left", padx=10)

        self.exit_button = tk.Button(
            button_frame, image=exit_icon, text=" Exit", compound="left",
            command=self.root.quit, font=("Arial Rounded MT Bold", 12),
            bg="#facc15", fg="white", relief="flat", padx=15, pady=5, cursor="hand2"
        )
        self.exit_button.image = exit_icon
        self.exit_button.pack(side="left", padx=10)

        # Listening flag
        self.listening = False

    # --- Listening Loop ---
    def start_listening(self):
        if not self.listening:
            self.listening = True
            self.status_label.config(text="🎧 Listening...", bg="#9333ea")
            self.avatar_label.config(image=self.avatar_img_listen)
            threading.Thread(target=self.listen_loop, daemon=True).start()

    def stop_listening(self):
        self.listening = False
        self.status_label.config(text="🤖 Ready", bg="#2563eb")
        self.avatar_label.config(image=self.avatar_img_idle)
        self.append_output("[System] Listening stopped by user.")

    def listen_loop(self):
        while self.listening:
            actions.say_ready()
            text = va.recognize_speech()
            if not text:
                continue

            if any(word in text.lower() for word in ("exit", "quit", "stop")):
                self.append_output("[System] Exiting assistant...")
                self.listening = False
                break

            detected_wake = actions.contains_wake(text)
            if detected_wake:
                self.append_output(f"[Wake Word] 🌟 {detected_wake}")
                handled = actions.handle_command(text)
                if handled:
                    self.append_output(f"[Action] ✅ Executed: {text}")
                else:
                    self.append_output(f"[Action] ❌ Not recognized: {text}")
            else:
                self.append_output(f"[Info] Wake word not detected: {text}")

        self.status_label.config(text="🤖 Ready", bg="#2563eb")
        self.avatar_label.config(image=self.avatar_img_idle)

    # --- Output Appender ---
    def append_output(self, message):
        self.output_text.configure(state="normal")
        self.output_text.insert(tk.END, message + "\n")
        self.output_text.see(tk.END)
        self.output_text.configure(state="disabled")


if __name__ == "__main__":
    root = tk.Tk()
    app = VoiceAssistantGUI(root)
    root.mainloop()

    //
    import time
import speech_recognition as sr
import actions  # Updated actions.py

def recognize_speech():
    recognizer = sr.Recognizer()

    with sr.Microphone() as source:
        print("Listening... Please speak your command.")
        recognizer.adjust_for_ambient_noise(source)
        audio = recognizer.listen(source)

    try:
        text = recognizer.recognize_google(audio)
        print(f"You said: {text}")
        return text
    except sr.UnknownValueError:
        print("Sorry, I could not understand the audio.")
    except sr.RequestError as e:
        print(f"Could not request results from Google; {e}")
    return ""

def main():
    print("Voice Assistant is ready. Say your command (with wake words).")

    while True:
        actions.say_ready()
        spoken_text = recognize_speech()

        if not spoken_text:
            time.sleep(1)
            continue

        if spoken_text.lower() in ("exit", "quit", "stop"):
            print("Exiting voice assistant.")
            break

        detected_wake = actions.contains_wake(spoken_text)
        if detected_wake:
            print(f"[Info] Wake word detected as: '{detected_wake}'")
            handled = actions.handle_command(spoken_text)
            if handled:
                print("[Action] Command executed successfully.\n")
            else:
                print("[Action] Command not recognized.\n")
        else:
            print("[Info] Wake word not detected.\n")

if __name__ == "_main_":
    main()






