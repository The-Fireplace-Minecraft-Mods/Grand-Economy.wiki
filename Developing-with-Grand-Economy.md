## Using the Entrypoint
To use currency from Grand Economy and/or register your own currency, you'll want to use the entrypoint.

1. Create a class that implements `GrandEconomyEntrypoint`
2. Add whatever logic you want to in your `GrandEconomyEntrypoint`'s `init` function
3. Add your entrypoint class to the `grandeconomy` entrypoint in your `fabric.mod.json`

#### Example entrypoint
    "entrypoints": {
        "main": [
            ...
        ],
        "grandeconomy": [
            "your.package.YourImplementationClass"
        ]
    },