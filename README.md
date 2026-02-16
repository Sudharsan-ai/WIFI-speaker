# WIFI-speaker

### server program v1
```
import sounddevice as sd # type: ignore
import socket
import struct
import numpy as np # type: ignore
import threading
import sys
import time

# --- CONFIG ---
TCP_IP = '0.0.0.0'
TCP_PORT = 5000
SAMPLE_RATE = 48000
CHUNK_SIZE = 1024
POSSIBLE_INDEXES = [8, 19, 17, 18, 16]

clients = []
clients_lock = threading.Lock()

running = True
device_connected = False
connected_device_name = None


# ==============================
# STATUS DISPLAY
# ==============================
def print_status():
    print("\n==============================")
    print(f"🎧 Audio Device: {'Connected' if device_connected else 'Disconnected'}")
    if connected_device_name:
        print(f"   Device Name: {connected_device_name}")
    print(f"📱 Phones Connected: {len(clients)}")
    print("==============================\n")


# ==============================
# AUDIO CALLBACK
# ==============================
def audio_callback(indata, frames, time_info, status):
    global clients, device_connected

    if status:
        print("⚠ Audio Status:", status)

    try:
        stereo_data = indata[:, :2].copy() if indata.shape[1] > 2 else indata
        pcm_data = (stereo_data * 32767).astype(np.int16).tobytes()

        header = struct.pack('<I', len(pcm_data))
        payload = header + pcm_data

        with clients_lock:
            dead = []
            for c in clients:
                try:
                    c.sendall(payload)
                except:
                    dead.append(c)

            for d in dead:
                clients.remove(d)
                d.close()
                print("📱 Phone Disconnected")
                print_status()

    except Exception as e:
        print("❌ Audio device error:", e)
        device_connected = False
        print_status()


# ==============================
# SHUTDOWN
# ==============================
def shutdown(stream, server_socket):
    global running
    print("\nShutting down server...")

    running = False

    if stream:
        stream.stop()
        stream.close()

    with clients_lock:
        for c in clients:
            try:
                c.close()
            except:
                pass
        clients.clear()

    if server_socket:
        server_socket.close()

    print("Server stopped.")
    sys.exit(0)


# ==============================
# SERVER
# ==============================
def start_server():
    global device_connected, connected_device_name

    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server_socket.bind((TCP_IP, TCP_PORT))
    server_socket.listen(10)
    server_socket.settimeout(1.0)

    # -------- AUTO DETECT DEVICE --------
    working_idx = None
    actual_channels = 2

    for idx in POSSIBLE_INDEXES:
        try:
            info = sd.query_devices(idx)
            actual_channels = int(
                info['max_input_channels']
                if info['max_input_channels'] > 0
                else info['max_output_channels']
            )

            test_stream = sd.InputStream(
                device=idx,
                channels=actual_channels,
                samplerate=SAMPLE_RATE
            )
            test_stream.start()
            test_stream.stop()

            working_idx = idx
            connected_device_name = info['name']
            device_connected = True
            break

        except:
            continue

    if working_idx is None:
        print("❌ No working audio device found.")
        print_status()
        return

    stream = sd.InputStream(
        device=working_idx,
        channels=actual_channels,
        samplerate=SAMPLE_RATE,
        callback=audio_callback,
        blocksize=CHUNK_SIZE,
        latency='low'
    )

    stream.start()

    print("🚀 Server Started")
    print_status()

    try:
        while running:
            try:
                conn, addr = server_socket.accept()
                conn.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)

                with clients_lock:
                    clients.append(conn)

                print(f"📱 Phone Connected: {addr}")
                print_status()

            except socket.timeout:
                continue

    except KeyboardInterrupt:
        shutdown(stream, server_socket)

    finally:
        shutdown(stream, server_socket)


if __name__ == "__main__":
    start_server()

```

### server program v2

```
import sounddevice as sd  # type: ignore
import socket
import struct
import numpy as np  # type: ignore
import threading
import sys
import time
import tkinter as tk
from tkinter import messagebox

# ==============================
# CONFIG (UNCHANGED)
# ==============================
TCP_IP = '0.0.0.0'
TCP_PORT = 5000
SAMPLE_RATE = 48000
CHUNK_SIZE = 1024
POSSIBLE_INDEXES = [8, 19, 17, 18, 16]

clients = []
clients_lock = threading.Lock()

running = False
device_connected = False
connected_device_name = None

stream = None
server_socket = None


# ==============================
# GUI UPDATE FUNCTION
# ==============================
def update_gui():
    device_status_label.config(
        text=f"Audio Device: {'Connected' if device_connected else 'Disconnected'}"
    )

    device_name_label.config(
        text=f"Device: {connected_device_name if connected_device_name else 'None'}"
    )

    phones_label.config(text=f"Phones Connected: {len(clients)}")

    root.after(1000, update_gui)


# ==============================
# AUDIO CALLBACK (UNCHANGED)
# ==============================
def audio_callback(indata, frames, time_info, status):
    global clients, device_connected

    try:
        stereo_data = indata[:, :2].copy() if indata.shape[1] > 2 else indata
        pcm_data = (stereo_data * 32767).astype(np.int16).tobytes()

        header = struct.pack('<I', len(pcm_data))
        payload = header + pcm_data

        with clients_lock:
            dead = []
            for c in clients:
                try:
                    c.sendall(payload)
                except:
                    dead.append(c)

            for d in dead:
                clients.remove(d)
                d.close()

    except:
        device_connected = False


# ==============================
# SERVER THREAD
# ==============================
def server_thread():
    global device_connected, connected_device_name
    global stream, server_socket, running

    running = True

    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server_socket.bind((TCP_IP, TCP_PORT))
    server_socket.listen(10)
    server_socket.settimeout(1.0)

    working_idx = None
    actual_channels = 2

    for idx in POSSIBLE_INDEXES:
        try:
            info = sd.query_devices(idx)
            actual_channels = int(
                info['max_input_channels']
                if info['max_input_channels'] > 0
                else info['max_output_channels']
            )

            test_stream = sd.InputStream(
                device=idx,
                channels=actual_channels,
                samplerate=SAMPLE_RATE
            )
            test_stream.start()
            test_stream.stop()

            working_idx = idx
            connected_device_name = info['name']
            device_connected = True
            break
        except:
            continue

    if working_idx is None:
        device_connected = False
        messagebox.showerror("Error", "No working audio device found.")
        return

    stream = sd.InputStream(
        device=working_idx,
        channels=actual_channels,
        samplerate=SAMPLE_RATE,
        callback=audio_callback,
        blocksize=CHUNK_SIZE,
        latency='low'
    )

    stream.start()

    while running:
        try:
            conn, addr = server_socket.accept()
            conn.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)

            with clients_lock:
                clients.append(conn)

        except socket.timeout:
            continue
        except:
            break


# ==============================
# START SERVER
# ==============================
def start_server():
    if not running:
        threading.Thread(target=server_thread, daemon=True).start()


# ==============================
# STOP SERVER
# ==============================
def stop_server():
    global running

    running = False

    try:
        if stream:
            stream.stop()
            stream.close()
    except:
        pass

    try:
        if server_socket:
            server_socket.close()
    except:
        pass

    with clients_lock:
        for c in clients:
            try:
                c.close()
            except:
                pass
        clients.clear()


# ==============================
# GUI SETUP
# ==============================
root = tk.Tk()
root.title("Audio Streaming Server")
root.geometry("400x250")
root.resizable(False, False)

title_label = tk.Label(root, text="🎧 Audio Streaming Server", font=("Arial", 14))
title_label.pack(pady=10)

device_status_label = tk.Label(root, text="Audio Device: Disconnected")
device_status_label.pack()

device_name_label = tk.Label(root, text="Device: None")
device_name_label.pack()

phones_label = tk.Label(root, text="Phones Connected: 0")
phones_label.pack(pady=10)

start_button = tk.Button(root, text="Start Server", width=15, command=start_server)
start_button.pack(pady=5)

stop_button = tk.Button(root, text="Stop Server", width=15, command=stop_server)
stop_button.pack(pady=5)

update_gui()

root.mainloop()

```

### server program v3

```
import sounddevice as sd  # type: ignore
import socket
import struct
import numpy as np  # type: ignore
import threading
import sys
import time
import tkinter as tk
from tkinter import ttk, messagebox

# ==============================
# CONFIG (UNCHANGED CORE)
# ==============================
TCP_IP = '0.0.0.0'
TCP_PORT = 5000
SAMPLE_RATE = 48000
CHUNK_SIZE = 1024

clients = []
clients_lock = threading.Lock()

running = False
device_connected = False
connected_device_name = None

stream = None
server_socket = None
selected_device_index = None
audio_level = 0


# ==============================
# AUDIO CALLBACK (CORE LOGIC KEPT)
# ==============================
def audio_callback(indata, frames, time_info, status):
    global clients, device_connected, audio_level

    try:
        if not running:
            return

        stereo_data = indata[:, :2] if indata.shape[1] > 1 else np.repeat(indata, 2, axis=1)

        # Calculate audio level for meter
        audio_level = int(np.linalg.norm(stereo_data) * 10)

        pcm_data = (stereo_data * 32767).astype(np.int16).tobytes()

        header = struct.pack('<I', len(pcm_data))
        payload = header + pcm_data

        with clients_lock:
            dead = []
            for c in clients:
                try:
                    c.sendall(payload)
                except:
                    dead.append(c)

            for d in dead:
                clients.remove(d)
                d.close()
                log("Phone disconnected")

    except:
        device_connected = False


# ==============================
# SERVER THREAD
# ==============================
def server_thread():
    global device_connected, connected_device_name
    global stream, server_socket, running

    try:
        server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        server_socket.bind((TCP_IP, TCP_PORT))
        server_socket.listen(10)
        server_socket.settimeout(1.0)

        stream = sd.InputStream(
            device=selected_device_index,
            channels=2,
            samplerate=SAMPLE_RATE,
            callback=audio_callback,
            blocksize=CHUNK_SIZE,
            latency='low'
        )

        stream.start()

        device_connected = True
        log("Server started successfully")

        while running:
            try:
                conn, addr = server_socket.accept()
                conn.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)

                with clients_lock:
                    clients.append(conn)

                log(f"Phone connected: {addr}")

            except socket.timeout:
                continue

    except Exception as e:
        log(f"Error: {e}")
        device_connected = False


# ==============================
# START SERVER
# ==============================
def start_server():
    global running

    if running:
        return

    if device_dropdown.current() == -1:
        messagebox.showwarning("Warning", "Select an audio device first.")
        return

    global selected_device_index
    selected_device_index = device_indexes[device_dropdown.current()]

    running = True
    threading.Thread(target=server_thread, daemon=True).start()


# ==============================
# STOP SERVER
# ==============================
def stop_server():
    global running

    running = False

    try:
        if stream:
            stream.stop()
            stream.close()
    except:
        pass

    try:
        if server_socket:
            server_socket.close()
    except:
        pass

    with clients_lock:
        for c in clients:
            try:
                c.close()
            except:
                pass
        clients.clear()

    log("Server stopped")


# ==============================
# LOG FUNCTION
# ==============================
def log(message):
    log_box.insert(tk.END, f"{time.strftime('%H:%M:%S')} - {message}\n")
    log_box.see(tk.END)


# ==============================
# UPDATE GUI LOOP
# ==============================
def update_gui():
    device_label.config(
        text=f"Device: {'Connected' if device_connected else 'Disconnected'}"
    )

    phones_label.config(text=f"Phones: {len(clients)}")

    level_bar["value"] = min(audio_level, 100)

    root.after(100, update_gui)


# ==============================
# DEVICE LIST
# ==============================
def load_devices():
    devices = sd.query_devices()
    input_devices = []

    for idx, device in enumerate(devices):
        if device['max_input_channels'] > 0:
            input_devices.append((idx, device['name']))

    return input_devices


# ==============================
# GUI SETUP
# ==============================
root = tk.Tk()
root.title("Audio Streaming Server PRO")
root.geometry("600x500")
root.configure(bg="#1e1e1e")

style = ttk.Style()
style.theme_use("clam")
style.configure("TProgressbar", troughcolor='#333', background='#00ff88')

title = tk.Label(root, text="🎧 Audio Streaming Server PRO",
                 font=("Arial", 16), bg="#1e1e1e", fg="white")
title.pack(pady=10)

device_label = tk.Label(root, text="Device: Disconnected",
                        bg="#1e1e1e", fg="#00ff88")
device_label.pack()

phones_label = tk.Label(root, text="Phones: 0",
                        bg="#1e1e1e", fg="#00ff88")
phones_label.pack(pady=5)

# Audio Level Meter
level_bar = ttk.Progressbar(root, length=400, maximum=100)
level_bar.pack(pady=10)

# Device Dropdown
device_indexes = []
devices = load_devices()

device_names = []
for idx, name in devices:
    device_indexes.append(idx)
    device_names.append(name)

device_dropdown = ttk.Combobox(root, values=device_names, width=60)
device_dropdown.pack(pady=5)

# Buttons
btn_frame = tk.Frame(root, bg="#1e1e1e")
btn_frame.pack(pady=10)

start_btn = tk.Button(btn_frame, text="Start Server",
                      command=start_server, bg="#00aa55", fg="white", width=15)
start_btn.grid(row=0, column=0, padx=10)

stop_btn = tk.Button(btn_frame, text="Stop Server",
                     command=stop_server, bg="#aa0000", fg="white", width=15)
stop_btn.grid(row=0, column=1, padx=10)

# Log Window
log_box = tk.Text(root, height=10, bg="#111", fg="#00ff88")
log_box.pack(pady=10, fill="both", expand=True)

update_gui()
root.mainloop()

```
### v3 output

<img width="1140" height="823" alt="image" src="https://github.com/user-attachments/assets/a414592e-1157-479e-9c07-0acbbd1dcdd9" />

