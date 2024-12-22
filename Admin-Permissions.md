Coriolis is based on [Django](https://www.djangoproject.com/), and so inherits its convenient user permission system.

![image](https://github.com/user-attachments/assets/c4461e86-fb23-425a-963a-ee80f69db046)

- In the Admin Panel, visit any User page and take a look at User Permissions (screenshot above).
- Each of these grants access to functionality either in Django's Admin Panel, or in the application frontend (listed below).
- To access the Admin Panel in the first place, you must have the "Is Staff" flag. In addition, "Superusers" always have all permissions.
- All permissions **are global (instance-wide)**, not per-event.
- Each Admin Panel object can be Added, Changed, Deleted or just Viewed (read-only).
- Adding or Changing some objects requires you to grant additional View or Change permissions on related objects (otherwise, the search/autocomplete fields will not work on their admin pages):
  - Tickets: User, Ticket Type, Event Org
  - Applications: User, Aplication Type
  - Payments: User, Ticket
  - Event Orgs: User, Application, Ticket Type
  - Event Org Billing Details: Event Org

## Custom Permissions

The application defines a few extra permissions on the Event model, granting access to custom tools on the frontend. These are:

- Accreditation: Access to the Accreditation/Crew Panel - look up tickets and see their registration details, mark them as used. The bread and butter of frontline teams during the event.
- Mod Queue: Access to the list of generated ticket previews in a moderation queue. This lets you quickly filter out tickets with... _inappropriate_ pics and nicknames.
- Crew Organization Lists: Events can have Organizations, which are groups of tickets, parking details, etc. This lets one view and access these orgs on the frontend for quick ticket handling (needs the Accreditation perm above) and viewing other org details.
  - Organization Billing Details: Grants view-only access to org billing details, which might contain somewhat more sensitive data.
