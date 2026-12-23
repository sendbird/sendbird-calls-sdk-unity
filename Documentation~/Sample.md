# Samples

## Step 1: Import samples in project
To get these samples, Push the `Import into Project` button on Package Manager.

| ![img.png](Images/import_sample.png) |
|--------------------------------------|

## Step 2: Open sample scene
Open `SampleVoiceGroupCalls.unity` scene.

| ![img.png](Images/open_sample_scene.png) |
|------------------------------------------|

## Step 3: Allow the sample to connect
For security, new Sendbird applications turn off logging in without an access token by default. To run this sample with only a user ID, turn it on only in a **test application**. If you enter an access token when you sign in, you don't need this setting.

In the [Sendbird Dashboard](https://dashboard.sendbird.com), select your application, go to **Settings > Application > Security**, and set **Access token permission** to **Read & Write** (shown as **Call and answer** in the **Calls** column). Then select **Save**.

Or use the [Sendbird CLI](https://tools.docs.sendbird.com/readme/quickstart) 0.7.0 or later, which requires Node.js 22.23.4+ (22.x) or 24.22.1+ (24.x). In `sendbird setup`, select your **test application** and save it as the default, because the next command changes that application.

```bash
npm install -g @sendbird/cli@latest
sendbird setup
sendbird app auth-policy set --guest-user-policy 0 --yes
```

To turn it off again, run the last command with `--guest-user-policy 2`.

A user who has been issued a token always needs it, so to log in without a token, use a user ID that has none.

> **Warning**: With this setting, anyone who has your application ID can log in as any user who has no token. Don't use it in production. Select **Deny login**, and authenticate users with a token.
