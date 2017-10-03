All the handlers and error handlers are built out using an object builder. This builder implements the interface ```IObjectBuilder```. By default, JungleQueue ships using a very simple builder that uses the default constructor.

# SimpleObjectBuilder
This is the ObjectBuilder that ships with JungleQueue. This builder only supports handler classes that have a default constructor.
```C#
return QueueBuilder.Create(...).WithSimpleObjectBuilder()...
```

# StructureMap
To use the StructureMap builder, install the nuget package JungleQueue.StructureMap.  
During the configuration of the queue, call ```.WithStructureMapObjectBuilder()```. This extension method is also overloaded to support passing in your own container.
```C#
return QueueBuilder.Create(...).WithStructureMapObjectBuilder()... // Create a private container
IContainer container = new Container();
return QueueBuilder.Create(...).WithStructureMapObjectBuilder(container)... // Build using the passed in container
```

# Implementing your own builder
To use a different builder, such as Ninject. You need to create a class that implements the ```IObjectBuilder``` interface. Once this is built, you can use a method like the following to set it.
```C#
public static IConfigureMessageSerializer WithObjectBuilder(this IConfigureObjectBuilder configuration)
{
    configuration.ObjectBuilder = new CreateYourBuilder();
    return configuration as IConfigureMessageSerializer;
}
```