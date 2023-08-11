# Community

## Where can I get help?

Check this FAQ, seek inside the GitHub discussions, Reddit, StackOverflow or connect with other developers on our [Discord server](https://discord.gg/TEpFeAaF4f).
Please put effort in formulating your question.
Quite a number of people will read and think about your message.
Make it worth their time.

If you encounter a bug or other issue with NiceGUI, the best way to report it is by opening a new issue on our [GitHub repository](https://github.com/zauberzeug/nicegui).

## My English is not so good, what can I do?

Write your question/suggestion/info in your main language and translate it with an online tool like Google Translate, ChatGPT or similar.
The output is often surprisingly good.

# Coding

## How to not get the "reconnect popup" or avoid laggy interaction?

See the question about long running functions below.

## Why is my long running function blocking UI updates?

NiceGUI (and the underlying FastAPI) are async frameworks. That means, no io-bound or cpu-bound tasks should be directly executed on the main thread but rather be "awaited". Otherwise they block execution on the main loop. See https://fastapi.tiangolo.com/async/ for a good in-depth explanation. There are also some interesting examples like [ffmepg](https://github.com/zauberzeug/nicegui/blob/main/examples/ffmpeg_extract_images/main.py), [opencv webcam](https://github.com/zauberzeug/nicegui/blob/main/examples/opencv_webcam/main.py), [search-as-you-type](https://github.com/zauberzeug/nicegui/blob/6950a664f09889bb47fbe29ebe96690cbed89be1/examples/search_as_you_type/main.py), [progress](https://github.com/zauberzeug/nicegui/blob/main/examples/progress/main.py) and the [script executor](https://github.com/zauberzeug/nicegui/blob/main/examples/script_executor/main.py) which could be helpful.

## Why have all my elements the same value?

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
This data is only stored in the browser cookie and available in memory to the Python code. The browser data expires after 30 days after not accessing.
