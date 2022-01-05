Mapbender:

One GUI for activating/configure the security proxy (WMS/WFS)

The access rules are defined via container GUIs

The spatial filter is coupled with container GUI or single user (option defined in conf file)


MrMap:

Each service now have allowed_operations which may be defined for a special group. The allowed operations depends on the service type and may also have a spatial filter defined. The spatial filter will be used by the proxy to restrict the images and spatial-objects.

We need one table GUI to list all registrated and secureable resources. The resources can be filtered by a resource type checkbox above the table (actually WMS and WFS) 

Columns:
  * Type,
  * Title,
  * ID,
  * last_changed,
  * Activate Proxy (checkbox/button)
  * Activate Logging (checkbox/button),
  * Configure Access (button with number of already allowed_operation entries) - open GUI to define allowed_operations for groups)
  * Logs (button to open access to logged requests)

GUI for configuring allowed operations