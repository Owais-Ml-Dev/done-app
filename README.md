# Done

A simple to-do app for Android. Say or type a task, and Done sorts it by importance and urgency. Routines come back every day or every week, and a small calendar shows when you did them.

### [⬇️ Download Done](https://github.com/Owais-AI-ML-Engineer/done-app/releases/latest/download/Done.apk)

<img src="images/tasks.png" width="240" alt="Tasks page with tasks in groups"> <img src="images/dashboard.png" width="240" alt="Dashboard page"> <img src="images/settings.png" width="240" alt="Settings page">

## What you can do

- **Say or type a task.** With a Gemini key, you can say several tasks in one go.
- **Ask for a reminder** in your own words: "Remind me to call Mother at 5 PM". This needs a Gemini key.
- **Slide a task to the right** to complete it. Tap **Undo** if it was a mistake.
- **Repeat tasks** every day or every week, and use **Skip today** when you need a break.
- **Use groups,** such as Home, Work or Bike.
- **Speak without internet.** With a Gemini key, Done keeps your recording and makes the task when you are online again.
- **Find a task:** on the Tasks page, pull the list down and type a word.
- **No doubles.** Done tells you when you already have the same task.
- **Save a copy** of your tasks as a file, and bring them back later.
- **Choose your look:** dark or light, and the text size.
- **Hold the Done icon** on your home screen to speak or type a task straight away.

## Install

You need an Android phone with Android 8 or newer.

1. Open this page on your phone and tap **Download Done** above.
2. Open the downloaded file, **Done.apk**. You can find it in your notifications or in the **Downloads** folder.
3. If Android says that your browser can't install apps, tap **Settings**, allow it, and go back.
4. Tap **Install**, and then **Open**. If Google Play Protect asks to scan the app first, tap **Scan app**, wait a few seconds, and then tap **Install**.
5. Read the short welcome page and tap **Start**.
6. Choose how to begin:
   - **Continue with Google**
   - **Continue with email:** tap **Sign up** at the bottom, and enter your email and a password. You'll get a code by email. Check spam too.
   - **Not now:** use Done without an account. Your tasks stay only on this phone.

## Add your Gemini API key (optional, but recommended)

Done also works without a key, using your phone's voice typing. With your own Gemini key, it understands your speech better, and writes and sorts the task for you.

**Get a key**

1. Open [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and log in with your Google account.
2. Create an API key. Google has a free plan with daily limits.
3. Copy the key.

**Add it to Done**

1. Open Done and tap the **Settings** icon at the top right.
2. Tap **Gemini API keys**, and then **Add API key**.
3. Paste the key and tap **Save**.
4. Go back, tap the microphone and say a task, such as "Water the plants every day".

If the key is shown as **Invalid**, copy the whole key again and add it once more. To see how much you use Gemini, open **Settings → Advanced**. You can leave **Model selection** there on **Automatic**.

**Keep your key private.** Don't send it to anybody or post it online. If somebody else has seen it, delete it in Google AI Studio and create a new one.

## Reminders

Reminders need a Gemini key. Done reminds you only when you ask for it.

1. Say or type a task with "remind me" and a time, such as "Remind me to wash the bike on Sunday at 3 PM".
2. Check the time, and create the task.
3. The first time, allow notifications if Android asks.

When the reminder comes, tap **Complete**, or **In 1 hour** to be reminded again.

## Updates

When there is a new version, Done shows **Update available**. Tap **Update**. Android may ask you to allow Done to install apps the first time, and Google may ask to scan the new version. Your tasks stay.

## Your data

- **Without an account,** your tasks stay on your phone.
- **With an account,** your email and tasks are stored online with Supabase. Other users can't see them. The person who runs Done can.
- **If you add a Gemini key,** what you say or type as a task is sent to Google Gemini, together with the titles of your open tasks and the names of your groups.
- **Your API keys** stay on your phone if you have no account. With an account, they are also stored online, encrypted, so that they work on your other phones. Other users can't see them. The person who runs Done could technically read them.
- **A recording made without internet** waits on your phone until it can be sent.
- **A saved copy** has your tasks in readable text, but no API keys and no account. Keep the file in a safe place.
- **Your name and photo** stay on your phone.
- **To delete everything online:** open **Profile → ••• → Delete my account**.

## Help

In Done, open **Profile → Ask for help**, or write on the [help page](https://github.com/Owais-AI-ML-Engineer/done-app/issues). You need a GitHub account, and everybody can read what you write there, so leave out private details and API keys.
