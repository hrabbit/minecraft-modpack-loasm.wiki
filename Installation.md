At present, installation is still a little manual but does get the job done and auto-maintains packages and configs from the server and clients.

The installation relies on installing a vanilla installation of Minecraft using any means possible. 

My option of choice at present is PrismLauncher but your mileage may vary.

The Forge version required is currently listed in the [pack](https://github.com/hrabbit/minecraft-modpack-loasm/blob/7a1cd1f5d34e621c3566e5ad5ef38fc538dfbca8/forge/pack.toml#L12)

Once installed, follow the packwiz installer instructions located [here](https://packwiz.infra.link/tutorials/installing/packwiz-installer/), essentially, you download the latest version of packwiz-installer (called packwiz-installer-bootstrap.jar) and drop it into your instance directory.
The modify your startup command for Minecraft to pre-launch this java script, pointing at the served configuration.