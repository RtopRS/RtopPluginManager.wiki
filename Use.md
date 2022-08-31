This page contains all information on how to use RtopPluginManager.

# List of available commands

## Install command
**Flags**: -S --install
<br>
**Description**: This command allows to install plugins, to update plugin repositories and to update plugins.
<br>
**Sub-flags**:
* **--upgrade -d**<br>
    **Description**: This command allows to update all the plugins.<br>
    **Conflicts**: This command cannot be used with a list of plugins.<br>
    **Example**:<br>
    ```bash
    rtpm -Sd
    ```
* **--update -u**<br>\n\n
    **Description**: This command allows to update all the repositories of plugins.<br>
    **Examples**:
    * Simple update of repositories
        ```bash
        rtpm -Su
        ```
    * Updating repositories and plugins 
        ```bash
        rtpm -Sud
        ```