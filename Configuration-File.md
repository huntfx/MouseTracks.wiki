Until a user interface is added, `config.ini` is where all the options are edited.

## [Main]
### Language

_Type: str_

Set which language files to use. It uses locales, so for example, `en_GB` is for England, and `en_US` is for America. Each file can have its own content or contain a link to another file.

The locale of your region will be chosen upon creation of the config, but if the file doesn't exist, the default option of `en_GB` will be used instead.

---

## [Paths]

Any environment variables may be used in paths, such as the Windows ones of `%APPDATA%` and `%PROGRAMDATA%`. For convenience, `%DOCUMENTS%` has been added as a custom option and is used by default, as the script may otherwise fail if put in an unwritable location.

### AppList

_Type: str_

Set where AppList.txt is stored. This is best left as default as it will be with the config and you may wish to add custom options. 

Please get in touch if it is missing something, as it can be added to the master list for everyone to use.

### Data

_Type: str_

Set where the data files are stored. Again, best left as default, though if there is a lack of space, it can be moved to another drive.

---

## [Internet]

### Enable

_Type: bool_

Set if the application is allowed to access the internet.

Only a very small amount of data is used, so it shouldn't affect anyone on a metered connection. It is currently limited to updating AppList.txt from the master file, and periodically sending an update to analytics.

### UpdateApplications

_Type: int_

Choose the minimum amount of time in minutes before `AppList.txt` will update from the internet.

Setting the value to 0 will disable it.

---

## [Save]

### Frequency

_Type: int_

Set how often the script should attempt to save the data. It is quite a processing heavy operation, so setting it too often will cause unnecessary CPU usage. This doesn't affect saving when switching profiles.

### MaximumAttemptsNormal

_Type: int_

Sometimes the save may fail if the file has been locked by something, so this determines how many times to retry before giving up and continuing.

### MaximumAttemptsSwitch

_Type: int_

Failing a save normally isn't a huge problem, but when switching profiles, all the recorded data since the last save will be lost if it isn't saved. This option can give a much larger time frame for the file to complete the save process before the new profile is loaded.

### WaitAfterFail

_Type: int_

If the file is locked, trying to save 5 times at once won't do much. This puts a wait between each attempt.

---

## [GenerateImages]

### AllowedCores

_Type: int_

Set how many CPU cores to use when generating the images (only works on certain parts).

Choosing `0` will use all available cores, a positive number will use that amount of cores, and a negative number will use all but that amount of cores.

Here are some examples for an 8 core PC:

    0 = 8 cores
    1 = 1 core
    7 = 7 cores
    -1 = 7 cores

### FileType

_Type: str_

Set which image format is used when saving. For the highest quality use `png`, or for smaller files use `jpg`.

### HighPrecision

_Type: bool_

Enabling this will result in more detailed images at the cost of processing time.

To generate the images, all the maps at different resolutions need to be merged together. This can be done quite easily once the maps have been scaled to a constant size. Upscaling a resolution by an unusual amount can introduce jagged edges, so this option doubles the upscale amount to minimise the issue.

For the keyboard, it simply sets the multiplier to minimum of 4, which does actually result in a larger image.

### OutputResolutionX | OutputResolutionY

_Type: int_

Set what resolution to save the final image as.