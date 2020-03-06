This is a brief overview of how to send the basic email notifications.

> To get a primer on the fundamentals of the API client, [see the README.md](https://github.com/quicksprout/naas-api-client-python/blob/master/README.md).

The purpose of the basic email notification is to provide you with a simple interface to quickly create an email notification with the required information. While we can still manage Email Notifications as separate endpoints, these convenience endpoints will help by UPSERTing the Subscriber information in the request itself.

### Request Examples

These are the raw request and response interactions. These give you lower level access into the response (headers, parameters, status, etc).

```python
>>> from naas.requests.email_notification_basics import EmailNotificationBasics

>>> email_notification_basic_request = EmailNotificationBasics.create({'email_address': 'user@me.com', 'project_id': 'teams', 'campaign_id': 'groups-n', 'campaign_email_template_id': 'invite-new-user'})
>>> email_notification_basic_request.json()
{'links': [{'title': 'Email Notifications', 'href': 'http://api.dev.naas.com/email-notifications'
```
We can then take the ID from that object and retrieve the `EmailNotification` request:

```python
>>> from naas.requests.email_notifications import EmailNotifications
>>> email_notification_request = EmailNotifications.retrieve(54)
>>> email_notification_request.json()
{'links': [{'title': 'Email Notifications', 'href': 'http://api.dev.naas.com
```

We can also list all `EmailNotification` requests:

```python
>>> email_notifications_request = EmailNotifications.list()
>>> email_notifications_request.json()
{'links': [{'title': 'Email Notifications', 'href': 'http://api.dev.naas.com/email-notif
```

In all cases these return a `Response` object, which permits you to inspect with `Response#json()`

### Model Examples

These permit you to work with the domain models that are constructed from the request models.

```python
>>> from naas.models.email_notification_basic import EmailNotificationBasic
>>> email_notification_basic_model = EmailNotificationBasic.create('user2@me.com', 'teams', 'groups-n', 'invite-new-user')
>>> email_notification_basic_model.to_email_address()
'user2@me.com'
>>> email_notification_basic_model.from_email_address()
'nate@deviceindependent.com'
>>> email_notification_basic_model.is_deliverable()
True

>>> email_notification_basic_model.deliver()
>>> email_notification_basic_model.delivery_status().status_name()
'completed'
```


> All responses truncated for brevity