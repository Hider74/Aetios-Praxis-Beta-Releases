# Aetios Praxis — test version

Aetios Praxis helps clinicians draft and review psychological case formulations, and the plans
that follow from them: treatment plans, risk assessments and Positive Behaviour Support (PBS)
plans. It is designed for mental health, learning disability and autism services.

Everything the AI produces is a proposal for a clinician to review, edit or reject. The app does
not make clinical decisions, and it never sets a risk level by itself.

This repository holds the installers and instructions only. The source code is not published.

> **This is a test version. Use fictional information only. Do not enter details of real people.**
>
> Records are kept on your computer and are not encrypted. If you choose a cloud AI provider, the
> text you enter is sent to that provider.

## Download

Go to **[Releases](../../releases)** and download the file for your computer:

| Computer | File |
| --- | --- |
| Windows 10 or 11, 64-bit | `Aetios-Praxis-<version>-win-Setup.exe` |
| Mac with Apple silicon (M1 or later) | `Aetios-Praxis-<version>-mac-arm64.dmg` |

Macs with Intel processors are not supported in this version.

## What you also need: an AI model

Aetios Praxis does not include an AI model. Use one of these:

- **Ollama** (recommended for most testers): a free program that runs models on your own
  computer. Install it from ollama.com, download a model, and leave Ollama running.
- **vLLM**: for those who already run a vLLM server, on this computer or the local network.
- **A cloud provider** (OpenAI, Anthropic, Google, Groq, Perplexity or Hugging Face), with your own
  API key. Text you enter is sent to that provider.

Local models need a reasonably capable computer. Long case histories need a model with a large
context size and enough memory to hold it. If a record is too long for the model, the app stops
and tells you; it never cuts text short.

## Installing

### Windows

1. Run the `.exe` file you downloaded.
2. Windows may warn that the publisher is unknown, because this test version is not signed.
   Choose **More info**, then **Run anyway**.
3. Follow the installer. Installing for your account only does not need administrator rights.

### Mac

1. Open the `.dmg` file and drag **Aetios Praxis** into **Applications**.
2. The first time you open it, macOS may say it cannot be opened because it is from an
   unidentified developer. Open **System Settings → Privacy & Security**, scroll down, and choose
   **Open Anyway** for Aetios Praxis.

## First use

1. Open Aetios Praxis. It starts its background service, which can take a moment, then opens its window.
2. Choose **Login with Quick Access Account**.
3. Follow **AI setup**. The app looks for Ollama and vLLM on your computer first. Choose a model,
   or a cloud provider with your API key. For Ollama, the context size starts at the model's
   maximum; lower it only if your computer runs out of memory.
4. Create a fictional patient and add a fictional case history. The user guide, linked from the
   first page, describes each part of the app.

## Where your records and logs are kept

| | Records and logs |
| --- | --- |
| Windows | `%APPDATA%\Aetios Praxis` (logs in `logs\main.log`) |
| Mac | `~/Library/Application Support/Aetios Praxis` (logs in `logs/main.log`) |

If you report a problem, please attach `main.log`. **Look through that file first:** it may contain
words from your case.

## Known limits of this version

- **Port 38100.** Aetios Praxis needs port 38100 on your computer to be free. If another
  program is using it, the app shows a start-up error.
- **Networks with proxies.** On some NHS and corporate networks, cloud AI providers may not work:
  proxies set by an automatic configuration script, or needing Windows sign-in, are not supported.
- **Local model servers** named by hostname (for example `name.local`) or on a `100.x` address are
  treated as cloud addresses.
- **Managed computers** may block unsigned installers or flag them as unknown. Use a computer you
  can install software on.
- **No automatic updates.** To update, download and install the newer version; your records stay.
- **Not included:** the Sentry geometric audit engine and running Hugging Face models directly
  inside the app. Hugging Face models can be used through Ollama or vLLM.

## Removing the app

- **Windows:** Settings → Apps → Aetios Praxis → Uninstall.
- **Mac:** drag Aetios Praxis from Applications to the Bin.

Your records stay in the folder listed above. Delete that folder to remove them.

## Reporting problems

Please report problems to the person at Aetios AI who invited you to test. Say what you were doing,
what you expected, and what happened instead, and attach `main.log` from the logs folder above.

## Terms of use

Copyright © 2026 Aetios AI. All rights reserved.

This test version is provided to invited testers for evaluation only. By installing it, you agree that:

- you will use fictional information only, and will not enter details of real people;
- you will not use it in the assessment, care or treatment of any person;
- you will not share, sell or publish the installers, or copy, modify or reverse-engineer the app;
- it is provided "as is", without warranty of any kind, and Aetios AI is not liable for any loss arising from its use;
- feedback you give may be used to improve the app;
- access may be withdrawn at any time.

The app includes open-source components, which remain under their own licences.
