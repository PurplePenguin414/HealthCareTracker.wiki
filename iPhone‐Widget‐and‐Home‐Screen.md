# iPhone Widget and Home Screen

## Add it to your home screen (no setup)

1. Open your site in **Safari** on your iPhone.
2. Tap **Share → Add to Home Screen**.

It opens full screen like an app. If you ever change your domain, delete the old icon and add it again from the new address. You'll also need to log in again, because logins are tied to the domain.

## Live widget with Scriptable

A widget showing how many medications are overdue or due soon, without opening the app. It uses the free **Scriptable** app from the App Store.

1. In `.env`, set `WIDGET_API_KEY` to a random value (`openssl rand -hex 16`) and restart the container.
2. Install **Scriptable** and tap **+** to create a new script.
3. Paste in the contents of `ios-widget/MedTrackerWidget.js` from the repository.
4. At the top of the script, set:
   - `WIDGET_URL` to `https://your-domain/api/widget/summary`
   - `WIDGET_KEY` to the key from step 1
5. Tap the play button to test it. You should see your medication status.
6. On your home screen, long-press → **+** → search **Scriptable** → choose a size → add it.
7. Long-press the widget → **Edit Widget** → set **Script** to the one you created.

iOS decides when the widget refreshes (usually every 15 to 60 minutes). Tapping it opens the app.

The widget only reads **medication counts and names**. It can't see appointments, period data, therapy notes, or Emergency Info.

### Widget shows "Couldn't load"

- Check `WIDGET_URL` is HTTPS and spelled right.
- Test it in a browser: `https://your-domain/api/widget/summary?key=YOUR_KEY` should return JSON.
- `401` means the key doesn't match `.env`. A `400` response means `WIDGET_API_KEY` is empty on the server.
