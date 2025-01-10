`SimSettings` is a singleton class in pFogSim. It handles the initialization and parsing of various simulation settings from XML files, including network configurations, application settings, and mobility models. The class ensures that all necessary parameters are correctly loaded and accessible for the simulation to run effectively.

1. **`public static SimSettings getInstance()`**

   Returns the singleton instance of the SimSettings class, ensuring that only one instance of the settings is used throughout the application.

2. **`public boolean initialize(String propertiesFile, String edgeDevicesFile, String applicationsFile, String linksFile)`**

   Initializes the simulation settings by loading configuration data from the specified settings file. This method parses the file and sets up various parameters required for the simulation, including network configurations, application settings, and mobility models. It ensures that all necessary settings are correctly loaded and ready for the simulation to run.</span>

3. **`public void parseLinksXML(String filePath)`**

   Parses the links XML element to extract and configure network link settings for the simulation. This method processes the provided XML document element, reading link definitions and their attributes to set up the network topology and link properties used in the simulation.

4. **`public int getRandomSeed()`**

   Returns and increments `RANDOM_SEED` to avoid multiple distributions with the same RNG.

5. **`public int nextSelectedNode()`**

   Returns the ID of the next selected node and increments the internal `currentSelection` counter.