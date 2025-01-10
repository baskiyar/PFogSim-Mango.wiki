`public static SimSettings getInstance()`
$${\color{blue}\text{Returns the singleton instance of the SimSettings class, ensuring that only one instance of the settings is used throughout the application.}}$$

`public boolean initialize(String propertiesFile, String edgeDevicesFile, String applicationsFile, String linksFile)`
$${\color{blue}\text{Initializes the simulation settings by loading configuration data from the specified settings file. This method parses the file and sets up various parameters required for the simulation, including network configurations, application settings, and mobility models. It ensures that all necessary settings are correctly loaded and ready for the simulation to run.}}$$