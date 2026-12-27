<p align="center">
  <img src=".github/images/banner.webp" width="100%" alt="Carelto, the AI IDE that runs on your keys, or ours">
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

Open a folder, say what you want, and Carelto reads the code, changes it and runs the tests. You choose the model, with your own API key or without one, and decide what it may do.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset=".github/images/demo-still.webp">
  <img src=".github/images/demo.webp" width="100%" alt="Carelto adds a dark mode switch to a project: it reads two files, asks before it changes them, runs the tests and sums up what it did. The files of the project are on the right">
</picture>

## Features

### Start without a key

Carelto comes with more than 40 models, among them the newest from Anthropic, OpenAI and Google. **Carelto Auto** picks a fitting one for every task. The menu shows what each model can do and what it costs, and every reply shows what you have paid for it.

<img src=".github/images/models.webp" width="100%" alt="The model menu with Carelto Auto on top, and the context, prices and input types of one of the models">

New accounts start with €0.50 for Carelto Auto and GPT-6 Luna, as long as the free budget of the month lasts. A plan from €10 a month, or credits from €5, opens all the others. For now you buy both on our [Discord server](https://discord.gg/mvrqdMVARg).

### Or bring your own

Use OpenAI, Anthropic, OpenRouter or any other service with an OpenAI-compatible address, and models that run on your computer with Ollama. You pay your provider, and nothing to us.

### A browser that you share

Ask for something on a website, and Carelto opens it beside the chat. You see its cursor at work, and one click on the page hands it over to you. Every chat keeps its own tabs, and you stay logged in.

<img src=".github/images/browser.webp" width="100%" alt="Carelto reserves a table on the website of a café: the chat with its steps on the left, the page with its cursor on the right">

It asks before it buys, sends, deletes or downloads something, and it never gets to see a password. Banks and mail are off limits until you allow them, and you can set rules for every other site. The ad blocker uBlock Origin Lite is included.

### It asks first

Before Carelto reads your project, changes a file or runs a command, you see exactly what it is about to do. Allow it once or for the whole session. Files that often hold passwords, such as `.env`, always need their own permission.

<img src=".github/images/permission.webp" width="100%" alt="Carelto asks for permission to change a file and shows the lines that will be different">

### A console below the chat

Open your own PowerShell in the folder of the project, with several tabs if you need them. When Carelto runs a command, its own tab shows live what the command prints.

<img src=".github/images/console.webp" width="100%" alt="Carelto has run the tests of a project. The chat with its steps is on the left, the console with the results of the tests on the right">

### Your project beside the chat

The files of your project are on the right. Open one to read it, create, rename and move files, or throw them away into the recycle bin. A green dot shows what Carelto has changed.

Everything has its place where you want it: hold the files, the browser or the console at the top and drag them above, below or to the right of the chat. Carelto remembers it.

### Auto, Plan and Build

**Plan** looks around, asks you what is still open and writes the steps, without changing a file. **Build** starts right away. **Auto** decides by itself what your message needs.

<img src=".github/images/plan.webp" width="100%" alt="Two questions that Carelto asks before it writes a plan">

### Talk to it

Start a voice conversation and Carelto answers out loud, with subtitles. Interrupt it at any time. Windows itself recognizes what you say, so recordings stay on your computer.

<img src=".github/images/voice.webp" width="100%" alt="The voice conversation: a glass sphere with moving light, and a subtitle below it">

### Connected to your tools

Add GitHub, Notion, Linear, Supabase, Stripe and more with a few clicks, or any MCP server of your own.

<img src=".github/images/connectors.webp" width="100%" alt="Twelve connectors, among them GitHub, Notion, Linear, Supabase and Sentry">

### Your Carelto

Write instructions that go along with every chat, and see what Carelto has learned about you. Save logins and addresses that it can fill in for a connector without ever seeing them.

<img src=".github/images/yours.webp" width="100%" alt="A list of what Carelto knows about its user, and a list of sensitive data that it asks for before each use">

### And also

- **Web search** through your provider if it has one, or with a free key from [tavily.com](https://tavily.com) for every model
- **Pictures and files** straight into the chat with <kbd>Ctrl</kbd> <kbd>V</kbd>
- **Suggestions** that finish your sentence while you type, <kbd>Tab</kbd> takes them
- **Every change as a diff**, before it happens and after
- **Sections** to sort your chats, and a search through all of them
- **Authenticator codes** that you can let Carelto use for a login
- **Shortcuts** for almost everything: <kbd>Ctrl</kbd> <kbd>N</kbd> starts a chat, <kbd>Ctrl</kbd> <kbd>K</kbd> searches, <kbd>Ctrl</kbd> <kbd>Enter</kbd> allows
- **Updates** that get ready in the background

## Get started

1. **[Download the setup](https://github.com/74xyr/Carelto/releases/latest)** and open it. It installs Carelto without administrator rights and starts it.
2. **Create an account.** You get a code by email.
3. **Write what you want.** The free balance of a new account is enough to try it. To use your own API key, add it under Settings, Providers.

> [!NOTE]
> The setup is not signed yet, so Windows may warn about an unknown publisher. Choose "More info", then "Run anyway". The SHA-256 of each setup is in its [release](https://github.com/74xyr/Carelto/releases/latest).

Made for Windows 11, 64-bit. Not tested on Windows 10.

## Your data

| | Where it is |
| --- | --- |
| Chats, settings and what Carelto has learned | Stored on your computer |
| API keys and sensitive data | Stored on your computer, encrypted |
| Tabs and logins of the browser | Stored on your computer |
| Your account: name, email, and the password only as a hash | Stored on our server |
| Your balance, and how much of it went into which model | Stored on our server |
| What you write in a chat, with your instructions, what Carelto knows about you, and the files and pages it looks at | Goes to the provider of the model that you choose, and to a search or a connector if the AI uses one |
| The same, with a model of Carelto | Goes through our server, which does not store it, to [arena.ai](https://arena.ai) and the company behind the model |

While you type, your draft and the end of the chat go to a model as well, so it can suggest the rest. You can switch that off under Settings, General.

<br>

<p align="center"><sub>The pictures show the real app with a made-up project and a made-up website.</sub></p>
