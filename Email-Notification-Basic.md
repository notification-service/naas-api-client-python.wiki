This is a brief overview of how to send the basic email notifications.

> To get a primer on the fundamentals of the API client, [see the README.md](https://github.com/quicksprout/naas-api-client-python/blob/master/README.md).

The purpose of the basic email notification is to provide you with a simple interface to quickly create an email notification with the required information. While we can still manage Email Notifications as separate endpoints, these convenience endpoints will help by UPSERTing the Subscriber information in the request itself.

### Request Examples

```
>>> from naas.requests.email_notification_basics import EmailNotificationBasics

>>> email_notification_basic_request = EmailNotificationBasics.create({'email_address': 'user@me.com', 'project_id': 'teams', 'campaign_id': 'groups-n', 'campaign_email_template_id': 'invite-new-user'})
>>> email_notification_basic_request.json()
{'links': [{'title': 'Email Notifications', 'href': 'http://api.dev.naas.com/email-notifications'
```
We can then take the ID from that object and retrieve the `EmailNotification` request:

```
>>> from naas.requests.email_notifications import EmailNotifications
>>> email_notification_request = EmailNotifications.retrieve(54)
>>> email_notification_request.json()
{'links': [{'title': 'Email Notifications', 'href': 'http://api.dev.naas.com
```

We can also list all `EmailNotification` requests:

```
>>> email_notifications_request = EmailNotifications.list()
>>> email_notifications_request.json()
{'links': [{'title': 'Email Notifications', 'href': 'http://api.dev.naas.com/email-notif
```

In all cases these return a `Response` object, which permits you to inspect with `Response#json()`

> Responses truncated for brevity