# thenonprofitpodcastshow

## iPhone and iPad Shortcut Buttons

This project uses two Apple Shortcuts to quickly dispatch AI work from mobile devices.

### Create the "Dispatch Agent" Button

If you want a home screen button on your iPhone or iPad that instantly creates a new AI job:

1. Open the **Shortcuts** app and tap `+`.
2. Add the action **Add Task** under **OmniFocus**.
3. Set the title to `Ask Each Time`.
4. Set the project to `Inbox`.
5. Set the tag to `@Agent:Qu3bii`.
6. Name the shortcut **Dispatch Agent**.

### Create the "Voice Structuring" Button

Use this shortcut on iPhone, iPad, or Apple Watch to capture a wandering brainstorm and send it to Claude for cleanup as an OmniOutliner-ready outline:

1. Open the **Shortcuts** app and tap `+`.
2. Add the action **Dictate Text**.
3. Add the action **Send Message**.
4. Choose **Telegram** and send to `M3ta_ClaudeClaw_Bot`.
5. Set the message text to `Format this as an OmniOutliner Markdown schema: [Dictated Text]`.
6. Name the shortcut **Voice Structuring**.

## Trigger with Siri

You can run these hands-free with Siri:

- `Hey Siri, Dispatch Agent`
- `Hey Siri, Voice Structuring`
