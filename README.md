# Savant Home Assistant Proxy

Based on Benumc repo.

This is a simple TCP proxy that allows your Savant system to communicate with Home Assistant.

## Installation Instructions

### Prerequisites
1. **Home Assistant** installed and running.
2. **Savant** system setup.
3. Basic understanding of Home Assistant add-ons and Savant profiles.

### Step 1: Add the Add-on Repository to Home Assistant
1. Open Home Assistant.
2. Go to **Supervisor** > **Add-on Store**.
3. Click the **three-dot menu** in the top right corner and select **Repositories**.
4. Paste the repository URL:
5. Click **Add**, then find and install the "Savant Home Assistant Proxy" add-on from the list.

### Step 2: Configure the Add-on
1. After installing the add-on, click **Start** to run it.
2. Follow any configuration instructions provided within the add-on settings.

### Step 3: Download and Import the Savant Profile
1. Download the `hass_savant.xml` file from the repository, in `Savant Profiles/componentProfiles/hass_savant.xml`.
2. Import this profile into your Savant system’s blueprint:
- Go to your Savant System’s **Blueprint Manager**.
- Add the `Hass Savant` profile to your configuration.

### Step 4: Configure the Ethernet Connection
1. Set up the **Ethernet connection** between your Savant system and your network.
2. In the **Savant profile settings**, specify the IP address of your Home Assistant instance so the two systems can communicate.
- You can find your Home Assistant IP address in the **Supervisor** > **System** > **IP Address** section.
- If connecting locally, you may be able to use homeassistant.local instead of the ip address.

### Step 5: Add Devices and Entity IDs
1. In the Savant system, go to the desired data tables where you want to integrate devices with Home Assistant.
2. Add the appropriate devices and link them to Home Assistant entities.

#### Finding Entity IDs in Home Assistant:
- Go to **Settings** > **Devices & Services** > **Entities** in Home Assistant.
- Use the search function to locate the specific device entities you want to link with your Savant system.
- Copy the **Entity ID** of the device (e.g., `light.living_room_lamp`) and enter it in the Savant data table **with the dot replaced by two underscores**: `light__living_room_lamp`.
  - Savant scenes keep only what follows the last dot of a state name, so a load addressed `light.living_room_lamp` is silently dropped from scenes.
  - The proxy (2.3.59 and later) turns the first `__` back into a dot for Home Assistant, and sends feedback under the Savant name.
  - Addresses with a dot still work for control and feedback, but not in scenes.
  - Use the same form everywhere for a given entity.

### Step 6: Verify the Integration
Once you have set up the Ethernet connection and added the entity IDs, test the system to ensure that your Savant system is communicating correctly with Home Assistant.

---

For more details and troubleshooting, please refer to the official documentation or open an issue in this repository.

## Credits

This add-on is based on the work of [benumc](https://github.com/benumc) on [savant_home_assistant_proxy_2](https://github.com/benumc/savant_home_assistant_proxy_2).
