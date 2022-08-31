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
* **--update -u**<br>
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
* **Arguments**<br>
        **Description**: You can fill in a list of plugins you want to install.<br>
        **Note**: By using the `--unsecure-git-url` or `-z` flag, you can set the URL of a git repository that contains a single plugin to install it.<br>
    **Examples**:
    * Install some plugins
        ```bash
        rtpm -S some another plugin
        ```
    * Updating repositories and install plugins
        ```bash
        rtpm -Su some another plugin
        ```
    * Use of flag `--unsecure-git-url`
        ```bash
        rtpm -Sz "https://github.com/RtopRS/PluginTemplate.git"
        ```