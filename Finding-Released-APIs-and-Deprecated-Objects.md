You have the following options to search and group released APIs belonging to a certain release contract:

Using the Repository Tree

Using the Open ABAP Development Object dialog

Repository Tree
In the Project Explorer, right-click on an ABAP Project and choose New   ABAP Repository Tree.

In the Create Tree dialog, choose Released Objects as filter criteria and click Next. Alternatively, you can choose Deprecated Objects.

In the input field Property Filter, type api and press Ctrl + space to open the list of different use types for which development objects can be released. Alternatively, you can search for the following key words when searching for released or deprecated objects. The following values cover your main developer extensibility use cases:

EXTEND_IN_CLOUD_DEVELOPMENT (Contract: C0, Visibility: Use in Cloud Development): This search displays all development objects released for Extensibility in Cloud Development.

USE_IN_CLOUD_DEVELOPMENT (Contract: C1, Visibility: Use in Cloud Development): This search displays all development objects released for Use in Cloud Development across software component boundaries.

USE_IN_CLOUD_DVLPMNT_ACTIVE (Contract: C1, Visibility: Use in Cloud Development): This search displays all development objects released for Use in Cloud Development, and all development objects that aren't allocated to an API catalog or at least one API catalog with status ON.

For more information about API catalogs, see [Editing API Catalogs](https://help.sap.com/docs/abap-cloud/abap-development-tools-user-guide/editing-api-catalogs?locale=en-US&state=PRODUCTION&version=sap_cross_product_abap).

Other available filter values are:

EXTEND_IN_KEY_USER_APPS (Contract: C0, Visibility: Use in Key User Apps): Extend in Key User Apps

USE_IN_KEY_USER_APPS (Contract C1, Visibility: Use in Key User Apps): Use in Key User Apps

USE_AS_REMOTE_API (Contract: C2): Use as Remote API

MANAGE_CONFIGURATION_CONTENT (Contract: C3): Manage Configuration Content

USE_IN_AMDP (Contract: C4): Use in ABAP-Managed Database Procedures

To search for deprecated objects, you can also use the following filter values:

DEPRECATED_FOR_CLOUD_DV_EXTNSN (Contract: C0, Visibility: Use in Cloud Development): Deprecated for Extension in Cloud Development

DEPRECATED_FOR_KEY_USER_EXTNSN (Contract: C0, Visibility: Use in Key User Apps): Deprecated for Extension in Key User Apps

DEPRECATED_FOR_CLOUD_DVLPMNT (Contract: C1, Visibility: Use in Cloud Development): Deprecated for Use in Cloud Development

DEPRECATED_FOR_CLD_DEV_ACTIVE (Contract: C1, Visibility: Use in Cloud Development): Deprecated for Use in Cloud Development, Active

DEPRECATED_FOR_KEY_USER_APPS (Contract: C1, Visibility: Use in Key User Apps): Deprecated for Use in Key User Apps

DEPRECATED_AS_REMOTE_API (Contract C2): Deprecated for Use as Remote API

DEPRECATED_FOR_CONFIGURATION (Contract: C3): Deprecated for Management of Configuration Content

DEPRECATED_FOR_AMDP (Contract: C4): Deprecated for Use in ABAP-Managed Database Procedures

To search for decommissioned objects, you can use the following filter values:

DECOMMISSIONED_AS_REMOTE_API (Contract: C2): Decommissioned for Use as Remote API

To search for objects that themselves aren't released, but have a released successor, you can use the following filter values:

HAS_CLOUD_DVLPMNT_SUCCESSOR (Contract: C1, Visibility: Use in Cloud Development): Not Released, but Has Successor for Use in Cloud Development

HAS_KEY_USER_APPS_SUCCESSOR (Contract: C1, Visibility: Use in Key User Apps): Not Released, but Has Successor for Use in Key User Apps

In the Project Explorer, the ABAP Repository Tree does now appear as additional tree as part of the ABAP project, containing the development objects that were released as API for the selected types of use. If you've selected all release states, and there are no objects for a respective release state, it won't be visible in the ABAP Repository Tree.

Open ABAP Development Object Dialog
Click Ctrl + shift> to open the Open ABAP Development Object dialog.

Search for api: + release state. The filter API is being used to find CDS views (filter type: DDLS) with name pattern I_C that were released as APIs for use in Cloud Development (filter API: USE_IN_CLOUD_DEVELOPMENT).