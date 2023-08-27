I like coding with NiceGUI. An open source framework to write graphical user interfaces which show in the browser. It is suitable for a wide range of projects including short scripts, dashboards, robotics projects, IoT solutions, smart home automation, and machine learning:

```py
from nicegui import ui
ui.button('Click me', on_click=lambda: ui.notify(‘clicked’))
ui.run()
```

NiceGUI uses Vue/Quasar for the frontend and generates HTML/JS/CSS via templates on the fly. The backend is build on top FastAPI and uses socket.io to sync the frontend. Unlike Streamlit the framework took much care to allow easy integration with any other Python libraries. Features are common elements like (buttons, switches, sliders, inputs, ...), notifications, dialogs and menus, keyboard input, on-screen joystick, navigation bars, tabs, panels, grouping with rows, columns and cards (`with ui.row():`), HTML and Markdown elements, flex layout by default, charts, diagrams and tables, progress bars, built-in timer for data refresh, customizable color themes, CSS and classes, modern look with material design, Tailwind support, live-cycle events, implicit reload on code change (thanks to uvicorn), straight-forward data binding, execute javascript from Python (`app.run_javascript`), generic Vue to Python bridge, dynamic GUI through Quasar, content is served with FastAPI, Python 3.8+.
