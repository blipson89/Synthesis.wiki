Starting with version 8, Synthesis allows for multiple generation configurations. Multiple configurations are useful if you want to have multiple models that are isolated from each other (such as for a multi-site solution). The first configuration, Default Configuration, is registered in the Synthesis.config file.

Additional configurations can be registered similarly to areas in MVC: you create a class that derives from `ConfigurationProviderConfiguration` (or `IProviderConfiguration` if feeling brave) and configure the providers as you wish. You can set what templates are generated, namespaces, field mappings - anything in a provider.

Here's an example configuration registration:

	public class SiteModelConfiguration : ConfigurationProviderConfiguration
	{
		private SiteModelConfiguration() 
        {
            Name = "Site Model";
        }

        public static void Register()
		{
			var configuration = new SiteModelConfiguration();
			ProviderResolver.RegisterConfiguration(configuration);
		}

		protected override IGeneratorParametersProvider LoadGeneratorParametersProviderFromConfig()
		{
			var siteIdentifier = Name.Replace(" ", string.Empty);

			// we call base here so the parameters begin as a copy of what's in global config (e.g. base classes, etc)
			var parameters = (ConfigurationGeneratorParametersProvider)base.LoadGeneratorParametersProviderFromConfig();

			parameters.InterfaceNamespace = "Foo.Sites.{0}.Models.Generated".FormatWith(siteIdentifier);
			parameters.InterfaceOutputPath = "~/Areas/{0}/Models/Generated/_Interfaces.cs".FormatWith(siteIdentifier);
			parameters.ItemNamespace = "Foo.Sites.{0}.Models.Generated.Concrete".FormatWith(siteIdentifier);
			parameters.ItemOutputPath = "~/Areas/{0}/Models/Generated/_Concrete.cs".FormatWith(siteIdentifier);
			parameters.TemplatePathRoot = "/sitecore/templates/Sites/{0}".FormatWith(Name);

			return parameters;
		}

		protected override ITemplateInputProvider LoadTemplateInputProviderFromConfig()
		{
			var templates = new ConfigurationTemplateInputProvider();
			templates.AddTemplatePath("/sitecore/Templates/Sites/{0}".FormatWith(Name));
			templates.AddTemplateExclusion("/sitecore/Templates/Sites/{0}/Components".FormatWith(Name));
			templates.AddTemplateExclusion("/sitecore/Templates/Sites/{0}/Folders".FormatWith(Name));
			templates.AddFieldExclusion("__*");

			return templates;
		}
	}

Then the configuration must be registered with Synthesis. The easiest way to do this is by using WebActivator to register it on application start:

    [assembly: PreApplicationStartMethod(typeof(SiteModelConfiguration), "Register")]

Now when you regenerate, both configurations are generated separately.