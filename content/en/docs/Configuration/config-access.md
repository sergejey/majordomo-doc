---
title: Access Control
weight: 45
---

The platform lets you restrict access both to the system as a whole and to its individual elements.

## Users

This section is used to create individual system users.

**Control Panel &rarr; Settings &rarr; Users**

![](../config-users-edit.png)

- Username — used to log in
- Password — used to log in (if not set, switching occurs without a password prompt)
- Name
- Color
- Linked object — if set, used to store additional data associated with the user
- Host (address) — if set, the user is automatically selected when logging in from the specified IP address
- default user for the system — if enabled, this user is used by default when no other user is selected
- system administrator — if enabled, the user has access to the system administration panel (settings)

Switching between users is done from the main interface by clicking the users icon:

![](../config-users-switch.png)

In addition, the user selection interface is available at the following link:

```
http://IP_address_of_server/popup/users.html
```

## Access Control

In many parts of the system you can set up additional access control for individual elements:

![](../config-access-sample.png)

Clicking "Set" opens the following interface:

![](../config-access-screen.png)

### Access from terminals

Determines whether an element is available when using specified terminals (see the [Terminals](../config-terminals/) section).

You can select "unknown" if you want the access condition to apply to an unknown terminal.

The "always available except selected" option inverts the availability condition for the specified terminals.

### Available to users

Determines whether an element is available to specific users.

You can select "Anonymous" if you want the access condition to apply to an anonymous user.

The "always available except selected" option inverts the availability condition for the specified users.

### Available during hours

Determines whether an element is available at a specific time of day.

### Condition

Determines whether an element is available when the specified conditions are met for the values of properties of certain system objects.

**&&** means that when multiple conditions are set, the overall result is positive only if every one of them is met (the **AND** principle)
