from ursina import *
from ursina.prefabs.first_person_controller import FirstPersonController
import random
import json
from pathlib import Path

app = Ursina()

# ==================== CONFIG RETRO PS1 ====================
window.title = "RETRO CAR SIMULATOR"
window.borderless = False
window.fullscreen = False
window.exit_button.visible = False
window.color = color.rgb(10, 10, 10)

Text.default_font = "PressStart2P-Regular.ttf"

# ==================== CARRO ====================
class Car(Entity):
    def __init__(self):
        super().__init__()
        self.model = 'cube'
        self.scale = (2, 0.8, 4.5)
        self.color = color.yellow
        self.position = (0, 1, 0)
        
        self.cabin = Entity(parent=self, model='cube', scale=(1.3, 0.9, 2.2), 
                           position=(0, 0.85, 0.4), color=color.red)
        
        self.neon = Entity(parent=self, model='cube', scale=(1.8, 0.1, 4), 
                          position=(0, 0.1, 0), color=color.cyan, visible=False)
        
        self.wheels = []
        for pos in [(1.1, 0.4, 1.5), (-1.1, 0.4, 1.5), (1.1, 0.4, -1.5), (-1.1, 0.4, -1.5)]:
            wheel = Entity(parent=self, model='cylinder', scale=(0.6, 0.6, 0.3),
                          position=pos, rotation=(90,0,0), color=color.black)
            self.wheels.append(wheel)

car = Car()

# ==================== TERRENO ====================
ground = Entity(model='plane', scale=200, texture='grass', texture_scale=(8,8),
                collider='box', color=color.dark_gray)

# ==================== CAMERA ====================
camera.position = (0, 18, -30)
camera.look_at(car)

# ==================== HUD ====================
speed_text = Text(text="SPEED: 000", position=(-0.82, 0.42), scale=2.2, color=color.lime)
mission_text = Text(text="MISSION: REACH THE GARAGE", position=(-0.45, 0.35), scale=1.4, color=color.red)

# ==================== MINIMAP ====================
minimap = Entity(parent=camera.ui, model='quad', scale=0.22, position=(0.78, 0.35), 
                color=color.black)
minimap_border = Entity(parent=camera.ui, model='quad', scale=0.24, position=(0.78, 0.35), 
                       color=color.yellow, z=-0.01)
car_dot = Entity(parent=camera.ui, model='circle', scale=0.015, color=color.red, z=-0.02)

def update_minimap():
    car_dot.x = clamp(car.x / 50 + 0.78, 0.68, 0.88)
    car_dot.y = clamp(car.z / 50 + 0.35, 0.25, 0.45)

# ==================== GARAGE MENU ====================
garage_menu = WindowPanel(
    title='   GARAGE   ',
    content=[],
    popup=False,
    enabled=False,
    scale=(1.1, 0.85),
    position=(0, 0.1),
    color=color.rgb(26, 26, 26)
)

current_tab = 0
tab_buttons = []

def show_tab(tab):
    global current_tab
    current_tab = tab
    for i, btn in enumerate(tab_buttons):
        btn.color = color.yellow if i == tab else color.gray

# Tabs Content
def create_engine_tab():
    return [
        Text("ENGINE TUNING", scale=1.8, color=color.yellow),
        Slider(min_value=100, max_value=500, default=280, step=10, text="Power", dynamic=True),
        Slider(min_value=0, max_value=100, default=45, step=5, text="Turbo", dynamic=True),
        Button(text="APPLY TUNE", color=color.red, scale=(0.4, 0.08))
    ]

def create_aesthetics_tab():
    colors = [color.yellow, color.red, color.blue, color.lime, color.magenta, color.cyan, color.white]
    
    def change_color(c): car.color = c
    def toggle_neon(): 
        car.neon.visible = not car.neon.visible
    def change_wheel(c):
        for w in car.wheels: w.color = c
    
    content = [Text("PAINT JOB", scale=1.8, color=color.yellow)]
    for c in colors:
        b = Button(scale=0.08, color=c)
        b.on_click = lambda col=c: change_color(col)
        content.append(b)
    
    content.extend([
        Text("NEON UNDERGLOW", scale=1.2),
        Button(text="TOGGLE NEON", color=color.cyan, on_click=toggle_neon, scale=(0.4,0.08)),
        Text("WHEEL COLOR", scale=1.2)
    ])
    for c in [color.black, color.white, color.red, color.gold]:
        b = Button(scale=0.08, color=c)
        b.on_click = lambda col=c: change_wheel(col)
        content.append(b)
    return content

def create_save_load_tab():
    save_file = Path("savegame.json")
    def save_game():
        data = {"car_color": str(car.color), "neon": car.neon.visible}
        save_file.write_text(json.dumps(data, indent=2))
        print("Game Saved!")
    
    def load_game():
        if save_file.exists():
            print("Game Loaded!")
    
    return [
        Text("SAVE & LOAD", scale=1.8, color=color.yellow),
        Button(text="SAVE PROGRESS", color=color.lime, scale=(0.5,0.1), on_click=save_game),
        Button(text="LOAD PROGRESS", color=color.orange, scale=(0.5,0.1), on_click=load_game),
        Button(text="RESET CAR", color=color.red, scale=(0.5,0.1), on_click=lambda: setattr(car, 'position', (0,1,0)))
    ]

tabs_content = [create_engine_tab(), create_aesthetics_tab(), create_save_load_tab()]

# Tab Buttons
tab_names = ["ENGINE", "AESTHETICS", "SAVE/LOAD"]
for i, name in enumerate(tab_names):
    btn = Button(text=name, scale=(0.25, 0.08), position=(-0.4 + i*0.28, 0.38), 
                color=color.gray, parent=garage_menu)
    btn.on_click = lambda t=i: (show_tab(t), garage_menu.content.clear(), garage_menu.content.extend(tabs_content[t]))
    tab_buttons.append(btn)

show_tab(0)
garage_menu.content.extend(tabs_content[0])

# ==================== BUTTONS ====================
def open_garage():
    garage_menu.enabled = True

garage_btn = Button(
    text="GARAGE",
    parent=camera.ui,
    position=(0.75, -0.42),
    scale=(0.18, 0.09),
    color=color.yellow,
    text_color=color.black,
    on_click=open_garage
)

# ==================== UPDATE ====================
def update():
    speed = 0
    if held_keys['w']: 
        car.z += 25 * time.dt
        speed = 120
    if held_keys['s']: 
        car.z -= 18 * time.dt
        speed = 60
    if held_keys['a']: car.x -= 20 * time.dt
    if held_keys['d']: car.x += 20 * time.dt
    
    speed_text.text = f"SPEED: {int(speed):03d}"
    
    for wheel in car.wheels:
        wheel.rotation_x += speed * 10 * time.dt
    
    update_minimap()

def input(key):
    if key == 'g' or key == 'escape':
        garage_menu.enabled = not garage_menu.enabled

app.run()
