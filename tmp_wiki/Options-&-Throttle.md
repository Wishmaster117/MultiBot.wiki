# Options & Throttle

Open **Interface → AddOns → MultiBot** to configure:

## Timers (seconds)
- **Stats** – default 45
- **Talent** – default 3
- **Invite** – default 5
- **Sort** – default 1

Click **Reset to defaults** on the panel to restore the above.

## Throttle
The addon wraps all chat/whisper commands through a **token‑bucket**:
- **Rate** – tokens per second (default 5)
- **Burst** – maximum tokens available at once (default 8)

Raising these values sends commands faster, but may risk server flood protection. Keep reasonable values.
