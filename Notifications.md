# Notifications

## Android 13+ Permission

On Android 13 and newer, TransportChat requests the **POST_NOTIFICATIONS** runtime permission. If you denied it, enable it in:

`System Settings → Apps → TransportChat → Notifications`

## Sanitized Content

Notifications display:
- **Title**: “New message from <peer name>”
- **Body**: *(omitted)* — no message preview.

Tapping a notification opens the chat, clearing the unread count for that peer.