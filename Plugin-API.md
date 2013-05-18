# Plugin API

The plugin is build very modular, it has multiple forwards and natives you can use to interact with it.  
The idea behind this was to have an better overview of the existing code, thus making changes easier.  
Of course these features can be used by any other plugin, here are some examples.  

## Require as optional
Sometimes you want to have calladmin as a optional dependency, therefore the plugin registers a library you can check for.  
Here is an example.  

````
#include <sourcemod>

// This is important
#undef REQUIRE_PLUGIN
#include "calladmin"
#pragma semicolon 1


// We use this to check for the library
#define CALLADMIN_AVAILABLE()      (LibraryExists("calladmin"))


public OnPluginStart()
{
	if(CALLADMIN_AVAILABLE())
	{
		// Do something if the library exists
	}
}
````

If you want to know more about optional dependencies we suggest you take a read [here](http://wiki.alliedmods.net/Optional_Requirements_%28SourceMod_Scripting%29).  


## Backward compatibility
Because the plugin is very api-centric we might add or remove some natives from version to version.  
If your module wants to use a native added in v0.2.0 and the api-version is below that, your plugin will throw errors.  
Thus we suggest you check if a native exists prior using them, here is a example.  

````
public OnPluginStart()
{
	if(NativeExists("CallAdmin_GetHostIP"))
	{
		// Grad the hostip from calladmin
	}
}


stock NativeExists(const String:name[])
{
	return (GetFeatureStatus(FeatureType_Native, name) == FeatureStatus_Available);
}
````


## Catching reports
Lets pretend you want to add another service to put informations to when an report was sent, for example send an email.  

````
public CallAdmin_OnReportPost(client, target, const String:reason[])
{
	// Send this data to an email address
}
````

## Catch client selection
Lets pretend you want to add immunity for admins, so they can't be selected within the client selection menu.  

````
public Action:CallAdmin_OnDrawTarget(client, target)
{
	// Nope
	if(CheckCommandAccess(target, "my_immunity_override", ADMFLAG_GENERIC, false))
	{
		return Plugin_Handled;
	}
	
	return Plugin_Continue;
}
````

## Further reading
You can take a look at our `calladmin_test.sp` file to see some more examples (it doesn't cover all functions though).  
The best you can do is taking a look at our existing modules and see how we use the api, you should also take a look at the includefile.  
If you have questions, suggestions or critique you are invited to contact us!.