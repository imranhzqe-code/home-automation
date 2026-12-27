import time
import network
from machine import Pin
from umqtt.simple import MQTTClient

# ==========================================
# 1. WIFI AND MQTT CONFIGURATION
# ==========================================

REAL_HARDWARE = True

if REAL_HARDWARE:
    WIFI_SSID = "Meran"
    WIFI_PASS = "12345678910"
    BROKER_IP = "172.20.10.5"
    MQTT_PORT = 1883
    CLIENT_ID = "pravina_real_esp_01"
    ENABLE_SIM_TOPICS = False
else:
    WIFI_SSID = "Wokwi-GUEST"
    WIFI_PASS = ""
    BROKER_IP = "broker.hivemq.com"
    MQTT_PORT = 1883
    CLIENT_ID = "pravina_esp_node_01"
    ENABLE_SIM_TOPICS = True

# ==========================================
# 2. GPIO PIN CONFIGURATION
# ==========================================

PIN_LED1 = 19
PIN_RELAY = 18       # Mini fan relay
PIN_LED3 = 27        # Bedroom LED
PIN_LED4 = 21
PIN_LED5 = 26
PIN_LED6 = 22

PIN_LDR = 25
PIN_PIR = 32
PIN_MANUAL_BTN = 33

# ==========================================
# 3. OUTPUT POLARITY
# ==========================================

ACTIVE_LOW = False
RELAY_ACTIVE_LOW = False

PIR_ACTIVE_HIGH = True
PIR_HOLD_MS = 3000

PUBLISH_STATE = True

# ==========================================
# 4. MQTT TOPICS
# ==========================================

TOPIC_LED1 = b"pravina_group/gate/set"
TOPIC_LED2 = b"pravina_group/minifan/set"
TOPIC_LED3 = b"pravina_group/bedroom/set"
TOPIC_LED4 = b"pravina_group/whitelight/set"
TOPIC_LED5 = b"pravina_group/warmlight/set"
TOPIC_LED6 = b"pravina_group/christmastree/set"
TOPIC_ALL = b"pravina_group/all/set"

STATE_TOPICS = {
    1: b"pravina_group/gate/state",
    2: b"pravina_group/minifan/state",
    3: b"pravina_group/bedroom/state",
    4: b"pravina_group/whitelight/state",
    5: b"pravina_group/warmlight/state",
    6: b"pravina_group/christmastree/state",
}

TOPIC_SIM_LDR = b"pravina_group/sim/ldr"
TOPIC_SIM_PIR = b"pravina_group/sim/pir"

# ==========================================
# 5. GPIO INITIALISATION
# ==========================================

# Initialise relay to OFF before starting the main program.
# Active LOW relay: HIGH means OFF.
relay = Pin(PIN_RELAY, Pin.OUT, value=1)

led1 = Pin(PIN_LED1, Pin.OUT)
led3 = Pin(PIN_LED3, Pin.OUT)
led4 = Pin(PIN_LED4, Pin.OUT)
led5 = Pin(PIN_LED5, Pin.OUT)
led6 = Pin(PIN_LED6, Pin.OUT)

led_pins = {
    1: led1,
    2: relay,
    3: led3,
    4: led4,
    5: led5,
    6: led6,
}

led_states = {
    1: False,
    2: False,
    3: False,
    4: False,
    5: False,
    6: False,
}

led_modes = {
    1: "AUTO",
    2: "AUTO",
    3: "AUTO",
    4: "MANUAL",
    5: "MANUAL",
    6: "MANUAL",
}

# ==========================================
# 6. SENSOR INITIALISATION
# ==========================================

try:
    ldr_sensor = Pin(PIN_LDR, Pin.IN, Pin.PULL_DOWN)
    pir_sensor = Pin(PIN_PIR, Pin.IN, Pin.PULL_DOWN)
except ValueError:
    ldr_sensor = Pin(PIN_LDR, Pin.IN)
    pir_sensor = Pin(PIN_PIR, Pin.IN)

manual_btn = Pin(PIN_MANUAL_BTN, Pin.IN, Pin.PULL_UP)

# ==========================================
# 7. OUTPUT CONTROL
# ==========================================

def write_output(num, state_on):

    pin_obj = led_pins[num]

    # Special control for relay
    if num == 2:
        if RELAY_ACTIVE_LOW:
            pin_obj.value(0 if state_on else 1)
        else:
            pin_obj.value(1 if state_on else 0)

    # Normal LED control
    else:
        if ACTIVE_LOW:
            pin_obj.value(0 if state_on else 1)
        else:
            pin_obj.value(1 if state_on else 0)


def publish_state(num, state_on):
    if not PUBLISH_STATE or mqtt_client is None:
        return

    topic = STATE_TOPICS.get(num)

    if topic:
        try:
            mqtt_client.publish(
                topic,
                b"ON" if state_on else b"OFF",
                retain=True
            )
        except OSError as e:
            print("MQTT publish error:", e)


def set_led_output(num, target_on):

    if led_states[num] != target_on:

        led_states[num] = target_on
        write_output(num, target_on)

        publish_state(num, target_on)

        if num == 2:
            print("MINI FAN RELAY:", "ON" if target_on else "OFF")
        else:
            print("Output", num, ":", "ON" if target_on else "OFF")


def set_manual_state(num, target_on):
    led_modes[num] = "MANUAL"
    set_led_output(num, target_on)


# ==========================================
# 8. SENSOR LOGIC
# ==========================================

def read_pir_active():
    raw = pir_sensor.value()
    return (raw == 1) if PIR_ACTIVE_HIGH else (raw == 0)


def parse_bool_payload(cmd):
    return cmd in (
        "1", "ON", "TRUE", "DARK",
        "MOTION", "PIR", "HIGH"
    )


ldr_val = ldr_sensor.value()
pir_active = read_pir_active()

pir_last_seen_ms = (
    time.ticks_ms() if pir_active else None
)

last_motion_reason = None
mqtt_client = None


def set_pir_state(active, now_ms=None):

    global pir_active, pir_last_seen_ms

    pir_active = active

    if active:
        pir_last_seen_ms = (
            now_ms if now_ms is not None else time.ticks_ms()
        )


# ==========================================
# 9. MQTT COMMAND HANDLING
# ==========================================

def apply_command(num, cmd):

    if cmd == "AUTO":

        if num in (4, 5, 6):
            print("Output", num, "is manual-only")
        else:
            led_modes[num] = "AUTO"
            print("Output", num, "set to AUTO")

    elif cmd == "ON":

        set_manual_state(num, True)
        print("Output", num, "MANUAL ON")

    elif cmd == "OFF":

        set_manual_state(num, False)
        print("Output", num, "MANUAL OFF")


def sub_cb(topic, msg):

    global ldr_val

    cmd = msg.decode().strip().upper()

    print("Topic:", topic, "| Payload:", cmd)

    topic_map = {
        TOPIC_LED1: 1,
        TOPIC_LED2: 2,
        TOPIC_LED3: 3,
        TOPIC_LED4: 4,
        TOPIC_LED5: 5,
        TOPIC_LED6: 6,
    }

    if topic in topic_map:
        apply_command(topic_map[topic], cmd)

    elif topic == TOPIC_ALL:

        for num in range(1, 7):
            apply_command(num, cmd)

    elif ENABLE_SIM_TOPICS and topic == TOPIC_SIM_LDR:

        ldr_val = 1 if parse_bool_payload(cmd) else 0

    elif ENABLE_SIM_TOPICS and topic == TOPIC_SIM_PIR:

        set_pir_state(parse_bool_payload(cmd))


# ==========================================
# 10. WIFI CONNECTION
# ==========================================

def connect_wifi():

    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)

    if not wlan.isconnected():

        print("Connecting Wi-Fi:", WIFI_SSID)

        wlan.connect(WIFI_SSID, WIFI_PASS)

        while not wlan.isconnected():
            time.sleep(0.5)

    print("Wi-Fi connected!")
    print("ESP32 IP:", wlan.ifconfig()[0])


# ==========================================
# 11. MQTT CONNECTION
# ==========================================

def connect_mqtt():

    topics = [
        TOPIC_LED1,
        TOPIC_LED2,
        TOPIC_LED3,
        TOPIC_LED4,
        TOPIC_LED5,
        TOPIC_LED6,
        TOPIC_ALL,
    ]

    if ENABLE_SIM_TOPICS:
        topics.extend([TOPIC_SIM_LDR, TOPIC_SIM_PIR])

    while True:

        try:

            print("Connecting MQTT:", BROKER_IP)

            client = MQTTClient(
                CLIENT_ID,
                BROKER_IP,
                port=MQTT_PORT,
                keepalive=60
            )

            client.set_callback(sub_cb)
            client.connect()

            for topic in topics:
                client.subscribe(topic)

            print("MQTT connected and subscribed!")

            return client

        except OSError as e:

            print("MQTT connection failed:", e)
            time.sleep(2)


# ==========================================
# 12. START SYSTEM
# ==========================================

# Set all outputs OFF before starting.
for num in range(1, 7):
    led_states[num] = False
    write_output(num, False)

connect_wifi()
mqtt_client = connect_mqtt()

for num in range(1, 7):
    publish_state(num, False)

last_btn = manual_btn.value()
last_press_ms = 0

last_ldr_pin = ldr_sensor.value()
last_pir_raw = pir_sensor.value()

print("==============================")
print("RASPBERRY PI HOME AUTOMATION")
print("==============================")
print("System is running!")
print("Relay initially OFF")
print("Waiting for PIR motion...")

# ==========================================
# 13. MAIN PROGRAM LOOP
# ==========================================

while True:

    try:
        mqtt_client.check_msg()

    except OSError as e:

        print("MQTT error:", e)

        # Force fan relay OFF during reconnection.
        if led_modes[2] == "AUTO":
            set_led_output(2, False)

        time.sleep(1)
        mqtt_client = connect_mqtt()

    now_ms = time.ticks_ms()

    # --------------------------------------
    # A. PHYSICAL MANUAL BUTTON
    # --------------------------------------

    curr_btn = manual_btn.value()

    if (
        last_btn == 1
        and curr_btn == 0
        and time.ticks_diff(now_ms, last_press_ms) > 200
    ):

        last_press_ms = now_ms

        next_state = not any(led_states.values())

        for num in range(1, 7):
            set_manual_state(num, next_state)

        print("Physical button -> ALL MANUAL", next_state)

    last_btn = curr_btn

    # --------------------------------------
    # B. READ PHYSICAL SENSORS
    # --------------------------------------

    curr_ldr_pin = ldr_sensor.value()
    curr_pir_raw = pir_sensor.value()

    if curr_ldr_pin != last_ldr_pin:

        ldr_val = curr_ldr_pin
        last_ldr_pin = curr_ldr_pin

        print("LDR changed:", ldr_val)

    if curr_pir_raw != last_pir_raw:

        last_pir_raw = curr_pir_raw

        active_now = (
            curr_pir_raw == 1
            if PIR_ACTIVE_HIGH
            else curr_pir_raw == 0
        )

        set_pir_state(active_now, now_ms)

        print("PIR motion:", pir_active)

    # --------------------------------------
    # C. LDR AUTOMATIC CONTROL
    # --------------------------------------

    if led_modes[1] == "AUTO":

        set_led_output(1, ldr_val == 1)

    # --------------------------------------
    # D. PIR MOTION HOLD
    # --------------------------------------

    pir_hold_active = (
        pir_last_seen_ms is not None
        and PIR_HOLD_MS > 0
        and time.ticks_diff(
            now_ms, pir_last_seen_ms
        ) <= PIR_HOLD_MS
    )

    motion_on = pir_active or pir_hold_active

    # --------------------------------------
    # E. PIR CONTROLS BOTH LED AND FAN
    # --------------------------------------

    if led_modes[2] == "AUTO":

        # Relay only ON when motion is detected
        set_led_output(2, motion_on)

    if led_modes[3] == "AUTO":

        # Bedroom LED follows PIR
        set_led_output(3, motion_on)

    time.sleep(0.05)

