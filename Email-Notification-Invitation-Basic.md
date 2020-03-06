This is a brief overview of how to send the basic email invitation notifications.

> To get a primer on the fundamentals of the API client, [see the README.md](https://github.com/quicksprout/naas-api-client-python/blob/master/README.md).

The purpose of the basic email invitation notification is to provide you with a simple interface to quickly create an email invitation notification with the required information. While we can still manage Email Notifications as separate endpoints, these convenience endpoints will help by UPSERTing the Subscriber information in the request itself.

This will also handle creating the underlying Invitation relationships necessary to work with the templates.

### Request Examples

These are the raw request and response interactions. These give you lower level access into the response (headers, parameters, status, etc).

```python
>>> from naas.requests.email_notification_invitation_basics import EmailNotificationInvitationBasics

>>> email_notification_invitation_basic_request = EmailNotificationInvitationBasics.create({'email_address': 'user@me.com', 'project_id': 'teams', 'campaign_id': 'groups-n', 'campaign_email_template_id': 'invite-new-user', 'sender_email_address': 'other@you.com'})
>>> email_notification_invitation_basic_request.json()
{'links': [{'title': 'Email Notifications', 'href': 'http://api.dev.naas.com/email-notifications'
```

We can then take the ID from that object and retrieve the `EmailNotification` request:

```python
>>> from naas.requests.email_notifications import EmailNotifications
>>> email_notification_request = EmailNotifications.retrieve(56)
>>> email_notification_request.json()
{'links': [{'title': 'Email Notifications', 'href': 'http://api.dev.naas.com/email-notification
```

We also have an underlying `Invitation` record that is bound to this `EmailNotificationRecord`. You can find this in the `Links` collection. This can be retrieved via the Link Relationship `/rels/invitation` (will be a fully qualified URI that depends on the host in use).

```python
>>> from naas.requests.invitations import Invitations                                                                                                                                                                                      >>> invitation_request = Invitations.retrieve('32d7fbf61e6be73c18c0fa74c3c773feacc3516e')
<Response [200]>
>>> invitation_request.json()
{'links': [{'title': 'Invitations', 'href': 'http://api.dev.naas.com/invitations
```

In all cases these return a `Response` object, which permits you to inspect with `Response#json()`

### Model Examples

These permit you to work with the domain models that are constructed from the request models.

```python
>>> from naas.models.email_notification_invitation_basic import EmailNotificationInvitationBasic
>>> email_notification_invitation_basic = EmailNotificationInvitationBasic.create('user3@me.com', 'teams', 'groups', 'invite-new-user', 'recipient@me.com')
>>> email_notification_invitation_basic.deliver()
>>> email_notification_invitation_basic.delivery_status().status_name()
'completed'
```

> All responses truncated for brevity