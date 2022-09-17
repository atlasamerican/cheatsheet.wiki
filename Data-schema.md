cheatsheet's YAML data files come in three types:

- Single command

    Example:

    ```txt
    name: dnf
    description: Update the system
    example: dnf upgrade
    section: Package management
    filters: [rpm]
    ```

    Schema:

    ```txt
    name: string
    description: string
    example: string (optional)
    section: string
    filters: list of strings (optional)
    ```

- Multiple commands

    Example:

    ```txt
    section: Package management

    commands:
      - name: dnf
        description: Update the system
        example: dnf upgrade
        filters: [rpm]
      - name: pacman
        description: Update the system
        example: pacman -Syu
        filters: [pacman]
    ```

    Schema:

    ```txt
    section: string (optional)

    commands: list of Single commands as defined above
    ```

- Filters

    Example:

    ```txt
    rpm:
      os: linux
      distros: [fedora, almalinux]

    pacman:
      os: linux
      distros: [arch]
    ```

    Schema:

    ```txt
    <filter name>:
      os: string
      distros: list of strings

    <filter name>...
    ```

    The `os` value must be one that Go can detect at runtime.
    See [this list of possible values][goos].

    [goos]: https://gist.github.com/asukakenji/f15ba7e588ac42795f421b48b8aede63#goos-values

    The `distros` value should contain strings as given in the `ID=` field of
    the `/etc/os-release` file shipped by your distro.