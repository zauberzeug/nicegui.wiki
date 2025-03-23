# Community

## Where can I get help?

Check this FAQ, seek inside the [GitHub discussions](https://github.com/zauberzeug/nicegui/discussions), [Reddit](https://www.reddit.com/r/nicegui/), [StackOverflow](https://stackoverflow.com/questions/tagged/nicegui) or connect with other developers on our [Discord server](https://discord.gg/TEpFeAaF4f).
Because NiceGUI is build on [FastAPI](https://fastapi.tiangolo.com/) in the backend and [Vue3](https://vuejs.org/) + [Quasar](https://quasar.dev/) in the frontend, you can also solve a lot of problems/questions by looking into their documentation.

**When starting new questions or discussions,**
please put effort in formulating your post.
Quite a number of people will read and think about your message.
Make it worth their time.

**If you encounter a bug or other issue with NiceGUI,** 
the best way to report it is by opening a new issue on our [GitHub repository](https://github.com/zauberzeug/nicegui).

## Why is it important to provide a minimal reproducible example?

When you're asking for help, it is important to provide a [minimal executable example (MRE)](https://en.wikipedia.org/wiki/Minimal_reproducible_example), if possible. Here is why:

- By providing an MRE, you increase the chances of getting a quick and accurate response to your question. People are more likely to help when they can easily reproduce the problem and test their solutions.

- It also helps you understand your problem better by isolating the issue and removing any unnecessary code. This can lead to a better understanding of the problem and potential solutions.

When creating an MRE, make sure to remove any code that is not directly related to the issue, while keeping the example complete and runnable. This includes imports, functions, and data. Keep the example as simple as possible while still demonstrating the problem.

## My English is not so good, what can I do?

Write your question/suggestion/info in your main language and translate it with an online tool like Google Translate, ChatGPT or similar.
The output is often surprisingly good.

_Include the original text or keep it somewhere retrievable if anyone asks for it, as is useful if there are native language speakers speaking the same language as yours, and could use some extra context and decode language nuances._ 

# Performance

## How to not get the "reconnect popup" or avoid laggy interaction?

See the question about long running functions below.

## Why is my long running function blocking UI updates?

NiceGUI (and the underlying FastAPI) are async frameworks.
That means, no IO-bound or CPU-bound tasks should be directly executed on the main thread but rather be "awaited".
Otherwise they block execution on the main loop. See https://fastapi.tiangolo.com/async/ for a good in-depth explanation. 
There are great libraries like aiofiles (for writing files async) and httpx (for async requests) or NiceGUIs generic [`run.io_bound`](https://nicegui.io/documentation/section_action_events#running_i_o-bound_tasks) to do IO-bound work (eg. if waiting for data).
CPU-bound tasks need to be run in another process which can be achieved with NiceGUI's [`run.cpu_bound`](https://nicegui.io/documentation/section_action_events#running_cpu-bound_tasks) (eg. if having something compute-heavy).
See our examples [ffmepg](https://github.com/zauberzeug/nicegui/blob/main/examples/ffmpeg_extract_images/main.py), [opencv webcam](https://github.com/zauberzeug/nicegui/blob/main/examples/opencv_webcam/main.py), [search-as-you-type](https://github.com/zauberzeug/nicegui/blob/6950a664f09889bb47fbe29ebe96690cbed89be1/examples/search_as_you_type/main.py), [progress](https://github.com/zauberzeug/nicegui/blob/main/examples/progress/main.py) and the [script executor](https://github.com/zauberzeug/nicegui/blob/main/examples/script_executor/main.py) which could be helpful.

Keep in mind that the `run.cpu_bound` tasks should not access class properties. As explained in [discussion #2221](https://github.com/zauberzeug/nicegui/discussions/2221#discussioncomment-7920864), `run.cpu_bound` needs to execute the function in a separate process. For this it needs to transfer the whole state of the passed function to the process (which is done with pickle).
It is encouraged to create static methods (or free functions) which get all the data as simple parameters (eg. no class/ui logic) and return the result (instead of writing it in class properties or global variables).

If a page builder decorated with `@ui.page` is not marked as `async`, FastAPI will [run it in a background thread](https://fastapi.tiangolo.com/async/#path-operation-functions:~:text=When%20you%20declare,block%20the%20server).
That means you can very-well use IO-blocking code like file reading, database access or requests in these functions without pausing the main thread. Just be aware that a later refactoring to make the page builder async will break your code.
Thats why we advise against relying on this pattern as much as possible.

To see warnings about any code which blocks the main thread for more than 50 ms you can use the following code snippet:

```py
def startup():
    loop = asyncio.get_running_loop()
    loop.set_debug(True)
    loop.slow_callback_duration = 0.05

app.on_startup(startup)
```

Do not use this in production because it will significantly slow down execution.

## What can I do to improve performance?

1. All your [CPU-bound tasks](https://nicegui.io/documentation/section_action_events#running_cpu-bound_tasks) (e.g. computing 1000 digits of Pi) and [IO-bound tasks](https://nicegui.io/documentation/section_action_events#running_i_o-bound_tasks) (e.g. making a web request, reading a file, ...) should be `async`.
Otherwise they will block the execution for everyone (see above).

2. Check if the number of NiceGUI elements being served is as minimal as possible, employ techniques such as [server-side pagination](https://github.com/zauberzeug/nicegui/discussions/2351), or potential exotic techniques if need be such as [grouping things into advanced custom elements](https://github.com/zauberzeug/nicegui/discussions/4434#discussioncomment-12450524).

3. Make sure steps (1) and (2) are implemented throughout your codebase.
Only proceed with (3) if there are other reasons which require too much compute for one CPU.
Maybe you have no choice but to display 10,000 elements in high frequency or you need to handle a huge amount of page visits per second.
In such cases you need a load balancer with sticky session management like [Traefik](https://doc.traefik.io/traefik/getting-started/install-traefik/), [NGINX](https://nginx.org/), [HAProxy](https://www.haproxy.org/), [proxy.py](https://github.com/abhinavsingh/proxy.py) or similar.
NiceGUI requires that a browser "sticks" to the server instance which initially served the content.
This can not be done with Uvicorn workers (see [discussion #1539](https://github.com/zauberzeug/nicegui/discussions/1539)).
When using a load balancer, you should keep in mind:
   - Do not use global state (because each instance will have a its own).
   - Only `app.storage.browser` works as it is; for all other storage types you'll need [to activate Redis storage](https://nicegui.io/documentation/storage#redis_storage) or create your own database.
   
   See [our Redis example](https://nicegui.io/documentation/storage#redis_storage) on how to setup a Traefik load balancer with sticky sessions and sync state via `app.storage`.

# Coding

## Why is the last element of my for-loop used in every step?

See below.

## Why do all my elements have the same value?

You are probably experiencing Python's "late binding".

Try

```py
for i in [1, 2, 3]:
    ui.button(i, on_click=lambda: ui.label(i))
```

vs.

```py
for i in [1, 2, 3]:
    ui.button(i, on_click=lambda i=i: ui.label(i))
```

The `i=i` captures the `i` within the lambda statement. 
When the lambda is eventually evaluated, it would use the current value of `i` (which is now 3). 
But with `i=i` the label is created using a local copy.

## Why is my code executed twice?

You are probably using `reload=True` which runs the main code once and then spawns a subprocess which is killed and relaunched on file change. To avoid evaluation of your code in the first "init" you have several options:

- Use `ui.run(reload=False)`. Of course, you loose the handy auto-reload feature. But for production this might be the way to go.

- Use some kind of main guard:
    ```py
    if __name__ == '__mp_main__':
        print("Some message")
        ui.label("test")
    ui.run()
    ```
    This avoids evaluating the code in the `"__main__"` process and restricts it to the child process `"__mp_main__"`.

- Use a page decorator:
    ```py
    @ui.page('/')
    def main():
        print("Some message")
        ui.label("test")
    ```
    This evaluates the UI only when accessed. But if you have an expensive initialization to do once when starting the script, this might not be the way to go. Page decorators also change the visibility, since it generates a new page per client, so the state is not shared anymore.

- Move expensive initialization into a startup callback:
    ```py
    def startup():
        print("Some message")
    
    app.on_startup(startup) 
    ui.label("test")
    ```
    This way `startup` is only evaluated once in the child process, since the app doesn't _start_ in the main process (unless `reload=False`).

## How to make new elements appear at the right position?

In NiceGUI elements are placed wherever they are created.
That allows you to quickly create and comprehend [nested layout structures](https://github.com/zauberzeug/nicegui/discussions/247).
If you create new elements inside an event handler, NiceGUI will place them in the parent container of the element which fired the event.

To pick some other place in the UI, you can enter its context explicitly.
For example, if you have a button outside of a custom element to alter its state:

```py
class LabeledCard(ui.card):

    def __init__(self) -> None:
        super().__init__()
        with self:
            ui.label('This is the LabeledCard')

    def add_label(self) -> None:
        with self:  # Make sure to use the context of the card
            ui.label('This is a label')

card = LabeledCard()
ui.button('Add label to card', on_click=card.add_label)
```

## What is the difference between `ui.refreshable` and `.bind`?

Binding is for automatically updating *individual* UI elements when certain values change.
This won't add or remove element, but simply update them with new attributes.
The `refreshable` decorator wraps a function that will replace a whole container when `refresh` is called.
This might be more convenient to implement and allows for more complex dependencies (e.g. setting certain style or classes depending on some model state).
But you have to be aware of the fact that a whole container element is replaced, which causes more network traffic.
And client state, like the cursor position in an input element or the state of a dropdown menu, might get lost.

## How to get the path of an uploaded file?

It cannot be achieved with the [`ui.upload`](https://nicegui.io/documentation/upload) element because it uses the internal file picker dialog of the browser.
For security reasons the browser does not provide the full path of the selected files.
See [#283](https://github.com/zauberzeug/nicegui/discussions/283) and [#269](https://github.com/zauberzeug/nicegui/discussions/269) for more details.

But we have build an example to show [a custom local file browser](https://github.com/zauberzeug/nicegui/tree/main/examples/local_file_picker) which acts on the filesystem of the running app (e.g. picking files from the server, not the user machine running the browser).
If you are in [native mode](https://nicegui.io/documentation/section_configuration_deployment#native_mode) you can also use the system file picker which provides the paths:

```py
from nicegui import app, ui

async def choose_file():
    files = await app.native.main_window.create_file_dialog(allow_multiple=True)
    for file in files:
        ui.notify(file)

ui.button('choose file', on_click=choose_file)

ui.run(native=True)
```

## Why is everyone seeing the same content?

In its simplest form NiceGUI elements are all shared between clients through the so called "auto-index client".
If you want private pages, you should use [page-builder functions marked with the `@ui.page` decorator](https://nicegui.io/documentation/page).

# Styling

## Should I use Quasar or Tailwind for styling?

You can use both but need to look out for subtile incompatibilities. 
For example when [defining breakpoints](/zauberzeug/nicegui/discussions/1333).
NiceGUI uses Vue3 with Quasar as a web framework because it has tons of greatly customizable UI elements and a huge community.
On top of that, we decided early on that Tailwind adds quite a lot of nice styling features which would be a bit more difficult to achieve with Quasar alone.

## Why is my color not working and instead showing white?

[The problem](https://github.com/zauberzeug/nicegui/discussions/1380) could be that for example "green-400" is a Tailwind color and not from the Quasar color palette.
The details, why the Tailwind color works in light mode, are a bit more complicated.
But Quasar basically assumes the color should be `#fff`.
As the QToggle documentation states, the "color" prop needs to be a name from the [Quasar Color Palette](https://quasar.dev/style/color-palette).

## Why does my `ui.row` not fit even if children widths add up to 100%?

NiceGUI has a default gap applied so the children's size plus gaps are  more than 100%.
Therefore the flex layout automatically wraps elements onto the next "line".
You can fix it by either set the `no-wrap` or `gap-0` classes.
See [this question on StackOverflow](https://stackoverflow.com/questions/76856637/problem-with-percentage-width-and-flex-layout-in-nicegui-and-tailwindcss) and [this discussion](https://github.com/zauberzeug/nicegui/discussions/1378) for more information.

# Storage

## Where is the data stored?

`app.storage.user` and `app.storage.general` are saved in json files in the `.nicegui` folder of your current working dir. 
That means, if you deploy the app to a cloud server, the data will be stored there.
NiceGUI does not provide a central data server.

`app.storage.browser` is an encrypted session cookie which can also hold small amounts of key/value data. 
This data is only stored in the browser cookie and available in memory to the Python code.
The browser data expires after 30 days after not accessing.

# Unexpected Behaviours

## How to avoid the "reloading because handshake failed" javascript error message which results in a full page reload?

It might be that you are running Gunicorn or another load balancer with multiple workers.
In that case the websocket connection may not be delivered to the same instance which created the html page.
To avoid that you need switch to another more sophisticated load balancer like Traefic, Nginx or HAProxy which support sticky sessions.
A simpler alternative is to just use a single worker and embrace async/await where an event loop ensures high speed concurrency.
See the feature request about [multiple worker support](https://github.com/zauberzeug/nicegui/discussions/1539) for details.


## Why are all browser tabs/windows showing the same content?

Thanks to the [auto-index page](https://nicegui.io/documentation/section_pages_routing#auto-index_page), NiceGUI is very easy to start with. It also helps when trying or sharing short code snippets and simplifies example code.
But [as correctly stated on Discord](https://discord.com/channels/1089836369431498784/1121137650011746385/1121485650424762440), in 99% of all more complex apps, pages should rather be generated for each user individually using [the `@ui.page` decorator](https://nicegui.io/documentation/page).

## Why am I seeing ERROR 10048?

It might be that you are using Python's `multiprocessing` module in a `pyinstaller --onefile ...` compiled executable in Windows.
[This link](https://github.com/pyinstaller/pyinstaller/wiki/Recipe-Multiprocessing) explains the details, but if you use `multiprocessing.freeze_support()` at the top of your main guard, things should work as you'd expect them to.

## Why am I not receiving events using element.on?

NiceGUI's Websocket connection has a limit of `1,000,000 bytes` per message.
If an element emits an event that is larger than that, the server will not receive it.
This limit is more than enough for most elements but can be hit for example by Leaflet maps with 1,000s of marker points.

## `UserWarning: Bad certificate in Windows certificate store`

Your Windows certificate store have corrupted certificates which `ssl.py` cannot make sense of. Despite no HTTPS used, a warning is still thrown. 

Root-cause fix by removing the offending certificate: https://gist.github.com/evnchn/b2ea50e5d4174af290a343a2f0cb51f2 (taken from https://github.com/zauberzeug/nicegui/issues/4509#issuecomment-2741554729) 

*Check for revisions to the code before running it. As of writing, there is no malware in either copies of the code.*
