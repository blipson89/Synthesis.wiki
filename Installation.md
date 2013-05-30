### Via NuGet

The simplest way to install Synthesis is via NuGet. Simply click install, then go review the App_Config/Synthesis.config and make any changes you wish to before doing your first generation.

### Manual Installation

Manual installation of Synthesis is designed to be as self-contained as possible, and is therefore quite easy to install. Copy one configuration file, one assembly, and (optionally) register a HttpHandler and HttpModule and you’re done. It doesn’t scatter files all over your Sitecore installation, and it needs not a single item created in Sitecore to do its job. To install Synthesis:
* Copy Synthesis.config to your site’s App_Config/Include folder
* Copy Synthesis.dll to your site’s /bin folder or add a reference to it on your web project in Visual Studio
* Register the Synthesis HttpModule in your Web.config file. If you don’t want to take advantage of automatic synchronization checks on startup, you do not need to register this module. Register the module last among the existing modules by adding the following line: `<add type="Synthesis.AutoSyncModule, Synthesis" name="Synthesis"/>`

    You will want to add this line in two places:
    * Under configuration/system.webServer/modules (IIS7+, integrated pipeline)
    * Under configuration/system.web/httpModules (IIS6/IIS7 classic pipeline)
* Register the Synthesis HttpHandler in your Web.config file. If you don’t want to use the Synthesis control panel, you do not need to register this handler. Register the handler first among the existing handlers. You will want to register the handler in two places:
   * Under configuration/system.webServer/handlers (IIS7+, integrated pipeline):
`<add name="Synthesis" path="synthesis.axd" verb="GET" type="Synthesis.HttpHandler, Synthesis"/>`
    * Under configuration/system.web/httpHandlers (IIS6/IIS7 classic pipeline)  
`<add verb="GET" path="synthesis.axd" type="Synthesis.HttpHandler, Synthesis" />`
* That’s it – you’re done. You’ll probably want to [read the next section about configuration](/kamsar/Synthesis/wiki/Configuration) though, as the default configuration will work but may not be how you want it.

NOTE: the HTTP handler may be eliminated in a future release in favor of a Sitecore admin application.
