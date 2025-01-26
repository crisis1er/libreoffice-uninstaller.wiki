Welcome to the libreoffice-uninstaller wiki!

🎯 **Purpose**

This guide provides a comprehensive, step-by-step process to remove LibreOffice from your OpenSUSE system with maximum safety and thoroughness.

🛡️ **Prerequisites**

* Operating System: OpenSUSE
* Required Access: Sudo privileges
* Recommended: Backup important documents before uninstallation

🔍 **Uninstallation Steps**

1. Remove LibreOffice Packages

Outcome:

    sudo zypper rm libreoffice* 

* Purpose: Removes all core LibreOffice packages
* Note: Wildcard * ensures comprehensive removal
* Safety: Prevents partial uninstallation

2. Remove LibObasis Packages

Outcome:

     sudo zypper rm libobasis*

* Purpose: Targets packages from official archives
* Scenario: Useful if installed via non-standard methods
* Optional: Safe to skip if unsure

3. **Delete Personal Configuration**

Outcome:

    rm -rf ~/.config/libreoffice

* Purpose: Removes user-specific settings
* Location: Cleans personal preferences and configurations
* Caution: Irreversible action - backup if needed

4. **Remove Associated Libraries**

🎯 **Purpose of Comprehensive Removal**

* Complete Cleanup: Removes all LibreOffice-related libraries
* Prevents Remnants: Ensures no partial dependencies remain
* System Optimization: Frees up system resources

⚠️ **Important Notes**

* Command includes ALL identified LibreOffice-related libraries
* Removes icon themes and branding packages
* Targets both core and peripheral components

💡 **Tip**
If any package is not found, the command will skip it without stopping the entire process.

`sudo zypper rm libabw libcdr libclucene-contribs-lib1 libclucene-core1 libclucene-shared1 libcmis libe-book libeot0 libepubgen libetonyek libexttextcat libfreehand libixion liblangtag1 libmspub libmwaw libmythes libnumbertext libnumbertext-data libodfgen liborcus libpagemaker libqxp librepository librevenge libserializer libstaroffice libvisio libwpd libwpg libwps libzmf libreoffice-icon-themes libreoffice-share-linker libreoffice-branding-openSUSE`

5. **Lock Package to Prevent Reinstallation**

* Purpose: Prevents automatic reinstallation
* Use Case: Useful for system maintenance
* Flexibility: Can be removed later if needed

Outcome:

    sudo zypper addlock libreoffice*

6. **Verify Remaining Packages**

Outcome:

    rpm -qa | grep libreoffice

**Purpose**: Checks for any remaining LibreOffice packages

> Empty result = Complete removal

> Packages listed = Manual cleanup required

7. **Check Current Package Locks**

Outcome:

    zypper locks

* Purpose: Displays current package locks
* Verification: Confirms LibreOffice lock status

⚠️ Important Warnings

* Backup: Always backup important documents before uninstallation
* Careful Execution: Review each step before proceeding
* System Specific: Commands may vary slightly between OpenSUSE versions

🆘 ****Troubleshooting****

* If a command fails, note the error message
* Consult OpenSUSE documentation or community forums
* Consider system-specific variations

🔄 **Reversal Option**
If you change your mind:

* Remove package locks

Outcome:

    sudo zypper rl libreoffice*
 
* Reinstall LibreOffice using sudo zypper install libreoffice

