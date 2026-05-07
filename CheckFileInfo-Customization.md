# CheckFileInfo, CheckContainerInfo & CheckEcosystem customization

Customize WOPI responses by registering for events on your `WopiHostOptions`:

```csharp
builder.Services.Configure<WopiHostOptions>(options =>
{
    options.OnCheckFileInfo = async context =>
    {
        var fileInfo = await GetDefaultFileInfo(context);
        // Add custom properties
        fileInfo.CustomProperty = "CustomValue";
        return fileInfo;
    };

    options.OnCheckContainerInfo = async context =>
    {
        var containerInfo = await GetDefaultContainerInfo(context);
        // Add custom security properties
        containerInfo.CustomSecurityProperty = "CustomSecurityValue";
        return containerInfo;
    };

    // Override capability flags returned from GET /wopi/ecosystem.
    // Spec: SupportsContainers should match the value returned from CheckFileInfo.
    options.OnCheckEcosystem = context =>
    {
        context.CheckEcosystem.SupportsContainers = false;
        return Task.FromResult(context.CheckEcosystem);
    };
});
```

## See also

- [Extending WopiHost](Extending-WopiHost) — interfaces and the rest of the customization surface.
- [`WopiHost.Core` security](https://github.com/petrsvihlik/WopiHost/blob/master/src/WopiHost.Core/README.md#security) — token-level claims that drive `UserCan*` flags.
