This page contains all information on how to use RtopPluginManager.

# List of available commands

## Install command
**Flags**: -S --install<br>
**Description**: This command allows to install plugins, to update plugin repositories and to update plugins.<br>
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

## Search command<br>
**Flags**: -Q --search<br>
**Description**: This command allows you to search for a plugin by its name in all the repositories of downloaded plugins.<br>
**Arguments**: You can fill in a list of plugins to search.<br>
**Example**:<br>
```bash
rtpm -Q some another plugin
```

## Uninstall command<br>
**Flags**: -U --uninstall<br>
**Description**: This command allows you to uninstall one or several plugins.<br>
**Arguments**: You can fill in a list of plugins to uninstall.<br>
**Example**:<br>
```bash
rtpm -U some another plugin
```

## Add repository command<br>
**Flags**: -A --add-repository<br>
**Description**: This command allows you to add custom Rtop plugin repository.<br>
**Argument**: A repository URL.<br>
**Example**:<br>
```bash
rtpm -A "https://github.com/RtopRS/PluginsRepository"
```

## Remove repository command<br>
**Flags**: -R --remove-repository<br>
**Description**: This command allows you to remove custom Rtop plugin repository.<br>
**Argument**: A repository URL.<br>
**Example**:<br>
```bash
rtpm -R "https://github.com/RtopRS/PluginsRepository"
```

## Infos command
**Flags**: -I --infos<br>
**Description**: This command allows to get some information about plugin or repository.<br>
**Sub-flags**:
* **--repository -r**<br>
    **Description**: This command allows to get some information about a repository.<br>
    **Note**: This flag can be associated with the `-a` flag to list all repositories present.<br>
    **Example**:<br>
    * Get information about Rtop official repository
        ```bash
        rtpm -Ir rtop
        ```
    * List installed repositories
        ```bash
        rtpm -Ira
        ```
* **--plugin -p**<br>
    **Description**: This command allows to get some information about a plugin.<br>
    **Note**: This flag can be associated with the `-a` flag to list all plugins present.<br>
    **Example**:
    * Get information about some plugins
        ```bash
        rtpm -Ip some plugin
        ```
    * List installed plugins
        ```bash
        rtpm -Ipa
        ```
