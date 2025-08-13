# Data Storage Format

This page details how MouseTracks stores its tracking data.

---

### File Format and Location

All tracking data for a specific profile is stored in a single file with the **`.mtk`** extension. These files are located in a `Profiles` subdirectory within your main application data folder.

The default locations are:
* **Windows:** `%APPDATA%\MouseTracks\Profiles\`
* **Linux:** `~/.local/share/MouseTracks/Profiles/`
* **macOS:** `~/Library/Application Support/MouseTracks/Profiles/`

Each **`.mtk`** file is a standard **`zip` archive**. You can rename a `.mtk` file to `.zip` and open it with any standard archive tool to inspect its contents.

---

### Inside the `.mtk` File

Inside the zip archive, the data is organized into a hierarchical folder structure.

* **`config.yaml`**: A **YAML** file containing the specific settings for this profile (e.g. whether mouse or keyboard tracking is enabled).
* **`metadata/`**: A folder containing simple text files with metadata about the profile, such as its name, timestamps, and ticks.
* **`data/`**: The main folder containing the raw tracking data, organised by input type.
    * **`mouse/`**: Contains mouse data.
        * `cursor/`: Holds data for mouse movement, split into `density`, `sequential`, and `speed` arrays.
        * `clicks/`: Holds data for mouse clicks, categorised by button number (e.g. `1` for left click) and type (`single`, `double`, `held`).
    * **`keyboard/`**: Contains keyboard data.
    * **`gamepad/`**: Contains gamepad data, organised by controller index.
    * **`network/`**: Contains network usage data.
* **`stats/`**: A folder containing daily summary statistics for various activities.

All of the arrays are either 1D or 2D and stored binary NumPy `.npy` files.

---

### Manual File Parsing

Here is a basic example of how an `mtk` file could be parsed in Python using just `numpy` and `pyyaml`:

```python
import zipfile
import numpy as np
import yaml

def parse_mtk_file(path_to_mtk_file):
    """Example function to open an .mtk file and extract some data."""
    with zipfile.ZipFile(path_to_mtk_file, 'r') as zf:
        # Read a metadata text file
        profile_name = zf.read('metadata/name').decode('utf-8')
        print(f"Profile Name: {profile_name}")

        # Load the profile's config file
        with zf.open('config.yaml') as config_file:
            profile_config = yaml.safe_load(config_file)
            print(f"Mouse Tracking Enabled: {profile_config['track_mouse']}")

        # Load a NumPy array (e.g. key presses)
        # Note: The file might not exist if no keys have been pressed.
        try:
            with zf.open('data/keyboard/pressed.npy') as npy_file:
                key_press_data = np.load(npy_file)
                print(f"Number of times A pressed: {key_press_data[ord('A')]}")
        except KeyError:
            print(f"Number of times A pressed: 0")

if __name__ == '__main__':
    parse_mtk_file(os.path.expandvars('%APPDATA%/MouseTracks/Profiles/desktop.mtk'))

