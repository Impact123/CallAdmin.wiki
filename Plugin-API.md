# Plugin API

The plugin is build very modular, it has multiple forwards and natives you can use to interact with it.  
The idea behind this was to have an better overview of the existing code, thus making changes easier.  
Of course these features can be used by any other plugin, here are some examples.  

## Catching reports
Lets pretend you want to add another service to put informations to when an report was sent, for example send an email.  

    public CallAdmin_OnReportPost(client, target, const String:reason[])
    {
        // Send this data to an emailaddress
    }

## Catch client selection
Lets pretend you want to add immunity for admins, so they can't be selected within the client selection menu.  

	public Action:CallAdmin_OnDrawTarget(client, target)
	{
		// Nope
		if(CheckCommandAccess(target, "my_immunity_override", ADMFLAG_GENERIC, false))
		{
			return Plugin_Handled;
		}
		
		return Plugin_Continue;
	}

## Further reading
You can take a look at our `calladmin_test.sp` file to see some more examples (it doesn't cover all functions though).  
The best you can do is taking a look at our existing modules and see how we use the api, you should also take a look at the includefile.  
If you have questions, suggestions or critique you are invited to contact us!.