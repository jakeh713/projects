# Traffic Light lab

import RPi.GPIO as GPIO
import sys
import time


use_polling = False
button_pressed = False
button_pin = 4


main_light_pins = [24, 23, 18]
main_light = None

ped_light_pins = [7, 8, 25]
ped_light = None

last_press_time = 0
press_cooldown = 36

seven_segment_pins =[20, 21, 19, 13, 6, 16, 12, 26]

segment_dict = {
    0:[True, True, True, True, True, True, False, False],
    1:[False, True, True, False, False, False, False, False],
    2:[True, True, False, True, True, False, True, False],
    3:[True, True, True, True, False, False, True, False],
    4:[False, True, True, False, False, True, True, False],
    5:[True, False, True, True, False, True, True, False],
    6:[True, False, True, True, True, True, True, True],
    7:[True, True, True, False, False, False, False, False],
    8:[True, True, True, True, True, True, True, False],
    9:[True, True, True, True, False, True, True, True]
}

class Traffic_Light:

    def __init__(self, pin_list):
        self.red_pin = pin_list[0]
        self.green_pin = pin_list[1]
        self.blue_pin = pin_list[2]
        self.curr_display_color = None

        GPIO.setup(self.green_pin, GPIO.OUT)
        GPIO.setup(self.blue_pin, GPIO.OUT)
        GPIO.setup(self.red_pin, GPIO.OUT)

        GPIO.output(self.green_pin, GPIO.LOW)
        GPIO.output(self.blue_pin, GPIO.LOW)
        GPIO.output(self.red_pin, GPIO.LOW)

        self.curr_display_color = None
    
    def set_off(self):
        if self.curr_display_color:
            GPIO.output(self.curr_display_color, GPIO.LOW)

        self.curr_display_color = None
    
    def set_color(self, color):
        if color == "green":
            if self.curr_display_color:
                GPIO.output(self.curr_display_color, GPIO.LOW)

            self.curr_display_color = self.green_pin

            GPIO.output(self.green_pin, GPIO.HIGH)

        elif color == "blue":

            if self.curr_display_color:
                GPIO.output(self.curr_display_color, GPIO.LOW)

            self.curr_display_color = self.blue_pin

            GPIO.output(self.blue_pin, GPIO.HIGH)

        elif color == "red":
            if self.curr_display_color:
                GPIO.output(self.curr_display_color, GPIO.LOW)

            self.curr_display_color = self.red_pin

            GPIO.output(self.red_pin, GPIO.HIGH)
        

    def toggle_color(self, color):

        toggle_pin = None
        if color == "green":
            toggle_pin = self.green_pin
        elif color == "blue":
            toggle_pin = self.blue_pin
        elif color == "red":
            toggle_pin = self.red_pin
        
        if(self.curr_display_color != toggle_pin):
            self.set_color(color)
        else:
            self.set_off()

    
    def caution_blink(self):
        GPIO.output(self.curr_display_color, GPIO.LOW)

        self.curr_display_color = self.blue_pin

        for i in range(4):
            GPIO.output(self.blue_pin, GPIO.HIGH)
            time.sleep(1)
            GPIO.output(self.blue_pin, GPIO.LOW)
            time.sleep(1)

        self.curr_display_color = None


def setup_pins():
    GPIO.setup(button_pin, GPIO.IN, pull_up_down=GPIO.PUD_UP)

    global main_light
    global ped_light

    main_light = Traffic_Light(main_light_pins)
    ped_light = Traffic_Light(ped_light_pins)

    main_light.set_color("green")
    ped_light.set_color("red")

    for pin in seven_segment_pins:
        GPIO.setup(pin, GPIO.OUT)

def setup():
    GPIO.setmode(GPIO.BCM)
    setup_pins()

    if not use_polling:
        GPIO.add_event_detect(button_pin, GPIO.FALLING, callback=button_pressed_callback, bouncetime=100)

def signal_handler(sig, frame):
    GPIO.cleanup()
    sys.exit(0)

def check_pressed():
    print("Button Pressed")
    curr_time = time.time()
    global last_press_time
    global button_pressed
    if(curr_time - last_press_time > press_cooldown):
        last_press_time = curr_time
        print("Button Pressed")
        button_pressed = True
    else:
        print(f"Invalid Press {curr_time - last_press_time} < {press_cooldown}")

def button_pressed_callback(channel):
    check_pressed()


def display_num(num):
    print(f"Display {num}")
    count = 0
    for pin in segment_dict[num]:
        if pin:
            GPIO.output(seven_segment_pins[count], GPIO.HIGH)
        else:
            GPIO.output(seven_segment_pins[count], GPIO.LOW)
        count += 1

def countdown():
    print("Countdown")
    global ped_light
    global main_light


    for i in (range(10)[::-1]):
        display_num(i)

        if i == 0:
            print("Disabling Pedestrian Light")

            ped_light.set_color("red")
            main_light.set_color("green")
        elif i <= 4:
            ped_light.toggle_color("blue")

        time.sleep(1)

    for pin in range(8):
        GPIO.output(seven_segment_pins[pin], GPIO.LOW)

def cycle_ped():
    # Blink main light 3 times
    print("Cycling Pedestrian Light")
    main_light.caution_blink()

    print("Enabling Pedestrian Light")
    main_light.set_color("red")
    ped_light.set_color("green")
    countdown()

def light_cycle():
    while(True):
        global button_pressed
        if button_pressed:
            cycle_ped()
            button_pressed = False
        elif use_polling:
            while(not button_pressed):
                GPIO.wait_for_edge(button_pin, GPIO.FALLING)
                check_pressed()
                
                

setup()
print("Setup completed")
print("Entering light_cycle")
light_cycle()