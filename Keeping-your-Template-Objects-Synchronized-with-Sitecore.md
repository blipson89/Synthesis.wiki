One of Synthesis’ most powerful capabilities is the ability to validate and self-update the generated Template Objects when changes occur in Sitecore. Synchronization checks may occur at application startup or on-demand. It’s also possible to have a project file get rebuilt automatically when a resynchronization has occurred, keeping your compiled code automatically up to date as well.

## Synchronizing on Application Start
Synthesis uses a .NET HTTP Module (see the installation section) to provide on-startup synchronization checks. These checks, and what to do with a desynchronization is found, are configured in the `App_Config/Synthesis.config` file. The comments in the config file explain the various options and their working. If you do not want to use on-startup synchronization checks, you may remove the HTTP Module safely from your Web.config.

## On-Demand Synchronization and Rebuild with the Control Panel
Synthesis uses a Sitecore pipeline processor to provide a simple “control panel.” By default this control panel may be accessed at `/synthesis.aspx` but you can customize the processor definition to change the URL. This control panel allows you to view a graphical version of the synchronization status and trigger a forced rebuild of the generated code whenever you want.

Note: if dynamic debug compilation is disabled, the option to rebuild the objects will be removed. This is because it is never a good idea to rebuild outside of a local development environment.

## How Synchronization Works
Synthesis knows if your templates are in sync with Sitecore’s templates by means of a signature value that changes with any significant modifications to the template. This signature value is added as an attribute to all generated interfaces (the interfaces are used because they represent the total set of templates including inherited templates). Then when a sync check is run the freshly generated signature of all Sitecore templates is compared to the signatures of the currently loaded interfaces.
