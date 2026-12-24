<p align="center">
  <img src=".github/images/banner.webp" width="100%" alt="Carelto, the AI IDE that runs on your own keys">
</p>

<p align="center">
  <a href="https://github.com/74xyr/Carelto/releases/latest"><img src=".github/images/download.png" width="236" alt="Download for Windows"></a>
</p>

<p align="center">
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#get-started">Get started</a> &nbsp;·&nbsp;
  <a href="#your-data">Your data</a> &nbsp;·&nbsp;
  <a href="https://github.com/74xyr/Carelto/releases">Releases</a>
</p>

<br>

Open a folder, say what you want, and Carelto reads the code, changes it and runs the tests. You bring the API key, choose the model, and decide what it may do.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset=".github/images/demo-still.webp">
  <img src=".github/images/demo.webp" width="100%" alt="Carelto adds a dark mode switch to a project: it reads two files, asks before it changes them, runs the tests and sums up what it did">
</picture>

## Features

### Any model, with your own key

Use OpenAI, Anthropic, OpenRouter or any other service with an OpenAI-compatible address, and models that run on your computer with Ollama. The menu shows what each model can do and what it costs.

<img src=".github/images/models.webp" width="100%" alt="The model menu with seven models, and the context, prices and input types of one of them">

### It asks first

Before Carelto reads your project, changes a file or runs a command, you see exactly what it is about to do. Allow it once or for the whole session. Files that often hold passwords, such as `.env`, always need their own permission.

<img src=".github/images/permission.webp" width="100%" alt="Carelto asks for permission to change a file and shows the lines that will be different">

### Auto, Plan and Build

**Plan** looks around, asks you what is still open and writes the steps, without changing a file. **Build** starts right away. **Auto** decides by itself what your message needs.

<img src=".github/images/plan.webp" width="100%" alt="Two questions that Carelto asks before it writes a plan">

### Talk to it

Start a voice conversation and Carelto answers out loud, with subtitles. Interrupt it at any time. Windows itself recognizes what you say, so recordings stay on your computer.

<img src=".github/images/voice.webp" width="100%" alt="The voice conversation: a glass sphere with moving light, and a subtitle below it">

### Connected to your tools

Add GitHub, Notion, Linear, Supabase, Stripe and more with a few clicks, or any MCP server of your own.

<img src=".github/images/connectors.webp" width="100%" alt="Twelve of the connectors, among them GitHub, a browser, Notion, Linear and Sentry">

### Your Carelto

Write instructions that go along with every chat, and see what Carelto has learned about you. Save logins and addresses that it can fill in for a connector without ever seeing them.

<img src=".github/images/yours.webp" width="100%" alt="A list of what Carelto knows about its user, and a list of sensitive data that it asks for before each use">

### And also

- **Web search** through your provider if it has one, or with a free key from [tavily.com](https://tavily.com) for every model
- **Every change as a diff**, with the files next to the chat
- **Sections** to sort your chats, and a search through all of them
- **Authenticator codes** that you can let Carelto use for a login
- **Shortcuts** for almost everything: <kbd>Ctrl</kbd> <kbd>N</kbd> starts a chat, <kbd>Ctrl</kbd> <kbd>K</kbd> searches, <kbd>Ctrl</kbd> <kbd>Enter</kbd> allows
- **Updates** that get ready in the background

## Get started

1. **[Download the setup](https://github.com/74xyr/Carelto/releases/latest)** and open it. It installs Carelto without administrator rights and starts it.
2. **Create an account.** You get a code by email.
3. **Add a provider** under Settings, Providers, with your API key.

> [!NOTE]
> The setup is not signed yet, so Windows may warn about an unknown publisher. Choose "More info", then "Run anyway". The SHA-256 of each setup is in its [release](https://github.com/74xyr/Carelto/releases/latest).

Made for Windows 11, 64-bit. Not tested on Windows 10.

## Your data

| | Where it is |
| --- | --- |
| Chats, settings and what Carelto has learned | Stored on your computer |
| API keys and sensitive data | Stored on your computer, encrypted |
| Your account: name, email, and the password only as a hash | Stored on our server |
| What you write in a chat, with your instructions and what Carelto knows about you | Goes to the provider that you choose, and to a search or a connector if the AI uses one |

<br>

<p align="center"><sub>The pictures show the real app with a made-up project.</sub></p>
