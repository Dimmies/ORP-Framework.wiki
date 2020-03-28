# Installing O:RP
1. Download the Latest release from [https://github.com/Dimmies/ORP-Framework/releases](Releases)
2. Extract the zip file to your packages folder in your server files
3. Add `"orp"` to your `server_config.json` file.
4. Import the `orp-sql.sql` file
5. Change `utils/database.lua` configuration.

# Installing Packages made for O:RP
**If the package's name starts with orp_ and AUTO_START_PACKAGES is enabled, it will start automatically!**

If package doesn't start with orp_ OR AUTO_START_PACKAGES is disabled:
1. Ensure you are starting `orp` package before other packages.
2. Add your package to your `server_config.json` file.