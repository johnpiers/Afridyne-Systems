---
caption:
  figure:
    enable: false
  table:
    enable: false
  custom:
    enable: false


icon: octicons/markdown-16
---

![](imgs/20251228-161316.png){: style="display: block; margin: 0 auto"}
<H1 style="text-align: center;">Various Markdown / HTML</H1>


Nearly all Markdown applications support the basic syntax outlined in the original Markdown design document. There are minor variations and discrepancies between Markdown processors — those are noted inline wherever possible.

---

!!! pied-piper "Install uv"
    === "macOS and Linux"
        ```shell
        $ curl -LsSf astral.sh | sh
        ```
    === "Windows" 
        ```powershell
        PS> powershell -ExecutionPolicy ByPass -c "irm astral.sh | iex"
        ```

!!! pied-piper "Install Mercurial"
    === "Debian/Ubuntu"
        ```bash
        apt install mercurial
        ```

    === "Fedora"
        ```bash
        dnf install mercurial
        ```

    === "Arch Linux"
        ```bash
        pacman -S mercurial
        ```

    === "Gentoo"
        ```bash
        emerge mercurial
        ```

    === "macOS (Homebrew)"
        ```bash
        brew install mercurial
        ```

    === "FreeBSD"
        Binary packages can be installed using `pkg`:

        ```bash
        pkg install mercurial
        ```

        Alternatively, you can install from source via the ports collection:

        ```bash
        cd /usr/ports/devel/mercurial
        make install
        ```

    === "Windows (Mercurial)"
        Using the `winget` package manager:

        ```bash
        winget install Mercurial.Mercurial -e
        ```

        Or download from the list of [binary releases](https://www.mercurial-scm.org).

    === "Windows (TortoiseHg)"
        Using the `winget` package manager:

        ```bash
        winget install TortoiseHg.TortoiseHg -e
        ```

        Or download from the list of [binary releases](https://mercurial-book.readthedocs.io/en/latest/working-together/collab.html?highlight=windows+tortoisehg).
        

!!! tip "Tip"

    - Format and beautify markdown online for free. Fix syntax errors, standardize formatting, and lint [markdown](https://markdownlivepreview.dev/tools/markdown-formatter) files with professional Prettier integration.
    
    - Perfect for clean, consistent markdown.
    
---

!!! abstract " Note"

    - Packages often have [optional dependencies](https://wiki.archlinux.org/title/PKGBUILD#optdepends) which are packages that provide additional functionality to the application but not strictly required for running it. When installing a package, <i>pacman</i> will list a package's optional dependencies, but they will not be found in <code>pacman.log</code>. Use the [#Querying package databases](https://wiki.archlinux.org/title/Pacman#Querying_package_databases) command to view the optional dependencies of a package.
    
    - When installing a package which you require only as a (optional) dependency of some other package (i.e. not required by you explicitly), it is recommended to use the <code>--asdeps</code> option. For details, see the [#Installation reason](https://wiki.archlinux.org/title/Pacman#Installation_reason) section.
    

---

!!! tip "Tip"

    When there are multiple candidates, the list of choices presented will sort first by [repositories](https://wiki.archlinux.org/title/Repository) in the order they appear in <code>pacman.conf</code>, then alphabetically when multiple results exist from the same repository.
    

---

???+warning "Warning"

    - The Docker container is intended for local previewing purposes only and is not suitable for deployment.
    
    - This is because the web server used by MkDocs for live previews is not designed for production use and may have security vulnerabilities.
    

---

!!! quote "Danger"

    If the ESP is not mounted to `/boot`, make sure to not rely on the [systemd automount mechanism](https://wiki.archlinux.org/title/Fstab#Automount_with_systemd "Fstab") (including that of [systemd-gpt-auto-generator](https://wiki.archlinux.org/title/Systemd#GPT_partition_automounting "Systemd")) during kernel upgrades. Always mount it manually prior to any system or kernel update, otherwise you may not be able to mount it after the update, locking you in the currently running kernel with no ability to update the copy of kernel on the ESP.

    Alternatively [preload the required kernel modules on boot](https://wiki.archlinux.org/title/Kernel_module#systemd "Kernel module"), e.g.:

    ```text {.no-copy .no-style}
    /etc/modules-load.d/vfat.conf
    ```

    ---

    ```text {.no-copy .no-style}
    vfat
    nls_cp437
    nls_ascii
    ```

!!! note
    Some text.

    ```bash
    echo "some code"
    ```


---
> ⚠️ **Warning:**
>  *Users are expected to follow the guidance in the* [System maintenance#Upgrading the system](https://wiki.archlinux.org/title/System_maintenance#Upgrading_the_system) *section to upgrade their systems regularly and not blindly run the following command.*
>  *Arch only supports full system upgrades.* See [System maintenance#Partial upgrades are unsupported](https://wiki.archlinux.org/title/System_maintenance#Partial_upgrades_are_unsupported) and [#Installing packages](https://wiki.archlinux.org/title/Pacman#Installing_packages) for details.

---

> 📝 **Note:**
> *Pacman* will not remove configurations that the application itself creates (for example "dotfiles" in the home directory).
---

> You can [enable/start](https://wiki.archlinux.org/title/Enable/start) the `pacman-filesdb-refresh.timer` (provided within the [pacman-contrib](https://archlinux.org/packages/?name=pacman-contrib) package to refresh *pacman* files database weekly.

---

!!! tip "Tip"

    If [<i>dracut</i>](https://wiki.archlinux.org/title/Dracut) works on your machine <b>after you test it</b>, you can [uninstall](https://wiki.archlinux.org/title/Uninstall) | [mkinitcpio](https://archlinux.org/packages/core/any/mkinitcpio/). [Package](https://archlinux.org/packages/extra/x86_64/dracut/) in extra repository on Archlinux.
    

---

!!! note "📝 To generate an initramfs for the running kernel::"

    ```bash
    # dracut --add-confdir no-network /boot/initramfs-linux.img
    ```
    
    ---
    
    
    - In some cases, especially when installing a system for the first time, the above command will not work. Use the following:
    
    ```bash
    $ dracut -f --regenerate-all
    ```
    
---

!!! abstract "Note"

    - Packages often have [optional dependencies](https://wiki.archlinux.org/title/PKGBUILD#optdepends) which are packages that provide additional functionality to the application but not strictly required for running it. When installing a package, <i>pacman</i> will list a package's optional dependencies, but they will not be found in <code>pacman.log</code>. Use the [#Querying package databases](https://wiki.archlinux.org/title/Pacman#Querying_package_databases) command to view the optional dependencies of a package.
    
    - When installing a package which you require only as a (optional) dependency of some other package (i.e. not required by you explicitly), it is recommended to use the <code>--asdeps</code> option.
    
    - For details, see the [#Installation reason](https://wiki.archlinux.org/title/Pacman#Installation_reason) section.
    
    
---

!!! tip "Tip"

    When there are multiple candidates, the list of choices presented will sort first by [repositories](https://wiki.archlinux.org/title/Repository) in the order they appear in <code>pacman.conf</code>, then alphabetically when multiple results exist from the same repository.
    

---

???+ warning "Warning"

    - The Docker container is intended for local previewing purposes only and is not suitable for deployment.
    
    - This is because the web server used by MkDocs for live previews is not designed for production use and may have security vulnerabilities.
    
---

!!! pied-piper "Pied Piper"

    ``` markdown title="The last 3 special directories."


     NB: The last 3 special directories (last, week and month) which links
     repectively to the last synced repository, to the last Monday and to the first of
     the current month.
    ```
---

!!! note "Note"

    If the ESP is not mounted to `/boot`, make sure to not rely on the [systemd automount mechanism](https://wiki.archlinux.org/title/Fstab#Automount_with_systemd Fstab) (including that of [systemd-gpt-auto-generator](https://wiki.archlinux.org/title/Systemd#GPT_partition_automounting Systemd)) during kernel upgrades. Always mount it manually prior to any system or kernel update, otherwise you may not be able to mount it after the update, locking you in the currently running kernel with no ability to update the copy of kernel on the ESP.

    Alternatively [preload the required kernel modules on boot](https://wiki.archlinux.org/title/Kernel_module#systemd Kernel module), e.g.:

    ```text {.no-copy .no-style}
    /etc/modules-load.d/vfat.conf
    ```

    ---

    ```text {.no-copy .no-style}
    vfat
    nls_cp437
    nls_ascii
    ```

---

!!! note "Note"

    <h5>alert alert-info</h5>
    
    Several drivers has been removed from the main branch, and now live on in the [Amber](https://docs.mesa3d.org/amber.html) branch where they are community maintained and only receive critical fixes.
    
    
???+ question "Recommended: [configuration validation and auto-complete](https://x.com/squidfunk/status/1487746003692400642)"

    In order to minimize friction and maximize productivity, Material for MkDocs provides its own [`schema.json`](https://github.com/squidfunk/mkdocs-material/blob/master/docs/schema.json) for `mkdocs.yml`. If your editor supports YAML schema validation, it's definitely recommended to set it up:

    === "Visual Studio Code"

        1. Install [`vscode-yaml`](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) for YAML language support.
        2. Add the schema under the `yaml.schemas` key in your user or workspace [`settings.json`](https://code.visualstudio.com/docs/getstarted/settings):

           ```json
           {
             "yaml.schemas": {
               "https://squidfunk.github.io/mkdocs-material/schema.json": "mkdocs.yml"
             },
             "yaml.customTags": [ 
               "!ENV scalar",
               "!ENV sequence",
               "!relative scalar",
               "tag:yaml.org,2002:python/name:material.extensions.emoji.to_svg",
               "tag:yaml.org,2002:python/name:material.extensions.emoji.twemoji",
               "tag:yaml.org,2002:python/object/apply:pymdownx.superfences.fence_code_format",
               "tag:yaml.org,2002:python/object/apply:pymdownx.slugs.slugify mapping"
             ]
           }
           ```

    === "Other"

        1. Ensure your editor of choice has support for YAML schema validation.
        2. Add the following lines at the top of `mkdocs.yml`:

           ```yaml
           # yaml-language-server: $schema=https://squidfunk.github.io/mkdocs-material/schema.json
           ```
  
---

???+ question "How to add plugins to the Docker image?"

    Material for MkDocs only bundles selected plugins in order to keep the size of the official image small. If the plugin you want to use is not included, you can add them easily:

    === "Material for MkDocs"

        Create a `Dockerfile` and extend the official image:

        ```Dockerfile title="Dockerfile"
        FROM squidfunk/mkdocs-material
        RUN pip install mkdocs-macros-plugin
        RUN pip install mkdocs-glightbox
        ```

    === "Insiders"

        Clone or fork the Insiders repository, and create a file called `user-requirements.txt` in the root of the repository. Then, add the plugins that should be installed to the file, e.g.:

        ```text title="user-requirements.txt"
        mkdocs-macros-plugin
        mkdocs-glightbox
        ```

    Next, build the image with the following command:

    ```bash
    docker build -t squidfunk/mkdocs-material .
    ```

    The new image will have additional packages installed and can be used exactly like the official image.

---

???+ question "Change The Colour Palette"

    - If you intend to change the entire colour palette of the bar, all you have to do is create a new colour palette and paste it in the config.

    - No need to change individual colours of all modules and sub-items.
    

??? question "Change The Colour Palette"

    - If you intend to change the entire colour palette of the bar, all you have to do is create a new colour palette and paste it in the config.

    - No need to change individual colours of all modules and sub-items.
    

---

!!! pied-piper "Note"

    To activate Python virtual environment on [Windows](http://www.w3.org/2000/svg" viewBox="0 0 24 24") Type <code>.\venv\Scripts\activate</code> instead.
    
    
    ---
    
    To check Python location on [Windows](http://www.w3.org/2000/svg" viewBox="0 0 24 24" ) Type<code>where python</code> instead on the command prompt or Powershell terminal
    
    
---

!!! example "Change the background color"

    To change the background color to an attention-grabbing hot pink, you might add:

    ```yaml title="config.yml"
    plugins:
      - social:
          cards_layout_options:
            background_color: "#ff1493"
    ```

---

!!! example "Social cards for event pages"

    First, create a directory in your `docs` directory to hold the event pages:

    ```text title="Terminal"
    $ mkdir docs/events
    ```

    Then, add a file `.meta.yml` inside this new directory with settings for the page icon and a hot pink background color that will stand out on social media. Note that you can override the background image by setting it to `null` here since it is not visible anyway because of the opaque coloring.

    ```yaml title=".meta.yml"
    ---
    icon: material/calendar-plus
    social:
      cards_layout_options:
        background_image: null
        background_color: "#ff1493"
    ---
    ```

    Now add a page within the `docs/events` directory. It does not need to have any special content, just a top level header.

    To turn on the `default/variant` layout in `mkdocs.yml`, add the `cards_layout` option and also add the meta plugin:

    ```yaml title="mkdocs.yml"
    plugins:
      - meta
      - social:
          cards_layout: default/variant
    ```

    After running `mkdocs build`, you can see that the social card at `site/assets/images/social/events/index.png` features the page icon.

---

!!! abstarct "Built-in plugins not working after upgrade?"

    - Built-in plugins not working after upgrade? If one of the built-in plugins (search or tags) doesn't work anymore without any apparent error or cause, it is very likely related to custom overrides.
    
    - [MkDocs 1.4.1](https://github.com/mkdocs/mkdocs/releases/tag/1.4.1) and above allow themes to namespace built-in plugins, which Material for MkDocs 9 now does in order to allow authors to use third-party plugins with the same name as built-in plugins.
    
    - Search your overrides for ["in config.plugins"](https://github.com/squidfunk/mkdocs-material/search?q=%22in+config.plugins%22)  and add the <code>material/</code> namespace. Affected partials:
    
    - [content.html](https://github.com/squidfunk/mkdocs-material/blob/master/src/templates/partials/content.html")
    
    - [header.html](https://github.com/squidfunk/mkdocs-material/blob/master/src/templates/partials/header.html)
    
---

!!! danger "Warning"

    This operation is recursive, and must be used with care since it can remove many potentially needed packages. <pre># pacman -Rsc <i>package_name</i> 
    

<div class="isolated-table-container" markdown="1">

| Action | Command | Note |
|:-------|:--------|:-----|
| **Analyzing the system state.** | | |
| **Show system status.** | `systemctl status` | JohnAMD State: Running. Units: Loaded. |
| **List running.** units | `systemctl` or `systemctl list-units` | |
| **List failed.** units | `systemctl --failed` | |
| **List installed.** unit files<sup>1</sup>. | `systemctl list-unit-files` | |
| **Show process status.** for a PID | `systemctl status *pid*` | [Cgroup slice](https://wiki.archlinux.org/title/Cgroups "Cgroups"), memory and parent |

| **Checking the unit status.** | | |
|:-------|:--------|:-----|
| **Show a manual page** Associated with a unit. | `systemctl help *unit*` | As supported by the unit. |
| **Status** of a unit. | `systemctl status *unit*` | Including whether it is running or not. |
| **Check** whether a unit is enabled. | `systemctl is-enabled *unit*` | |

| **Start, restart, reload unit** | | |
|:-------|:--------|:-----|
| **Start** a unit immediately. | `systemctl start *unit*` as root | |
| **Stop** a unit immediately. | `systemctl stop *unit*` as root | |
| **Restart** a unit. | `systemctl restart *unit*` as root | |
| **Reload** a unit and its configuration. | `systemctl reload *unit*` as root | |
| **Reload systemd manager** configuration.<sup>2</sup> | `systemctl daemon-reload` as root | scan for new or changed units |

| Enabling a unit. | | |
|:-------|:--------|:-----|
| **Enable** a unit to start automatically at boot. | `systemctl enable *unit*` as root | |
| **Enable** a unit to start automatically at boot and **start** it immediately. | `systemctl enable --now *unit*` as root | |
| **Disable** a unit to no longer start at boot. | `systemctl disable *unit*` as root | |
| **Reenable** a unit<sup>3</sup>. | `systemctl reenable *unit*` as root | i.e. disable and enable anew |

| Masking a unit. | | |
|:-------|:--------|:-----|
| **Mask** a unit to make it impossible to start<sup>4</sup>. | `systemctl mask *unit*` as root | |
| **Unmask** a unit. | `systemctl unmask *unit*` as root | Unmask a unit to make it start |

</div>



---

???tip "A Forest Green Background."

    • For a forest green background, selecting a border color that ensures high contrast and readability in both light and dark modes is essential. In dark mode, a light gray or off-white border, such as #F0F0F0, can provide sufficient contrast against a forest green background like #3E5641, enhancing visual separation without overwhelming the design.
    
    • This approach maintains clarity and aligns with best practices for dark mode color schemes, where subtle borders or shadows are recommended to define elements.
    
    • In light mode, a slightly darker shade of gray or a muted neutral tone, such as #D0D0D0, works well as a border color to contrast with the forest green background while avoiding visual fatigue. This ensures that the border remains visible and functional across both modes.
    
    • For consistency and dynamic adaptation, consider defining these colors as paired values in your design system—using a dynamic color provider that automatically adjusts the border color based on the current mode. This ensures the border remains legible and aesthetically appropriate regardless of the user’s selected theme.
    


---

####For Web Development (CSS/JavaScript)  

The most robust approach uses CSS variables to define colors and a media query to switch those variables based on the user's system preference or a manual toggle.

---

1\. Using CSS and the prefers-color-scheme media query This method respects the user's operating system setting automatically.

**CSS:** 

!!! pied-piper "CSS"

    ```markdown title="• Define variables for different modes."
    /* Define variables for light mode first (default) */
    :root {
      --border-color: #000000; /* Black border for light mode */
      --background-color: #ffffff;
      color-scheme: light dark; /* Informs the user agent about supported schemes */
    }
    
    /* Override variables for dark mode */
    @media (prefers-color-scheme: dark) {
      :root {
        --border-color: #ffffff; /* White border for dark mode */
        --background-color: #121212;
      }
    }
    
    /* Apply the variable to an element */
    .my-element {
      border: 2px solid var(--border-color);
      background-color: var(--background-color);
      padding: 1rem;
    }
    ```
    
    ---
    
    
    - Include the `<meta name="color-scheme" content="light dark">` tag in your HTML's `<head>` to prevent flashes of unstyled content on page load.
    

---

2\. Using the `light-dark()` CSS function 

A newer CSS function, `light-dark()`, provides complete control over light and dark mode colors in one declaration. This also requires the `color-scheme` property to be set on the `:root` element. 

CSS:

!!! pied-piper "CSS Function"

    ```markdown title="• A newer CSS function."
    :root {
      color-scheme: light dark;
    }
    
    .my-element {
    /* First value for light mode, second for dark mode */
      border: 2px solid light-dark(#000000, #ffffff);
    }
    ```
    
---

3\. Combining with JavaScript for a manual toggle 

If you want to allow users to manually switch modes, use JavaScript to add a class to the `<body>` tag and define the dark mode styles under that class. 

CSS:

!!! warning "CSS, manually switching modes"

    ```markdown title="• Combining with JavaScript for a manual toggle."
    :root {
      --border-color: #000000;
    }
    
    body.dark-mode {
      --border-color: #ffffff; /* Override the variable for manual dark mode */
    }
    
    .my-element {
      border: 2px solid var(--border-color);
    }
    ```
    
---

 JavaScript:
 
!!! warning "JavaScript manually switching modes"
 
    ```markdown title="• Manually switching modes."
    // Function to toggle the dark-mode class on the body
    function toggleDarkMode() {
      document.body.classList.toggle('dark-mode');
    }
    
    // Example button click handler (assuming a button with id="theme-toggle")
    document.getElementById('theme-toggle').addEventListener('click', toggleDarkMode);
    
    // Optionally, detect the initial system preference
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)');
    if (prefersDark.matches) {
      document.body.classList.add('dark-mode');
    }
    ```
    
---

html:

??? pied-piper "HTML Source Code"

    ```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Dynamic Color Provider</title>
        <style>
            /* Define CSS variables for light mode (default) */
            :root {
                --background-color: #ffffff;
                --text-color: #000000;
                --border-color: #000000; /* Default border color */
            }

            /* Define CSS variables for dark mode */
            body.dark-mode {
                --background-color: #1a1a1a;
                --text-color: #ffffff;
                --border-color: #ffffff; /* Dark mode border color */
            }

            body {
                background-color: var(--background-color);
                color: var(--text-color);
                transition: background-color 0.3s, color 0.3s;
                font-family: sans-serif;
                display: flex;
                flex-direction: column;
                align-items: center;
                justify-content: center;
                height: 100vh;
                margin: 0;
            }

            .content-box {
                padding: 20px;
                border: 5px solid var(--border-color); /* The dynamic border */
                transition: border-color 0.3s;
                text-align: center;
            }

            button {
                margin-top: 20px;
                padding: 10px 15px;
                cursor: pointer;
            }
        </style>
    </head>
    <body>
        <div class="content-box">
            <h1>Dynamic Border Color</h1>
            <p>The border color of this box changes with the mode.</p>
        </div>

        <button onclick="toggleMode()">Toggle Mode</button>

        <script>
            function toggleMode() {
                const body = document.body;
                // Toggle the 'dark-mode' class on the body
                body.classList.toggle('dark-mode');
            }
        </script>
    </body>
    </html>
    ```


#### For PC's without wifi/bluetooth hardware.

!!! info "For PC's without wifi/bluetooth hardware."

    The short answer is to execute the following command:
    
    ```bash
    cp /usr/share/gdm/default.pa ~/.config/pulse/
    ```
    
    ---
    
    So search the the global settings and find the `default.pa` file there. You might want to edit this file, which is what I did!
    
    ```bash
    sudo nano /etc/pulse/default.pa
    ```
    
    ---
    
    Comment out the lines below that loaded the bluetooth module. And the error will be removed.
    
    ```bash
    ### Automatically load driver modules for Bluetooth hardware (edited)
    #.ifexists module-bluetooth-policy.so
    #load-module module-bluetooth-policy
    #.endif
    
    #.ifexists module-bluetooth-discover.so
    #load-module module-bluetooth-discover
    #.endif
    ```
    
    ---
    
    Or if you don't like changing a global config file as root, you can copy the file from:
    
    ```bash
    /etc/pulse/default.pa
    ```
    
    to your
    
    ```bash
    ~/.config/pulse/default.pa
    ```
    
    and edit the file there and comment out these lines locally.
    
    ---
    
    
    !!! tip "Tip"
    
        Please note that this applies only to systems that do not have wifi/bluetooth hardware.

    

---

[<img src="https://avatars.githubusercontent.com/u/115962839?s=48&amp;v=4" width="24" height="24" align="center"> **uv**](https://github.com/astral-sh/uv)

---



<h3>Packages for common Linux and BSD distributions can be installed from the system specific repositories:</h3>
<H3>macOS & Linux:</h3>


!!! installation "Install uv"
    === "macOS and Linux"
        ```shell
        $ curl -LsSf astral.sh | sh
        ```
    === "Windows"
        ```powershell
        PS> powershell -ExecutionPolicy ByPass -c "irm astral.sh | iex"
        ```


---

!!! note "The Title"

    The content is correctly parsed because it's separated by blank lines from the raw HTML block tags.
    


!!! note "Installation"
    Use the following command to install uv:
    ```bash
    python -m ensurepip && python -m pip install uv
    ```

---

<H3>Mercurial</H3>

!!! warning " Mercurial"

    Mercurial is available on PyPI as wheels and sdist, so one can install the latest stable version with any PyPI front-ends (like [UV](https://docs.astral.sh/uv),  [pipx](https://pipx.pypa.io), [pip](https://pip.pypa.io, ...))
    

---
<div markdown="1">
!!! settings "Install Mercurial"
    === "Debian/Ubuntu"
        ```bash
        apt install mercurial
        ```

    === "Fedora"
        ```bash
        dnf install mercurial
        ```

    === "Arch Linux"
        ```bash
        pacman -S mercurial
        ```

    === "Gentoo"
        ```bash
        emerge mercurial
        ```

    === "macOS (Homebrew)"
        ```bash
        brew install mercurial
        ```

    === "FreeBSD"
        Binary packages can be installed using `pkg`:

        ```bash
        pkg install mercurial
        ```

        Alternatively, you can install from source via the ports collection:

        ```bash
        cd /usr/ports/devel/mercurial
        make install
        ```

    === "Windows (Mercurial)"
        Using the `winget` package manager:

        ```bash
        winget install Mercurial.Mercurial -e
        ```

        Or download from the list of [binary releases](https://www.mercurial-scm.org).

    === "Windows (TortoiseHg)"
        Using the `winget` package manager:

        ```bash
        winget install TortoiseHg.TortoiseHg -e
        ```

        Or download from the list of [binary releases](https://mercurial-book.readthedocs.io/en/latest/working-together/collab.html?highlight=windows+tortoisehg).

</div>
---

####Website Hex Codes.


!!! example "Website HEX codes."

    I spent some time investigating and I believe any colors that follow the following HEX code will work:
    
    ```css {.no-copy}
    • #FF0099 - 255, 0, 153 - PinkPurple
    • #FF9900 - 255, 153, 0 - OrangeYellow
    • #99FF00 - 153, 255, 0 - Lime Green - NOT GOOD
    • #9900FF - 153, 0, 255 - PurpleViolet
    • #0099FF - 0, 153, 255 - BlueCyan
    • #00FF99 - 0, 255, 153 - Sea Green  - NOT GOOD
    ```
    
    This pattern places all of these color codes on the Web Safe list of colors; I was unaware of that before I started investigating this. For a full list of all the web safe colors, check out this Web Safe Color Chart. [Colour Chart](https://websafecolors.info/color-chart) and [web-safe-color-chart](https://htmlcolorcodes.com/color-chart/web-safe-color-chart/) This is the website I used to check the colors (icons, not text unfortunately) on both light and dark background: [icon-set/atlas](https://notionicons.so/icon-set/atlas)
    
    
    ```css {.no-copy}
    • #FF0099 - 255, 0, 153 - PinkPurple
    • #FF9900 - 255, 153, 0 - OrangeYellow
    • #66CC00 - 102, 204, 0 - GreenBlue
    • #9900FF - 153, 0, 255 - PurpleViolet
    • #0099FF - 0, 153, 255 - BlueCyan
    • #00CC66 - 0, 204, 102 - BlueGreen
    ```
    
    
    !!! danger "Warning"
    
        Please be aware that the names I chose to describe the colours are not official names. Looking at the colours of the icons as you switch a theme from dark to light several times can create optical illusions in which the colours appear to be different on different themes
        
    

---

!!! danger "Warning"

    Please be aware that the names I chose to describe the colours are not official names. Looking at the colours of the icons as you switch a theme from dark to light several times can create optical illusions in which the colours appear to be different on different themes.
    
---


### UV

##### Installation

??? abstract "UV Installation"

    <b>Install uv with our standalone installers:</b>
    
    ---
    
    <b># On macOS and Linux.</b>
    
    ```css
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
    
    ---
        
    <b># On Windows.</b>
    
    ```powershell
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```
    
    ---
    
    <b># With pip.</b>
    
    ```css
    $ pip install uv
    ```
    
    ---
    
    <b># Or pipx.</b>
    
    ```css
    $ pipx install uv
    ```
    
    ---
    
    <b>If installed via the standalone installer, uv can update itself to the latest version:</b>
    
    ```css
    $ uv self update
    ```

!!! tip "Tip"

    • uv may also be installed with pip, Homebrew, and more. See all of the methods on the [Getting-started](https://docs.astral.sh/uv/getting-started/)
    
    • See the [installation documentation](https://docs.astral.sh/uv/getting-started/installation/) for details and alternative installation methods.
    
#### Documentation
  
uv's documentation is available at [UV Docs](https://docs.astral.sh/uv).

!!! tip "Tip"

    uv may also be installed with pip, Homebrew, and more. See all of the methods on the [installation page](https://docs.astral.sh/uv/getting-started/installation/)
    

!!! tip "Tip"

    - uv manages project dependencies and environments, with support for lockfiles, workspaces, and more, similar to rye or poetry.
    
    ```bash {.no-copy}
    $ uv init example Initialized project example at /home/user/example
    $ cd example
    
    $ uv add ruff
    Creating virtual environment at: .venv
    Resolved 2 packages in 170ms
       Built example @ file:///home/user/example
    Prepared 2 packages in 627ms
    Installed 2 packages in 1ms
     + example==0.1.0 (from file:///home/user/example)
     + ruff==0.5.4
    
    $ uv run ruff check
    All checks passed!
    
    $ uv lock
    Resolved 2 packages in 0.33ms
    $ uv sync
    Resolved 2 packages in 0.70ms
    Audited 1 package in 0.02ms
    ```
    
---


##Scripts

!!! tip "Scripts"

    Create a new script and add inline metadata declaring its dependencies:
    
    ```bash {.no-copy}
    $ echo 'import requests; print(requests.get("https://astral.sh"))' > example.py
    
    $ uv add --script example.py requests
    Updated `example.py`
    ```
    
---

!!! note "Note"

    If you are not familiar with Python environments: every Python installation has an environment that packages can be installed in. Typically, creating [virtual environments](https://docs.python.org/3/library/venv.html) is recommended to isolate packages required by each script. uv automatically manages virtual environments for you and prefers a [declarative](https://docs.astral.sh/uv/guides/scripts/#declaring-script-dependencies) approach to dependencies.
    
    

<div class="grid cards" markdown>

-   :material-clock-fast:{ .lg .middle } __Set up in 5 minutes__

    ---

    Install [`mkdocs-material`](https://pypistats.org/packages/mkdocs-material) with [`pip`](https://squidfunk.github.io/mkdocs-material/getting-started/#with-pip) and get up
    and running in minutes

    [:octicons-arrow-right-24: Getting started](https://squidfunk.github.io/mkdocs-material/getting-started/)

-   :fontawesome-brands-markdown:{ .lg .middle } __It's just Markdown__

    ---

    Focus on your content and generate a responsive and searchable static site

    [:octicons-arrow-right-24: Reference](https://squidfunk.github.io/mkdocs-material/reference/)

-   :material-format-font:{ .lg .middle } __Made to measure__

    ---

    Change the colors, fonts, language, icons, logo and more with a few lines

    [:octicons-arrow-right-24: Customization](https://squidfunk.github.io/mkdocs-material/customization/)

-   :material-scale-balance:{ .lg .middle } __Open Source, MIT__

    ---

    Material for MkDocs is licensed under MIT and available on [GitHub](https://github.com/squidfunk/mkdocs-material)

    [:octicons-arrow-right-24: License](https://squidfunk.github.io/mkdocs-material/license/)

</div>

!!! tip "Tip"

    Add the above commands to a script and [autostart] (https://wiki.archlinux.org/title/Autostart) it to automate the process. Be sure to replace <code>alsa_output.pci-0000_00_14.2.analog-surround-40</code> with the name of your sound card. Adding a delay before the script executes may also make things work smoother.
    

!!! note "Note"

    - The Jack/Pipewire sinks seem to change name now and then.
    
    - In the above example, alsa_output.pci-0000_00_14.2.analog-surround-40:playback_FL, sometimes changes into <code>Built-in\ Audio\ Analog\ Surround\ 4.0:playback_FL</code>. As a quick workaround, you could add a second set of <code>pw-jack</code> commands in your autostart script with the second set of names.
    
    
> 🖥️ Create intelligent and beautiful documentation with ease.

!!! note "📝 Rich Text Formatting"

    Author in [reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#rst-primer) or [MyST Markdown](https://www.sphinx-doc.org/en/master/usage/markdown.html#markdown%22) to create highly structured technical documents, including tables, highlighted code blocks, mathematical notations, and more.
    

!!! note "🔗 Powerful Cross-Referencing"

    Create [cross-references](https://www.sphinx-doc.org/en/master/usage/extensions/intersphinx.html#ext-intersphinx) within your project, and even across [different projects](https://www.sphinx-doc.org/en/master/usage/extensions/intersphinx.html#ext-intersphinx). Include references to sections, figures, tables, citations, glossaries, code objects, and more.
    
    
!!! note "📚 Versatile Documentation Formats"

    Generate documentation in the preferred formats of your audience, including HTML, LaTeX (for PDF), ePub, Texinfo, [and more](https://www.sphinx-doc.org/en/master/usage/builders/index.html#builders).
    
!!! note "🎨 Extensive Theme Support"

    Create visually appealing documentation, with a wide choice of [built-in](https://www.sphinx-doc.org/en/master/usage/theming.html#builtin-themes) and [third-party](https://www.sphinx-doc.org/en/master/usage/theming.html#third-party-themes) HTML themes and the ability to customize or [create new themes](https://www.sphinx-doc.org/en/master/development/html_themes/index.html#extension-html-theme).
    
!!! note "🔌 Fully Extensible"

    Add custom functionality, via robust [extension mechanisms](https://www.sphinx-doc.org/en/master/development/index.html#extending-sphinx) with numerous [built-in](https://www.sphinx-doc.org/en/master/usage/extensions/index.html#builtin-extensions) and [third-party](https://www.sphinx-doc.org/en/master/usage/extensions/index.html#third-party-extensions) extensions available for tasks like creating diagrams, testing code, and more.
    
!!! note "🛠️ Automatic API Documentation"

    Generate API documentation for Python, C++ and other [software domains](https://www.sphinx-doc.org/en/master/usage/domains/index.html#usage-domains), manually or [automatically from docstrings](https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html#ext-autodoc), ensuring your code documentation stays up-to-date with minimal effort.
    
!!! note "🌍 Internationalization (i18n)"

    Add documentation [translations](https://www.sphinx-doc.org/en/master/usage/advanced/intl.html#intl) for multiple languages to reach a global audience.
    
!!! note "🌟 Active Community and Support"

    Benefit from an [active community](https://www.sphinx-doc.org/en/master/support.html#support-index), with numerous resources, tutorials, forums, and examples.
    
    

| Extension | Link | Description |
| --------- | ---- | ----------- |
| **cedit** | [CeditExtension](https://github.com/chaitanyarahalkar/Cedit) | Command line editor for configuration files, never manually edit hgrc files again |
| **config** | [ConfigExtensionCommandLine](https://mercurial-scm.org/search.html?q=Extension#) | Manage config files via command line only |
| **configexpress** | [ConfigExpressExtension](https://mercurial-scm.org/search.html?q=extension+express#) | Monitor and enforce client configuration from a server |
| **dynamic_username** | [DynamicUsernameExtension](https://mercurial-scm.org/help/topics/config) | Set your username per directory tree. |
| **hgcfg** | [HgcfgExtension](https://github.com/tue-robotics-graveyard/hgcfg) | Display or modify local, user, and global configuration. |
| **hgconfig** | [ConfigExtension](https://mercurial-scm.org/help/topics/config) | (dead) Manage hgrc files via dialogs and command line |
| **path_pattern** | [PathPatternExtension](https://pypi.org/project/mercurial-path-pattern/0.8.0/) | Define [paths] globally in your .hgrc (as patterns), and have them known all your repositories. |
| **projrc** | [ProjrcExtension](https://tortoisehg.readthedocs.io/en/latest/extensions.html) | Parse project specific config from .hg/projrc |
| **rcpath** | [RcpathExtension](https://mercurial-scm.org/help/topics/config) | Displays Mercurial configuration file paths and names |
| **reposettings** | [ReposettingsExtension](https://mercurial-scm.org/help/topics/config) | Allow repo specific configuration from central configuration files |

!!! info "Code Block"

    ```css {.no-copy}
    # code block
      print '3 backticks or'
      print 'indent 4 spaces'
    ```
    

!!! pied-piper "Pied Piper"

    ``` markdown title="The last 3 special directories."
    
    
    NB: The last 3 special directories (last, week and month) which links repectively to the last
    synced repository, to the last Monday and to the first of the current month.
    ```

---
<center>My Centered Heading</center>
`Inline code` with backticks

---

##### GElectrical

[![Get it on Flathub](https://flathub.org/api/badge?svg&locale=en)](https://flathub.org/en/apps/com.kavilgroup.gelectrical)

##### GEstimator

[![Get it on Flathub](https://flathub.org/api/badge?svg&locale=en)](https://flathub.org/en/apps/com.kavilgroup.gestimator)


---

!!!danger "Warning"

    In order to be able to log in, the login shell must be one of those listed in /etc/shells, otherwise the [PAM](https://man.archlinux.org/man/PAM.8) module [pam_shells(8)](https://man.archlinux.org/man/pam_shells.8) will deny the login request.
    
    
---
    
!!! info "[How to set up Material for MkDocs](https://www.youtube.com/watch?v=xlABhbnNrfI)"

    <p><span class="twemoji" style="color: #EE0F0F"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 576 512"><!-- Font Awesome Free 7.0.1 by @fontawesome - https://fontawesome.com License - https://fontawesome.com/license/free (Icons: CC BY 4.0, Fonts: SIL OFL 1.1, Code: MIT License) Copyright 2025 Fonticons, Inc.--><path d="M549.7 124.1c-6.2-23.7-24.8-42.3-48.3-48.6C458.9 64 288.1 64 288.1 64S117.3 64 74.7 75.5c-23.5 6.3-42 24.9-48.3 48.6C15 167 15 256.4 15 256.4s0 89.4 11.4 132.3c6.3 23.6 24.8 41.5 48.3 47.8C117.3 448 288.1 448 288.1 448s170.8 0 213.4-11.5c23.5-6.3 42-24.2 48.3-47.8 11.4-42.9 11.4-132.3 11.4-132.3s0-89.4-11.4-132.3zM232.2 337.6V175.2l142.7 81.2z"></path></svg></span> <strong><a href="https://www.youtube.com/watch?v=xlABhbnNrfI">How to set up Material for MkDocs</a></strong> by <a class="magiclink magiclink-github magiclink-mention" href="https://github.com/james-willett" title="GitHub User: james-willett">@james-willett</a> – <span class="twemoji"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12.5 7.25a.75.75 0 0 0-1.5 0v5.5c0 .27.144.518.378.651l3.5 2a.75.75 0 0 0 .744-1.302L12.5 12.315z"></path><path d="M12 1c6.075 0 11 4.925 11 11s-4.925 11-11 11S1 18.075 1 12 5.925 1 12 1M2.5 12a9.5 9.5 0 0 0 9.5 9.5 9.5 9.5 0 0 0 9.5-9.5A9.5 9.5 0 0 0 12 2.5 9.5 9.5 0 0 0 2.5 12"></path></svg></span> 27m – Learn how to create and host a documentation site using Material for MkDocs on GitHub Pages in a step-by-step guide.</p>

---

!!! tip "Tip"

    If you don't have prior experience with Python, we recommend reading [Using Python's pip to Manage Your Projects' Dependencies](https://realpython.com/what-is-pip/), which is a really good introduction on the mechanics of Python package management and helps you troubleshoot if you run into errors.
    

!!! tip "Tip"

    You can create a link from the user's former home directory to the new one. Doing this will allow programs to find files that have hardcoded paths.
    
    ```
    # ln -s /my/new/home/ /my/old/home
    ```
    
    Make sure there is no trailing / on /my/old/home.
    

---

<div class="isolated-table-container">
  <style>
    .isolated-table-container .wikitable {
      border-collapse: collapse;
      width: 100%;
      max-width: 800px;
      margin: 20px auto;
      border: 1px solid #ccc;
      font-size: 16px;
    }
    .isolated-table-container .wikitable th,
    .isolated-table-container .wikitable td {
      border: 1px solid #ccc;
      padding: 8px;
      text-align: left;
    }
    .isolated-table-container .wikitable th {
      background-color: #FFFFFF;
      font-weight: bold;
      color: #333333;
    }
    .isolated-table-container .wikitable a {
      color: #0064d2;
      text-decoration: underline;
    }
    @media (prefers-color-scheme: dark) {
      .isolated-table-container .wikitable {
        border-color: #F0F0F0;
      }
      .isolated-table-container .wikitable th,
      .isolated-table-container .wikitable td {
        border-color: #D0D0D0;
      }
      .isolated-table-container .wikitable th {
        background-color: #006C3B;
        color: #e0e0e0;
      }
      .isolated-table-container .wikitable a {
        color: #6BDDEA;
      }
      .isolated-table-container .wikitable td {
        color: #008B72;
      }
      .isolated-table-container .wikitable td.note a {
        color: #fff;
      }
    }
  </style>
  <table class="wikitable">
    <tbody>
      <tr>
        <th>Action</th>
        <th>Command</th>
        <th>Note</th>
      </tr>
      <tr>
        <th colspan="3">Analyzing the system state</th>
      </tr>
      <tr>
        <td class="action"><b>Show system status</b></td>
        <td><code>systemctl status</code></td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>List running</b> units</td>
        <td><code>systemctl</code> or<br><code>systemctl list-units</code></td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>List failed</b> units</td>
        <td><code>systemctl --failed</code></td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>List installed</b> unit files<sup>1</sup></td>
        <td><code>systemctl list-unit-files</code></td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Show process status</b> for a PID</td>
        <td><code>systemctl status <i>pid</i></code></td>
        <td><a href="https://wiki.archlinux.org/title/Cgroups" title="Cgroups">cgroup slice</a>, memory and parent</td>
      </tr>
      <tr>
        <th colspan="3">Checking the unit status</th>
      </tr>
      <tr>
        <td class="action"><b>Show a manual page</b> associated with a unit</td>
        <td><code>systemctl help <i>unit</i></code></td>
        <td>as supported by the unit</td>
      </tr>
      <tr>
        <td class="action"><b>Status</b> of a unit</td>
        <td><code>systemctl status <i>unit</i></code></td>
        <td>including whether it is running or not</td>
      </tr>
      <tr>
        <td class="action"><b>Check</b> whether a unit is enabled</td>
        <td><code>systemctl is-enabled <i>unit</i></code></td>
        <td></td>
      </tr>
      <tr>
        <th colspan="3">Starting, restarting, reloading a unit</th>
      </tr>
      <tr>
        <td class="action"><b>Start</b> a unit immediately</td>
        <td><code>systemctl start <i>unit</i></code> as root</td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Stop</b> a unit immediately</td>
        <td><code>systemctl stop <i>unit</i></code> as root</td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Restart</b> a unit</td>
        <td><code>systemctl restart <i>unit</i></code> as root</td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Reload</b> a unit and its configuration</td>
        <td><code>systemctl reload <i>unit</i></code> as root</td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Reload systemd manager</b> configuration<sup>2</sup></td>
        <td><code>systemctl daemon-reload</code> as root</td>
        <td>scan for new or changed units</td>
      </tr>
      <tr>
        <th colspan="3">Enabling a unit</th>
      </tr>
      <tr>
        <td class="action"><b>Enable</b> a unit to start automatically at boot</td>
        <td><code>systemctl enable <i>unit</i></code> as root</td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Enable</b> a unit to start automatically at boot and <b>start</b> it immediately</td>
        <td><code>systemctl enable --now <i>unit</i></code> as root</td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Disable</b> a unit to no longer start at boot</td>
        <td><code>systemctl disable <i>unit</i></code> as root</td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Reenable</b> a unit<sup>3</sup></td>
        <td><code>systemctl reenable <i>unit</i></code> as root</td>
        <td>i.e. disable and enable anew</td>
      </tr>
      <tr>
        <th colspan="3">Masking a unit</th>
      </tr>
      <tr>
        <td class="action"><b>Mask</b> a unit to make it impossible to start<sup>4</sup></td>
        <td><code>systemctl mask <i>unit</i></code> as root</td>
        <td></td>
      </tr>
      <tr>
        <td class="action"><b>Unmask</b> a unit</td>
        <td><code>systemctl unmask <i>unit</i></code> as root</td>
        <td></td>
      </tr>
    </tbody>
  </table>
</div>

---

!!! settings "Install Mercurial"
    === "Debian/Ubuntu"
        ```bash
        apt install mercurial
        ```

    === "Fedora"
        ```bash
        dnf install mercurial
        ```

    === "Arch Linux"
        ```bash
        pacman -S mercurial
        ```

    === "Gentoo"
        ```bash
        emerge mercurial
        ```

    === "macOS (Homebrew)"
        ```bash
        brew install mercurial
        ```

    === "FreeBSD"
        Binary packages can be installed using `pkg`:

        ```bash
        pkg install mercurial
        ```

        Alternatively, you can install from source via the ports collection:

        ```bash
        cd /usr/ports/devel/mercurial
        make install
        ```

    === "Windows (Mercurial)"
        Using the `winget` package manager:

        ```bash
        winget install Mercurial.Mercurial -e
        ```

        Or download from the list of [binary releases](https://www.mercurial-scm.org).

    === "Windows (TortoiseHg)"
        Using the `winget` package manager:

        ```bash
        winget install TortoiseHg.TortoiseHg -e
        ```

        Or download from the list of [binary releases](https://mercurial-book.readthedocs.io/en/latest/working-together/collab.html?highlight=windows+tortoisehg).
        
        
        
        

??? question "How to add plugins to the Docker image?"

    Material for MkDocs only bundles selected plugins to keep the size of the official image small. If the plugin you want to use is not included, you can add them easily:

    === "Material for MkDocs"

        Create a `Dockerfile` and extend the official image:

        ```dockerfile title="Dockerfile"
        FROM squidfunk/mkdocs-material
        RUN pip install mkdocs-macros-plugin
        RUN pip install mkdocs-glightbox
        ```

    === "Insiders"

        Clone or fork the Insiders repository, and create a file called `user-requirements.txt` in the root of the repository. Then, add the plugins that should be installed to the file, e.g.:

        ```text title="user-requirements.txt"
        mkdocs-macros-plugin
        mkdocs-glightbox
        ```

    Next, build the image with the following command:

    ```bash
    docker build -t squidfunk/mkdocs-material .
    ```

    The new image will have additional packages installed and can be used exactly like the official image.



---

#### Brief Installation Guide for <code>gnome-user-share</code>.


!!! tip "Arch Linux <code>gnome-user-share</code>"

    - To use<code>gnome-user-share</code>on Arch Linux for user-level file sharing within GNOME, you need to ensure the necessary components are installed and configured.
    
    - The<code>gnome-user-share</code>package provides an easy way to share folders through GNOME, typically using<code>Samba</code>for network sharing.
    
    - It is part of the GNOME desktop environment and is designed to integrate with Nautilus (GNOME's file manager) to allow users to share folders via a simple right-click option in the file manager's properties.
    
#### Installation and Configuration Steps:

!!! tip ""

    - Install the necessary packages: Open a terminal and use pacman to install the<code><b>gnome-user-share</b></code>,<code><b>apache</b></code>, and<code><b>nss-mdns</b></code> packages.<code><b>nss-mdns</b></code>is needed for Avahi hostname resolution.
    

!!! info ""

    1\. Install the</b> <i><code>gnome-user-share</code></i> <b>package using</b> <i><code>pacman.</code></i></b>
    
    ```bash
    # sudo pacman -S gnome-user-share apache nss-mdns
    ```
    
- For file sharing to work properly over the local network, ensure that the <code>mDNS service</code> is correctly configured.

- While<code><b>systemd-resolved</b></code>provides basic<code>mDNS</code>functionality, it may not support all required features.

- The Arch Wiki recommends using<code>avahi-daemon</code>for full<code>mDNS (Multicast DNS Protocol)</code>support, which is necessary for the sharing feature to be discoverable on the network.

!!! pied-piper "Avahi Service"

    2\. To enable this, install and start the<code>avahi</code>service:
    
    ```bash
    # sudo pacman -S avahi
    # sudo systemctl enable avahi-daemon
    # sudo systemctl start avahi-daemon
    ```
    
!!! info ""

    Configure Avahi for hostname resolution: Edit the hosts line in <code>/etc/nsswitch.conf</code>to include mdns_minimal and [NOTFOUND=return] so that<code>mDNS</code>hostnames are resolved correctly. The line should look like this:
    
!!! tip "Tip"

    3\. Configure Avahi for Hostname Resolution.
    
    ```bash
    # hosts: mymachines resolve [!UNAVAIL=return] files myhostname dns hosts: mymachines mdns_minimal [NOTFOUND=return] resolve [!UNAVAIL=return] files myhostname dns
    ```
    

- Install<code>gvfs-smb</code><b>(Optional for Windows Interoperability)</b>: If you also want to browse and access Samba shares from your Arch Linux system (In other words, not host the<code>gnome-user-share</code> via<code>Samba</code>), install<code>gvfs-smb.</code>

!!! tip "Tip"

    4\. After installation, you may need to <b>enable</b> and <b>start</b> the<code>avahi daemon</code>for <b>zero-configuration networking</b>, which helps in discovering shared folders on the local network:
    
    ```bash
    # sudo systemctl enable avahi-daemon
    # sudo systemctl start avahi-daemon
    ```
    
!!! tip "Final Configuration"

    5\. Enable Sharing in GNOME Settings:
    
    ```bash {.no-copy style="padding-top: 5px; padding-bottom: 5px; margin-top: 0;"}
     1. Open the Activities overview and search for Settings.
     2. Navigate to the Sharing panel.
     3. Toggle the main Sharing switch to On.
     4. Select Personal File Sharing and switch it to On.
     5. This makes your ~/Public folder accessible on the local network.
     6. A URI will be displayed that other users can use to access your shared folder.
    ```

!!! danger "Warning"

    - NB - Do not proceed without reading this.
    - Note that gnome-user-share has been deprecated and marked as broken since June 30, 2025, due to unresolved build issues, including the missing libnautilus-extension dependency.
    - As a result, the package is no longer recommended for use in new installations. Users are encouraged to consider alternative file-sharing solutions such as Samba for more reliable and supported network sharing.
    
!!! warning "Warning"

    - From a configuration point of view, those are not equivalent to setting a compound "default" PCM device, since most users specify addressing type in there also, which actually may be the same, but the assignment itself still differs.
    
    - Also, <code>defaults.pcm.card</code> is referred to multiple times in ALSA configuration files, usually as a fallback assignment, where different environment variables take precedence.
    

---


!!! example "Misc"

    1. Import the main components:
    ```bash {.no-copy}
    1. From src.example import Calculator
    2. From src.example.utils import validate_input, format_number
    ```
    2. Validate inputs and perform calculation:
    ```bash {.no-copy style="padding-top: 2px; padding-bottom: 2px; margin-top: 0;"}
    1. a = validate_input("10.5")
    2. b = validate_input("5.2")
    3. result = calc.add(a, b)
    ```
    3. Format output:
    ```bash {.no-copy style="padding-top: 2px; padding-bottom: 2px; margin-top: 0;"}
    1. print(format_number(result))  # Output: 15.70
    ```
    
   

---

!!! tip "Recommended: [configuration validation and auto-complete](https://x.com/squidfunk/status/1487746003692400642)"

    In order to minimize friction and maximize productivity, Material for MkDocs provides its own [schema.json](https://github.com/squidfunk/mkdocs-material/blob/master/docs/schema.json) for `mkdocs.yml`. If your editor supports YAML schema validation, it's definitely recommended to set it up:

    === "Visual Studio Code"

        1.  Install [`vscode-yaml`](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) for YAML language support.
        2.  Add the schema under the `yaml.schemas` key in your user or workspace [`settings.json`](https://code.visualstudio.com/docs/getstarted/settings):

            ```json
            {
              "yaml.schemas": {
                "https://squidfunk.github.io/mkdocs-material/schema.json": "mkdocs.yml"
              },
              "yaml.customTags": [
                "!ENV scalar",
                "!ENV sequence",
                "!relative scalar",
                "tag:yaml.org,2002:python/name:material.extensions.emoji.to_svg",
                "tag:yaml.org,2002:python/name:material.extensions.emoji.twemoji",
                "tag:yaml.org,2002:python/object/apply:pymdownx.superfences.fence_code_format",
                "tag:yaml.org,2002:python/object/apply:pymdownx.slugs.slugify mapping"
              ]
            }
            ```

    === "Other"

        1.  Ensure your editor of choice has support for YAML schema validation.
        2.  Add the following lines at the top of `mkdocs.yml`:

            ```yaml
            # yaml-language-server: $schema=https://squidfunk.github.io/mkdocs-material/schema.json
            ```



=== "Bash"

    ```bash
    echo 'eval "$(uv generate-shell-completion bash)"' >> ~/.bashrc
    ```

=== "Zsh"

    ```zsh
    echo 'eval "$(uv generate-shell-completion zsh)"' >> ~/.zshrc
    ```

=== "fish"

    ```fish
    echo 'uv generate-shell-completion fish | source' > ~/.config/fish/completions/uv.fish
    ```

=== "Elvish"

    ```elvish
    echo 'eval (uv generate-shell-completion elvish | slurp)' >> ~/.elvish/rc.elv
    ```

=== "PowerShell / pwsh"

    ```powershell
    if (!(Test-Path -Path $PROFILE)) {
      New-Item -ItemType File -Path $PROFILE -Force
    }
    Add-Content -Path $PROFILE -Value '(& uv generate-shell-completion powershell) | Out-String | Invoke-Expression'
    ```


!!! tip "Install Piers-Linux"

    Material for MkDocs only bundles selected plugins to keep the size of the official image small. If the plugin you want to use is not included, you can add them easily:

    === "CPU & Memory"

        ```text
        $ Requires Delegation: CPUAccounting, CPUWeight, CPUQuota, AllowedCPUs, AllowedMemoryNodes
        ```

    === "Memory Status"

        ```text
        $ Yes: MemoryLow, MemoryHigh, MemoryMax, MemorySwapMaxl
        ```

    === "Mercurial"

        ```bash
        $ pacman -S mercurial
        ```

    === "Tasks"

        ```text
        $ Yes: TasksMax
        ```

    === "Unknown"

        ```text
        $ No: ?
        ```

    === "FreeBSD / Arch"

        Binary packages can be installed using `pkg`:

        ```bash
        $ sudo pacman -S piers-linux
        ```

        Alternatively, install from yay:

        ```bash
        $ cd /usr/home/piers-linux
        $ make install
        ```

    === "Windows (Network)"

        Using the `winget` package manager:

        ```powershell
        PS> No: IPAddressDeny, DeviceAllow, DevicePolicy
        ```

        Or download from the list of binary releases.

    === "Windows (Linux Pkgs)"

        Using the `winget` package manager:

        ```powershell
        PS> Yes: Packages for common Linux
        ```

        Or download from the list of binary releases.


---

| Alignment | Environment | Command |
| :--- | :--- | :--- |
| Left justified | `flushleft` | `\raggedright` |
| Right justified | `flushright` | `\raggedleft` |
| Center | `center` | `\centering` |


| Metadata syntax | Start date | End date | ID |
|:---|:---|:---|:---|
| `<taskID>, <startDate>, <endDate>` | `startdate` as interpreted using `dateformat` | `endDate` as interpreted using `dateformat` | `Piers` |
| `<taskID>, <startDate>, <length>` | `startdate` as interpreted using `dateformat` | Start date + `length` | `taskID` |
| `<taskID>, after <otherTaskId>, <endDate>` | End date of previously specified task `otherTaskID` | `endDate` as interpreted using `dateformat` | `taskID` |
| `<taskID>, after <otherTaskId>, <length>` | End date of previously specified task `otherTaskID` | Start date + `length` | `taskID` |
| `<taskID>, <startDate>, until <otherTaskId>` | `startdate` as interpreted using `dateformat` | Start date of previously specified task `otherTaskID` | `taskID` |
| `<taskID>, after <otherTaskId>, until <otherTaskId>` | End date of previously specified task `otherTaskID` | Start date of previously specified task `otherTaskID` | `taskID` |
| `<startDate>, <endDate>` | `startdate` as interpreted using `dateformat` | `enddate` as interpreted using `dateformat` | n/a |
| `<startDate>, <length>` | `startdate` as interpreted using `dateformat` | Start date + `length` | n/a |
| `after <otherTaskID>, <endDate>` | End date of previously specified task `otherTaskID` | `enddate` as interpreted using `dateformat` | n/a |
| `after <otherTaskID>, <length>` | End date of previously specified task `otherTaskID` | Start date + `length` | n/a |
| `<startDate>, until <otherTaskId>` | `startdate` as interpreted using `dateformat` | Start date of previously specified task `otherTaskID` | n/a |
| `after <otherTaskId>, until <otherTaskId>` | End date of previously specified task `otherTaskID` | Start date of previously specified task `otherTaskID` | n/a |
| `<endDate>` | End date of preceding task | `enddate` as interpreted using `dateformat` | n/a |
| `<length>` | End date of preceding task | Start date + `length` | n/a |
| `until <otherTaskId>` | End date of preceding task | Start date of previously specified task `otherTaskID` | n/a |


---


| Method | Description |
|:---|:---|
| `GET` | Fetch resource |
| `PUT` | Update resource |
| `DELETE` | Delete resource |

---

| Method      | Description                          |
| ----------- | ------------------------------------ |
| `GET`       | :material-check:     Fetch resource  |
| `PUT`       | :material-check-all: Update resource |
| `DELETE`    | :material-close:     Delete resource |

---


| Material for MkDocs | Before | Now | Relative |
| :--- | ---: | ---: | ---: |
| Index size | 573 kB | **335 kB** | **–42%** |
| Index size (`gzip`) | 105 kB | **78 kB** | **–27%** |
| Indexing time | 265 ms | **177 ms** | **–34%** |
| **KJV Markdown** | **Before** | **Now** | **Relative** |
| Index size | 8.2 MB | **4.4 MB** | **–47%** |
| Index size (`gzip`) | 2.3 MB | **1.2 MB** | **–48%** |
| Indexing time | 2,700 ms | **1,390 ms** | **–48%** |


---

!!! failure "Failure"

    ``` markdown title="The last 3 special directories."
    
    
    NB: The last 3 special directories (last, week and month) which links repectively to the last
    synced repository, to the last Monday and to the first of the current month.
    ```
    
!!! bug "Bug"

    ``` markdown title="The last 3 special directories."
    
    
    NB: The last 3 special directories (last, week and month) which links repectively to the last
    synced repository, to the last Monday and to the first of the current month.
    ```

!!! pied-piper "→ xiph.org"

    I DON'T BELIEVE YOU! This article from the guys at xiph.org, (The people who brought you FLAC and Ogg Vorbis) who explain it better than I can at [xiph.org](https://wiki.xiph.org/)
    
    !!! abstract "NB: The last 3 special directories"
    
        NB: The last 3 special directories (last, week and month) which links repectively to the last synced repository, to the last Monday and to the first of the current month.
        
    

!!! example "Example"

    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla et euismod nulla. Curabitur feugiat, tortor non consequat finibus, justo purus auctor massa, nec semper lorem quam in massa.
    
    !!! abstract "Inner Note"

        Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla et euismod nulla. Curabitur feugiat, tortor non consequat finibus, justo purus auctor massa, nec semper lorem quam in massa.


##### Sublime Text Cheatsheet

<div class="isolated-table-container" markdown="1">

##### Select & Expand

| Shortcut | Action |
| :--- | :--- |
| `⌘ D` | select current word (repeat to include next instance of word) |
| `⌘ L` | select current line (repeat to include next line) |
| `⌘ ⇧ L` | split selection into multiple lines |
| `⌘ ⇧ A` | select text inside tag (repeat to expand) |
| `Ctrl ⇧ M` | select to curly or angle brackets (repeat to expand) |

</div>

Replace ⌘ with Ctrl on Windows and Linux.

---

<div class="isolated-table-container" markdown="1">

##### Code Folding

| Shortcut | Action |
| :--- | :--- |
| `⌘ Alt [` | fold closest block |
| `⌘ Alt ]` | unfold closest block |
| `⌘ K` `⌘ 1` | fold all first level code blocks |
| `⌘ K` `⌘ 2` | fold all second level code blocks |
| `⌘ K` `⌘ 3 (etc)` | fold all third level code blocks (etc) |
| `⌘ K` `⌘ T` | fold all HTML attributes |
| `⌘ K` `⌘ 0` | unfold everything |

</div>

---

<div class="isolated-table-container" markdown="1">

##### Editing

| Shortcut | Action |
| :--- | :--- |
| `⌘ ⇧ D` | duplicate current line/selection |
| `⌘ ⇧ K` | delete current line/selection |
| `⇧ del` | delete current line/selection |
| `⌘ ⇧ ↑` | move line up |
| `⌘ ⇧ ↓` | move line down |

</div>

---

<div class="isolated-table-container" markdown="1">

##### Goto

| Shortcut | Action |
| :--- | :--- |
| `⌘ P` | goto anything |
| `⌘ G` | goto line number |
| `⌘ R` | goto symbol |
| `⌘ P, :` | goto line number (enter number after `:`) |
| `⌘ P, #` | goto and list fuzzy-matches of string (enter characters after `#`) |
| `⌘ P, @` | goto and list symbol (begin typing symbol name after `@`) |

</div>

---

##### Command line

`$ subl .`
`$ subl README.md`

Use `subl` to open files in Sublime from the terminal.

</div></section></div></section> </main> </div>

---

<div class="isolated-table-container" markdown="1">

| Expression | Example | Description |
|---|---|---|
| `!!` | `sudo !!` | Last cmd (`sudo !!`) |
| `!*` | `vim !*` | Last cmd's params (`vim !*`) |
| `!^` | | Last cmd's first param |
| `!$` | | Last cmd's last param |
| `!?ls` `<tab>` | `sudo !?mv` `<tab>` | cmd & params of last `ls` cmd |
| `!?ls?:*` `<tab>` | | Params of last `ls` cmd |
| `*(m0)` | `rm *(m0)` | Last modified today |
| `*(m-4)` | | Last modified <4 days ago |
{: .-headers}

</div>

---

##### Process Substitution


<table>
<thead>
<tr>
<th style="width: 17%">Expression</th>
<th style="width: 30%">Example</th>
<th style="width: 30%">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>&lt;(COMMAND)</code></td>
<td><code>grep "needle" &lt;(curl "https://haystack.io")</code></td>
<td>Replace argument with <em>named pipe/FIFO</em> (read-only) with command output</td>
</tr>
<tr>
<td><code>=(COMMAND)</code></td>
<td><code>vim =(curl "https://haystack.io")</code></td>
<td>Replace argument with <em>file</em> (writable) containing command output</td>
</tr>
</tbody>
</table>

</div>

---

<div class="isolated-table-container" markdown="1">

| Expression | Example | Description |
| :--- | :--- | :--- |
| `<(COMMAND)` | `grep "needle" <(curl "https://haystack.io")` | Replace arg. with *named pipe/FIFO* (RO) with cmd output |
| `=(COMMAND)` | `vim =(curl "https://haystack.io")` | Replace arg. with *file* (wrt) containing cmd output |

</div>
---

1. Einstein Field Equations (Foundation)

$R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R + \Lambda g_{\mu\nu} = \frac{8\pi G}{c^4}T_{\mu\nu}$

---

!!! info "Fixing Incorrect Printing and Erroneous ToC Entries"

    (1.) Use the correct CSS class:
    
    Instead of .unlisted (which requires that extra config), use the class .skip-toc or simply { data-toc-label="" }. However, the most reliable "MkDocs-Material" way to hide a heading from the ToC while keeping it on the page is:
    
    Option A: (Best for MkDocs-Material):
    
    ```
    #### Documentation for `MyClass` { #doc-myclass data-toc-label="" }
    ```
    
    Setting data-toc-label to an empty string effectively removes it from the sidebar in most Material setups.
    
    
    ---
    
    
    Option B: (The "Hidden" Heading trick):
    
    If Option A still shows a blank bullet point in the ToC, use this syntax which uses the attr_list to tell the TOC extension specifically to ignore it:
    
    ```
    #### Documentation for `MyClass` {: .ignore-toc }
    ```
    
    Note: This only works if we can tell the TOC to ignore that class, but since your TOC config is being picky, let's try the direct approach below.
    
    
    ---
    
    
        
    (2.) The "No-Fail" Approach:
    
    If you want to guarantee it never hits the ToC and never crashes your server, stop using the #### Markdown syntax for the Result tab only, and use plain HTML. MkDocs' TOC extension ignores raw HTML tags:
    
    
    ``` 
    === "Result"
    <h4 style="font-weight: bold; margin-top: 1em;">Documentation for <code>MyClass</code></h4>
    Print print print!
    
    <h4 style="font-weight: bold; margin-top: 1em;"><code>method_a(self)</code></h4>
    Print A!
    ```
    

!!! info "Fixing Incorrect Printing and Erroneous TOC Entries"

    1\. **Use the correct CSS class:**
    
    - Instead of `.unlisted` (Requires that extra config), use the class `.skip-toc` or simply `{ data-toc-label="" }`.
    - However, the most reliable "MkDocs-Material" way to hide a heading from the ToC while keeping it on the page is:
    
    **Option A: (Best for MkDocs-Material):**
    
    ```markdown
    #### Documentation for `MyClass` { #doc-myclass data-toc-label="" }
    ```
    
    Setting `data-toc-label` to an empty string effectively removes it from the sidebar in most Material setups.
    
    ---
    
    **Option B: (The "Hidden" Heading trick):**
    
    If Option A still shows a blank bullet point in the ToC, use this syntax which uses the `attr_list` to tell the TOC extension specifically to ignore it:
    
    ```markdown
    #### Documentation for `MyClass` {: .ignore-toc }
    ```
    
    Note: This only works if we can tell the TOC to ignore that class, but since your TOC config is being picky, let's try the direct approach below.
    
    ---

    2\. **The "No-Fail" Approach:**
    
    If you want to guarantee it never hits the ToC and never crashes your server, stop using the `####` Markdown syntax for the Result tab only, and use plain HTML. MkDocs' TOC extension ignores raw HTML tags:
    
    ```markdown 
    === "Result"
    <h4 style="font-weight: bold; margin-top: 1em;">Documentation for <code>MyClass</code></h4>
    Print print print!
    
    <h4 style="font-weight: bold; margin-top: 1em;"><code>method_a(self)</code></h4>
    Print A!
    ```


##### Useful Links

<div class="grid cards" markdown>

-   <span style="color: #2094f3">:material-download: **Installation Guide**</span>
    [:octicons-arrow-right-24: View Guide](https://github.com/mkdocs/mkdocs/blob/master/docs/user-guide/installation.md){ .md-button style="border-color: #2094f3; color: #2094f3" }

    Step-by-step instructions to get MkDocs up and running.

-   :material-cog: **Configuration (docs_dir)**
    [:octicons-arrow-right-24: View Config](https://github.com/mkdocs/mkdocs/blob/master/docs/user-guide/configuration.md#docs_dir){ .md-button }

    Learn how to set up your source directory structure.

-   :material-rocket-launch: **Deploying Your Docs**
    [:octicons-arrow-right-24: View Guide](https://www.mkdocs.org/user-guide/deploying-your-docs/){ .md-button }

    How to publish your documentation to the web.

-   :material-map-legend: **Documentation Layout**
    [:octicons-arrow-right-24: View Layout](https://www.mkdocs.org/user-guide/configuration/#nav){ .md-button }

    Configure the navigation and global site structure.

-   :material-forum: **GitHub Discussions**
    [:octicons-arrow-right-24: Join Discussions](https://github.com/mkdocs/mkdocs/discussions){ .md-button }

    Ask questions and engage with the community.

-   :material-alert-circle: **GitHub Issues**
    [:octicons-arrow-right-24: View Issues](https://github.com/mkdocs/mkdocs/issues){ .md-button }

    Report bugs or request new features.

-   :material-card-text: **Site Name**
    [:octicons-arrow-right-24: View Settings](https://www.mkdocs.org/user-guide/configuration/#site_name){ .md-button }

    Define the title of your project and browser tab.

-   :material-brush: **Theme**
    [:octicons-arrow-right-24: View Theme](https://www.mkdocs.org/user-guide/configuration/#theme){ .md-button }

    Customise the look and feel of your documentation.

-   :material-book-open-variant: **User Guide**
    [:octicons-arrow-right-24: Open Guide](https://www.mkdocs.org/user-guide/){ .md-button }

    The complete manual for all MkDocs features.

</div>

---

<div class="grid cards cols-3" markdown>

-   <span style="color: #2094f3">:material-download:</span> **Installation Guide**
    [:octicons-arrow-right-24: View Guide](https://github.com/mkdocs/mkdocs/blob/master/docs/user-guide/installation.md){ .md-button style="border-color: #2094f3; color: #2094f3" }

    Step-by-step instructions to get MkDocs up and running.

-   <span style="color: #2094f3">:material-cog:</span> **Configuration (docs_dir)**
    [:octicons-arrow-right-24: View Config](https://github.com/mkdocs/mkdocs/blob/master/docs/user-guide/configuration.md#docs_dir){ .md-button style="border-color: #2094f3; color: #2094f3" }

    Learn how to set up your source directory structure.

-   <span style="color: #2094f3">:material-rocket-launch:</span> **Deploying Your Docs**
    [:octicons-arrow-right-24: View Guide](https://www.mkdocs.org/user-guide/deploying-your-docs/){ .md-button style="border-color: #2094f3; color: #2094f3" }

    How to publish your documentation to the web.

-   <span style="color: #4caf50">:material-map-legend:</span> **Documentation Layout**
    [:octicons-arrow-right-24: View Layout](https://www.mkdocs.org/user-guide/configuration/#nav){ .md-button style="border-color: #4caf50; color: #4caf50" }

    Configure the navigation and global site structure.

-   <span style="color: #4caf50">:material-forum:</span> **GitHub Discussions**
    [:octicons-arrow-right-24: Join Discussions](https://github.com/mkdocs/mkdocs/discussions){ .md-button style="border-color: #4caf50; color: #4caf50" }

    Ask questions and engage with the community.

-   <span style="color: #4caf50">:material-alert-circle:</span> **GitHub Issues**
    [:octicons-arrow-right-24: View Issues](https://github.com/mkdocs/mkdocs/issues){ .md-button style="border-color: #4caf50; color: #4caf50" }

    Report bugs or request new features.

-   <span style="color: #ff9800">:material-card-text:</span> **Site Name**
    [:octicons-arrow-right-24: View Settings](https://www.mkdocs.org/user-guide/configuration/#site_name){ .md-button style="border-color: #ff9800; color: #ff9800" }

    Define the title of your project and browser tab.

-   <span style="color: #ff9800">:material-brush:</span> **Theme**
    [:octicons-arrow-right-24: View Theme](https://www.mkdocs.org/user-guide/configuration/#theme){ .md-button style="border-color: #ff9800; color: #ff9800" }

    Customise the look and feel of your documentation.

-   <span style="color: #ff9800">:material-book-open-variant:</span> **User Guide**
    [:octicons-arrow-right-24: Open Guide](https://www.mkdocs.org/user-guide/){ .md-button style="border-color: #ff9800; color: #ff9800" }

    The complete manual for all MkDocs features.

</div>

!!! recommendation "Second Law of Thermodynamics"

    - The mathematical expression of the Second Law of Thermodynamics is often presented in terms of the change in entropy (\(\Delta S\)) for an isolated system or the universe.

    - Here are examples of the MathJax code for common formulations of the Second Law: General Statement (Entropy of the Universe) The most common and general mathematical statement is that the total entropy of an isolated system (the universe) can never decrease.

    ---

    MathJax Code (inline):

    Renders as: $\Delta S_{\text{univ}} \ge 0$

    ---

    $$\Delta S_{\text{total}} = \Delta S_{\text{sys}} + \Delta S_{\text{surr}} \geq 0$$

    ---

    For a System and its Surroundings:

    The total entropy change is the sum of the changes in the system and the surroundings, which must be greater than or equal to zero.

    MathJax Code (display mode):

    Renders as:  $\Delta S_{\text{total}} = \Delta S_{\text{sys}} + \Delta S_{\text{surr}} \geq 0$

    ---

    For any process, the change in entropy of a system is greater than or equal to the heat transfer (\(Q\)) divided by the absolute temperature (\(T\)). The equality holds for reversible processes, and the inequality for irreversible (real spontaneous) processes.

    MathJax Code (inline)

    Renders as: $dS \ge \frac{\delta Q}{T}$
    

## Practical Diagrams

!!! recommendation "Practical Diagrams"
    - There are a few diagrams that we feel do not work well for us, and we thought it useful to share why. The main reason is that a few of the diagrams are a bit impractical to use due to sizing and scaling issues. While there may be a way to massage them to work, we have not currently invested any time in workarounds for these diagrams.
    
    - Some of the less practical examples may work better if they were pre-rendered and included as an image instead. This seems to be what Mermaid does in their own documents.
    
---

Flowcharts

```mermaid
graph TD
    A[Hard] -->|Text| B(Round)
    B --> C{Decision}
    C -->|One| D[Result 1]
    C -->|Two| E[Result 2]
```

---

Sequence Diagrams

```mermaid
sequenceDiagram
    participant Alice
    participant Bob
    Alice->>John: Hello John, how are you?
    loop Healthcheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts <br/>prevail!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!
```

---

Class Diagrams

```mermaid
classDiagram
    Class01 <|-- AveryLongClass : Cool
    Class03 *-- Class04
    Class05 o-- Class06
    Class07 .. Class08
    Class09 --> C2 : Where am i?
    Class09 --* C3
    Class09 --|> Class07
    Class07 : equals()
    Class07 : Object[] elementData
    Class01 : size()
    Class01 : int chimp
    Class01 : int gorilla
    Class08 <--> C2: Cool label
```

---

Entity Relationships

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE-ITEM : contains
    CUSTOMER }|..|{ DELIVERY-ADDRESS : uses
```

---

State Diagrams

```mermaid
stateDiagram
    [*] --> First
    First --> Second
    First --> Third

    state First {
        [*] --> fir
        fir --> [*]
    }
    state Second {
        [*] --> sec
        sec --> [*]
    }
    state Third {
        [*] --> thi
        thi --> [*]
    }
```

---

Pie

```mermaid
pie
    title Key elements in Product X
    "Calcium" : 42.96
    "Potassium" : 50.05
    "Magnesium" : 10.01
    "Iron" :  5
```

---

??? desc "Click to see Code"

    ````
    ``` py linenums="1"
    def bubble_sort(items):
        for i in range(len(items)):
            for j in range(len(items) - 1 - i):
                if items[j] > items[j + 1]:
                    items[j], items[j + 1] = items[j + 1], items[j]
    ```
    ````
    

``` py linenums="1"
def bubble_sort(items):
    for i in range(len(items)):
        for j in range(len(items) - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
```

``` py linenums="1"
def bubble_sort(items):
    for i in range(len(items)):
        for j in range(len(items) - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
```

###### Table Reference: systemctl

<div class="systemctl-table" markdown>

| Action | Command | Note |
|--------|---------|------|
| Analyzing the system state |||
| **Show system status** | `systemctl status` | |
| **List running** units | `systemctl` or `systemctl list-units` | |
| **List failed** units | `systemctl --failed` | |
| **List installed** unit files[^sc1] | `systemctl list-unit-files` | |
| **Show process status** for a PID | <code>systemctl status <i>pid</i></code> | [cgroup slice](https://wiki.archlinux.org/title/Cgroups "Cgroups"), memory and parent |

| Checking the unit status |||
| **Show a manual page** associated with a unit | <code>systemctl help <i>unit</i></code> | as supported by the unit |
| **Status** of a unit | <code>systemctl status <i>unit</i></code> | including whether it is running or not |
| **Check** whether a unit is enabled | <code>systemctl is-enabled <i>unit</i></code> | |

| Starting, restarting, reloading a unit |||
| **Start** a unit immediately | <code>systemctl start <i>unit</i></code> as root | |
| **Stop** a unit immediately | <code>systemctl stop <i>unit</i></code> as root | |
| **Restart** a unit | <code>systemctl restart <i>unit</i></code> as root | |
| **Reload** a unit and its configuration | <code>systemctl reload <i>unit</i></code> as root | |
| **Reload systemd manager** configuration[^sc2] | `systemctl daemon-reload` as root | scan for new or changed units |

| Enabling a unit |||
| **Enable** a unit to start automatically at boot | <code>systemctl enable <i>unit</i></code> as root | |
| **Enable** a unit to start automatically at boot and **start** it immediately | <code>systemctl enable --now <i>unit</i></code> as root | |
| **Disable** a unit to no longer start at boot | <code>systemctl disable <i>unit</i></code> as root | |
| **Reenable** a unit[^sc3] | <code>systemctl reenable <i>unit</i></code> as root | i.e. disable and enable anew |

| Masking a unit |||
| **Mask** a unit to make it impossible to start[^sc4] | <code>systemctl mask <i>unit</i></code> as root | |
| **Unmask** a unit | <code>systemctl unmask <i>unit</i></code> as root | |

</div>

[^sc1]: Lists every unit file installed on disk with its enabled state, including units that are not currently loaded. `systemctl list-units` only shows units that are loaded in memory.
[^sc2]: Run this after creating or editing unit files or drop-ins so systemd re-reads them. It does not restart services that are already running.
[^sc3]: Equivalent to a disable followed by an enable. It recreates the unit's symlinks from its current `[Install]` section, which is useful after that section has changed.
[^sc4]: Masking links the unit to `/dev/null`, so it cannot be started manually or pulled in as a dependency. This is stronger than disabling, and `unmask` reverses it.


!!! desc "Mermaid Blocks"

    === "Block1"

        ```mermaid
        graph TD
        A[Test A] --> B((Test B)) --> C[Test C] --> D((Test D))
        ```

    === "Block2"

        ```mermaid
        graph TD
        E --> F --> G --> H
        ```
        
    === "Block3"

        ```mermaid
        %%{init: {"securityLevel": "loose"}}%%
        flowchart TD
            Start((Start)) --> Q1{Condition A?}
            Q1 -- No --> OutA([Outcome A])

            %% THE TOOLTIP LAYER
            %% You need a '#' (placeholder link) for the tooltip to trigger
            click Start "#" "This is the start of the journey!"
            click Q1 "#" "Check logs for Condition A."
            click OutA "#" "This is a failure path."
        ```

!!! desc "Mermaid Blocks"

    === "Block1"

        ```mermaid
        graph TD
        Q1{Condition A?} --> A --> B
        ```
        
    === "Block2"

        ```mermaid
        graph TD
        Start((🚀 Project Launch)) --> OutD([Outcome D])
        ```
       
    === "Block3"

        ```mermaid
        graph TD
        Q1{Condition A?} --> OutB([🎉 DEPLOY <br/>Live to Prod]) --> OutC([⏳ QUEUE <br/>Wait for Sprint])
        ```
        
---

### MailCraft `DarkStyle::Slate` Theme Patch & Native Arch Build Summary

### 1. Overview & Goal

!!! desc "1. Overview & Goal"

    Added a mid-tone **Slate** dark-theme variant (`DarkStyle::Slate`) to **MailCraft `v0.16.0`** (`UCSLabs/mailcraft`) on Arch Linux (GNOME Wayland). It sits between the very dark Neutral/Blue greys and the white Light theme (upstream issue `#1203`). It was built natively alongside the existing Flatpak install (`io.github.billsecond.mailcraft`), tested, and a comment offering it was posted on `#1203` (2026-12-02), asking whether a pull request would be welcome.
    
    ---
    
    **Status (2026-12-06, evening):** the native copy has a working **theme manager** of its own (section 8), built after benandez said #1203 was widening into one, and every theme now has a **coloured title bar** that can be switched off, a **warm paper Light theme** and a **dark window frame** under the Light bar (section 9). **Status (2026-12-04):** benandez replied on #1203 that it is widening into a **theme manager** (themes as data, a coloured title bar and ribbon tabs, mid-tone themes like Slate, chosen in File › Options › Personalise, same contrast checks, colours only). John offered to test it. **No pull request is planned.** Meanwhile the native copy has gone further than the posted version: a coloured title bar, a proper Slate High contrast, and two small layout tweaks (section 7). The Flatpak is untouched.
    

---

### 2. Step-by-Step Build & Patch Log

### Step 1: Clone Upstream Repository

!!! git "Step 1: Clone Upstream Repository"

    Cloned the official repository locally into `~/mailcraft` without touching the Flatpak install or mailbox data:
        
    ```bash
    git clone https://github.com/UCSLabs/mailcraft
    cd mailcraft
    ```
    
### Step 2: Implement `DarkStyle::Slate` (`crates/ui-egui/src/theme/blue.rs`)

!!! deep-dive "Step 2: Implement `DarkStyle::Slate`"

    Extended the existing `DarkStyle` enum (File › Options › General › **Dark theme**, `ui.json`, and the `ui.darkStyle` command) with a third `Slate` variant:
    
    * `DarkStyle::Slate` (`"slate"` / `"Slate"`) added to `DarkStyle::ALL`.
    
    * `Accent::ink_on_slate()`: calibrated Blue, Teal, Violet and Graphite accent rows; Custom accents are fitted to the Slate greys; **High contrast uses Blue grey's rows**.
    
    * `Tokens::dark_slate()`: a mid-tone palette, starting from Blue grey and setting every grey it would otherwise inherit:
    * **Window / Nav / Status Bar:** `#252A34`
    * **Folder / Backstage Panel:** `#2B313D`
    * **Reading Pane / Message List:** `#323846`
    * **Ribbon / Menus:** `#3A4151`
    * **Hover / Pressed:** `#41495B` / `#4D576B`
    * **Borders / Strong border / Rules:** `#454E61` / `#647089` / `#525C72`
    * **Input border:** `#939FB4`
    * **Dim / Disabled text:** `#CBD2DF` / `#9BA4B8`
    * **Added in the follow-up fixes:** progress/slider track `#525C72`, faint border `#3A4252`, unfocused selection `#2D3544` with edge `#7A87A3`
    
    > **High contrast:** originally Slate fell back to Blue grey's near-black greys. It now has its own High contrast greys (section 7, patch 4).
    

### Step 3: Wire Into WCAG Contrast Tests (`crates/ui-egui/src/theme_contrast_tests.rs`)

!!! recommendation "Step 3: Wire Into `WCAG` Contrast Tests"

    Added `DarkStyle::Slate` to the preset accents, the custom accent sweep and the high-contrast variants, then ran:
        
    ```bash
    cargo test -p mailcraft-ui-egui theme_contrast_tests
    ```
    
    * **Result:** `test result: ok. 7 passed; 0 failed`.
    
### Step 4: Review & Follow-up Fixes (2026-12-02)

!!! desc "Step 4: Review & Follow-up Fixes (2026-12-02)"

    A review of the first patch found, and a second patch (`slate-fixes-code.patch`) fixed:
    
    1. Four greys Slate had inherited from Blue grey and left faint on its lighter background (track, faint border, unfocused selection and its edge)  are now set for Slate.
    
    2. `dark_slate()` had been inserted between `high_contrast_blue()` and its doc comment; moved so each keeps the right comment.
    
    3. `blue.rs` now passes `cargo fmt`; the accent code is tidied; a duplicated `overdue` line is gone.
    
    4. The header comment in `blue.rs`, the **Dark theme** tooltip (`backstage.rs`), the `ui.darkStyle` command list (`lib.rs`) and `docs/control-protocol.md` now mention Slate and the High contrast behaviour.
    
    5. New test `theme_dark_style_tests::the_slate_style_is_a_lighter_blue_grey`.
    
    ---
    
    Applying it to the clone:
        
    ```bash
    cd ~/mailcraft
    git apply --check ~/Downloads/New_MailCraft/mailcraft-slate-fixes/slate-fixes-code.patch
    git apply ~/Downloads/New_MailCraft/mailcraft-slate-fixes/slate-fixes-code.patch
    cargo test -p mailcraft-ui-egui theme_
    ```
    
    * **Result:** `61 passed; 0 failed` (includes the new Slate test).
    
    A second patch, `slate-fixes-translations.patch` (draft translations of "Slate" and the new tooltip in all 16 languages, marked `#, fuzzy`), did **not** apply: the clone is older than current `main`. It is not needed for English and can be redone after `git pull`.
    
### Step 5: Update Rust Toolchain & Compile Native Release Binary

!!! desc "Step 5: Update Rust Toolchain & Compile Native Release Binary"

    The Rust toolchain is Arch's `rust` package, at `1.100.1` (the latest in the repositories as of 2026-12-02; the project needs `>= 1.95`). Check or update it with pacman:
        
    ```bash
    pacman -Q rust
    sudo pacman -Syu
    ```
    
    Then build and install:

     ```bash
    cargo build --release -p mailcraft && cp ~/mailcraft/target/release/mailcraft ~/.local/bin/mailcraft-native
    ```
    
    * **Result:** built cleanly (about 3 minutes). Close the native app before copying over it.
    
### Step 6: Install Native Binary & Desktop Launcher (Side-by-Side)

!!! desc "Step 6: Install Native Binary & Desktop Launcher `Side-by-Side`"

    Installed separately from the Flatpak so both coexist, with separate data directories (`~/.local/share/mailcraft` vs `~/.var/app/io.github.billsecond.mailcraft/`):
    
    * **Binary:** `~/.local/bin/mailcraft-native`
    
    * **Desktop Entry:** `~/.local/share/applications/mailcraft-native.desktop` (`MailCraft (Native)`)
    
---

### Step 7: Check the Result

!!! desc "Step 7: Check the Result"

    * File › Options › General › **Dark theme** shows **Slate**; mailbox, reading pane and compose window look as intended (screenshot posted on `#1203`).
    
    * Copy and paste works in the native build. The Flatpak XWayland override below applies **only** to the Flatpak.
    
---

### 3. Related Fix: Copy/Paste in the Flatpak (Wayland)

!!! instruction "3. Related Fix: Copy/Paste in the Flatpak `Wayland`"

    Running the Flatpak through XWayland fixed copy and paste:
    
    ```zsh
    flatpak override --user --nosocket=wayland --socket=x11 --unset-env=WAYLAND_DISPLAY io.github.billsecond.mailcraft
    ```
    
    Check it:

    ```zsh
    flatpak override --user --show io.github.billsecond.mailcraft
    ```
    
    Undo (clears **all** user overrides for MailCraft):

    ```zsh
    flatpak override --user --reset io.github.billsecond.mailcraft
    ```
    
    The override survives updates (it is stored separately from the app). Reported on issue `#2048`.
    
---

### 4. Archived Artifacts (`/home/johnpc/Downloads/New_MailCraft`)

| File | Description |
| :--- | :--- |
| `mailcraft-slate-theme.zip` | The first patch (`mailcraft-slate-theme.patch`) plus the modified `blue.rs` and `theme_contrast_tests.rs`. |
| `mailcraft-slate-fixes.zip` | Follow-up: `slate-fixes-code.patch` (applied) and `slate-fixes-translations.patch` (needs a newer clone). |
| `slate-titlebar.zip`, `ribbon-gap.patch`, `strip-gap.patch`, `slate-high-contrast.patch` | The four later patches (section 7). |
| `slate-colours.md` | Every Slate colour, as data. |
| `theme-files-step1.patch` to `theme-files-step4.patch` | The theme manager (section 8). |
| `themes-guide.md` | A short guide to writing a theme file. |
| `ContrastTestsPassed.txt` | `cargo test -p mailcraft-ui-egui theme_contrast_tests` output: `7 passed; 0 failed`. |
| `FinalCargoBuild.txt` | `cargo build --release -p mailcraft` log for `v0.16.0`. |

---

### 5. Submitting It: What the Project Requires

!!! desc "5. Submitting It: What the Project Requires"

    From `CONTRIBUTING.md` and `CLA.md`:
    
    * **Ask first.** A new feature not already planned needs a yes in the issue before building a pull request. The comment on `#1203` does this.
    
    * **Sign the CLA** once, by commenting on the first pull request: `I have read the MailCraft CLA and I agree to it.` You keep your copyright, and it lets UCS Care Group Limited also release MailCraft under other terms. Read `CLA.md` first.
    
    * **No AI co-author lines** in commits or pull requests. End commit messages with: `Human-reviewed, AI-assisted, nobody's mailbox harmed.`
    
    * **Rebase on current `main`**, add a release-notes fragment (`packaging/release-notes.d/new/<issue>.md`), refresh the translations with `cargo xtask i18n`, and make sure `cargo xtask ci` passes.
    
---

### 6. Comment Posted on Issue `#1203` (2026-12-02)

!!! desc "6. Comment Posted on Issue `#1203` `(2026-12-02`"

    ```markdown
    Following up on my comment above: thanks for considering this. I wanted a softer dark theme for my own use, so I built a mid-tone "Slate" option on 0.16.0 as a third choice under File › Options › General › Dark theme, beside Neutral grey and Blue grey.
    
    It works on my machine (native build, Arch Linux, GNOME), and the contrast tests pass.
    
    The colours, in case they're useful:
    
    - Window, navigation and status bar: `#252A34`
    - Folder pane: `#2B313D`
    - Message list and reading pane: `#323846`
    - Ribbon and menus: `#3A4151`
    - Borders: `#454E61`
    
    A screenshot is attached.
    
    Would a pull request for this be welcome? If so, I'd follow your contributing guide and sign the CLA. If you'd rather design this differently, or not add a new style, that's fine too. I'm happy to leave it with you.
    ```
    
    **Next:** wait for the theme manager (updates come by email) and test it. A pull request is only needed if John changes his mind; then: `git pull`, redo the translations patch, add the release-notes fragment, run `cargo xtask ci`.
    
---

### 7. Later Work on the Native Copy (2026-12-04)

!!! desc "7. Later Work on the Native Copy `2026-12-04`"

    Four small patches, applied in this order on top of the first two (`cd ~/mailcraft` first; each: `git apply --check <patch> && git apply <patch>`). John's clone has all of them applied.
    
    1. **`slate-titlebar.patch`** (in `slate-titlebar.zip`): the title bar and tab strip become a darker shade of the accent, darkened until the text on it reads at 4.6:1 (Blue `#4A6F9C`, Teal `#2C7970`, Violet `#70669C`, Graphite `#666E77`). High contrast keeps the window colour. New test `the_slate_title_bar_is_a_shade_of_the_accent_and_its_text_reads`.
    
    2. **`ribbon-gap.patch`** (`ribbon.rs`, one line): the main window's ribbon had no gap on its left but 8 px on its right and bottom; now `band(..., 8)`, like the composer window. Layout, so native copy only.
    
    3. **`strip-gap.patch`** (`ribbon.rs`, 8 lines): an 8 px band of the window colour under the coloured strip, so it doesn't run into the folder pane and list. Added only when the strip differs from the window colour, so other themes are unchanged. Layout, native copy only.
    
    4. **`slate-high-contrast.patch`** (`blue.rs`, tests): `high_contrast_slate()` gives Slate its own High contrast greys (colours in `slate colours.md`, section 4); brighter reds to keep 7:1 on the lighter greys. Test updated: Slate High contrast is lighter than Blue grey's and shares its accent rows. **62 theme tests pass.**
    
    Rebuild and install after any patch (close MailCraft (Native) first):
    
    ```bash
    cd ~/mailcraft && cargo build --release -p mailcraft && cp target/release/mailcraft ~/.local/bin/mailcraft-native
    ```
    
    Check it under File › Options › General: **Dark theme** Slate, **High contrast** on or off, and the four accents. All four accents look right in both modes (seen on screen).
    
    **Colour list:** `slate-colours.md` has every colour, ready for the theme manager. Offer it to benandez only if John wants.
    
    **Still open:**
    
    * `git pull`: the work is now committed on the branch `john-theme`, so use `git pull --rebase` from there, and expect clashes in the theme files (section 8). Warn before pulling.
    
    * The translations patch (`slate-fixes-translations.patch`) needs a newer clone; redo it after a pull.
    
    * Test the theme manager when benandez has a build.
    
---

### 8. The Theme Manager in the Native Copy (2026-12-05 to 06)

!!! desc "8. The Theme Manager in the Native Copy `2026-12-05 to 06`"

    John decided to build a theme manager for his native copy only, in four steps (he can use it now and does not depend on UCSLabs). Everything is committed on the branch `john-theme` in `~/mailcraft`, on top of `main` (`d914177fb`):
        
    | Commit | Step | What it adds |
    | :--- | :--- | :--- |
    | `c3c9b0875` | (before) | Slate, coloured title bar, ribbon gaps, Slate High contrast |
    | `a816e17cd` | 1 | `theme/user_theme.rs`: a TOML theme format and loader; `theme/themes/slate.toml` is Slate as a file (a test proves it equals the built-in palette); `toml` becomes a normal dependency of `ui-egui` |
    | `8ca7aaf3c` | 2 | Theme files in `~/.config/mailcraft/themes/*.toml` are read at start-up and listed in **Dark theme** (`DarkStyle::User(n)`, saved as `user:<file name>`); `accents = ...` picks the accent rows; fixed the `ui.darkStyle` error text and a stale comment |
    | `3892bd763` | 3 | `theme/contrast.rs`: the contrast rules copied from `theme_contrast_tests.rs` (a new test fails if they ever differ); each theme is checked in all four accents; a failing theme is still usable, shown as **Name (!)** with the rules it misses on hover, and in `mailcraft.log` |
    | `043d9b20c` | 4 | `accent_title_bar = true` in a theme file gives the title bar and tab strip the accent's shade, as Slate has |
    
    **Design decisions:** colours only (benandez's rule); themes are data, not code; a theme that misses the contrast rules is flagged, not refused (a project version would probably refuse); High contrast draws a theme as its base is drawn; themes are read once at start-up; and the Flatpak is untouched. 97 theme tests pass.
    
    **How it was tested on screen:** `my-slate.toml` (a copy of Slate named "My Slate", with a purple ribbon and `accent_title_bar = true`) shows a teal title bar with a purple ribbon; a deliberately bad `too-grey.toml` was shown as **Too Grey (!)** and then deleted.
    
    **The file format** is in `themes-guide.md`.
    
    **Maintaining it:** because the theme code is mostly in new files, a later `git pull --rebase` clashes only where upstream edits `blue.rs`, `theme.rs`, `backstage.rs`, `lib.rs` or `theme_contrast_tests.rs`. If benandez ships his own theme manager, port Slate's colours (`slate-colours.md`) into it and drop ours.
    
---

#### 9. Coloured Title Bar for Every Theme, Warm Light Paper, Dark Window Frame (2026-12-06)

!!! desc "9. Coloured Title Bar for Every Theme, Warm Light Paper, Dark Window Frame `2026-12-06`"

    Three further changes on the branch `john-theme`, all for the native copy only (colours and one window setting; the Flatpak is untouched):
    
    | Commit | What it does |
    | :--- | :--- |
    | `0a88e8dac` | **Coloured title bar as the normal look.** Neutral grey, Blue grey, Slate and theme files get the accent-shaded title bar and tab strip by default. New tick box **Coloured title bar** (File > Options > General, after High contrast; on by default) and command `ui.titleBar {"coloured": bool}`. `accent_title_bar` in a theme file now defaults to `true`. High contrast always has a plain bar. |
    | `5474492bb` | **The same for the Light theme.** The bar is a darker shade of the accent with white words and icons (`Tokens::on_bar`). Fixed "Search commands" and the greyed-out Undo/Redo, which were dark and faint on the bar: widgets now take the bar's colours (`icon_button_in`, `icon_text_button_in`) and disabled items are a step from the bar toward the ink (3:1 or better). Checked in all four accents. |
    | `d0a4c2710` | **Warm paper for Light.** The Light theme's whites and cool greys become a soft warm tone to cut the glare: window `#ECE9E1`, panes `#F5F2EB`, ribbon, fields and menus `#F9F7F1` (borders, hover and pressed greys warmed to match, same order of layers). The page behind a message in Light is the same tone. **Classic Light and High contrast stay white.** The function is `Tokens::warm()`. |
    | (next commit after `d0a4c2710`) | **Dark window frame.** Under the Light theme with the coloured bar on, MailCraft asks the window for a dark frame (`Options::sync_window_theme` off, `SetTheme(Dark)` sent for the main window), so the strip with the close button above the bar blends in. Everything else follows the interface as before. |
    
    **How it was tested on screen:** the Light theme in Blue, Teal, Violet and Graphite (white words read well on all four), the warm paper with the message list and reading pane, and the dark frame over the teal bar.
    
    **Things to remember**
    
    * `~/.local/bin/mailcraft-native` is a separate copy: after each build run `cp ~/mailcraft/target/release/mailcraft ~/.local/bin/mailcraft-native`.
    
    * Classic Light is left as it was on purpose, for people who want the plain white look.
    
    * A message with its own white background still shows white on the warm page.
    
    * The full test suite passed (2937 tests) after the warm paper change.
    
---

### MailCraft "Slate" colour list, with a coloured title bar

!!! desc "MailCraft "Slate" colour list, with a coloured title bar"

    A mid-tone dark theme for MailCraft 0.16.0, written as plain colour data, ready to be turned into a theme file for the theme manager discussed in `UCSLabs/mailcraft#1203`. Colours only; the classic layout is unchanged.
    
    > **Status:** everything here is built and tested in the native Slate build, and has been seen on screen (2026-12-04): the greys, the accent rows, the coloured title bar and tab strip, and a Slate High contrast variant (section 4). The title bar values in section 3 are the built ones, in the dark text `#F1F4F9` (not pure white) at 4.6:1 or better.
    
### 1. Greys (as built)

!!! desc "1. Greys `as built`"

    | Role | Colour |
    | :--- | :--- |
    | Window, navigation, status bar, tab strip, canvas | `#252A34` |
    | Folder pane, lane, backstage column | `#2B313D` |
    | Message list, reading pane, input fields | `#323846` |
    | Ribbon, menus | `#3A4151` |
    | Hover | `#41495B` |
    | Pressed | `#4D576B` |
    | Border | `#454E61` |
    | Strong border | `#647089` |
    | Faint border | `#3A4252` |
    | Rule, slider/progress track | `#525C72` |
    | Input border, field edge | `#939FB4` |
    | Text (dim, group labels) | `#CBD2DF` |
    | Text (disabled) | `#9BA4B8` |
    | Selected row | `#28364F` |
    | Selected row, window not focused | `#2D3544` (edge `#7A87A3`) |
    | Flagged row | `#49353D` |
    | Outside working hours | `#2D3340` |
    | Today | `#243654` |
    | Quiet pill | `#3C4455` |
    
### 2. Status and icon colours (as built)

!!! desc "2. Status and icon colours `as built`"

    | Role | Colour |
    | :--- | :--- |
    | Red, icon red | `#FF9494` |
    | Green, icon green | `#72D49E` |
    | Orange | `#F7B267` |
    | Blue | `#8FB8FF` |
    | Overdue | `#FFB3B3` |
    | Icon yellow | `#F2C65A` |
    | Icon purple | `#C6AEFF` |
    
### 3. Accents (as built), plus the proposed title bar

!!! desc "3. Accents `as built`, plus the proposed title bar"

    | Accent | Accent | Accent text | Text on accent | Soft fill | Soft text | Selection | Today | **Title bar (built)** |
    | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
    | Blue | `#7AB6FF` | `#A8D0FF` | `#08132B` | `#263B63` | `#DCEAFF` | `#28364F` | `#243654` | `#4A6F9C` |
    | Teal | `#52E0CF` | `#8CECE0` | `#04201D` | `#184542` | `#D2F8F3` | `#1D363A` | `#1B3E44` | `#2C7970` |
    | Violet | `#B8A8FF` | `#D2C8FF` | `#150C3D` | `#352C68` | `#E6E0FF` | `#2D2850` | `#312A60` | `#70669C` |
    | Graphite | `#B0BDCE` | `#D2DBE6` | `#0F1722` | `#343F50` | `#E6ECF2` | `#2B3442` | `#2E3848` | `#666E77` |
    | Custom | worked out from the chosen colour | | | | | | | the chosen colour, darkened until white text passes |
    
### Why the title bar is not the accent colour itself

!!! desc "Why the title bar is not the accent colour itself"

    In Slate the accents are light, so they read well as text and buttons on the dark greys, but light text on them fails MailCraft's text rule of 4.5:1 (Teal manages only about 1.6:1). The title bar and tab strip are therefore a darker shade of the accent, found by darkening it step by step until the text on it reaches 4.6:1:
    
    | Accent | Title bar and tab strip | Text `#F1F4F9` on it |
    | :--- | :--- | :--- |
    | Blue | `#4A6F9C` | 4.71:1 |
    | Teal | `#2C7970` | 4.67:1 |
    | Violet | `#70669C` | 4.68:1 |
    | Graphite | `#666E77` | 4.69:1 |
    
### Rules for the coloured title bar and tabs

!!! desc "Rules for the coloured title bar and tabs"

    * On by default in every theme (Neutral grey, Blue grey, Slate, theme files and the Light theme); the **Coloured title bar** tick box in File > Options > General turns it off, and High contrast always has a plain bar.
    
    * Title bar and tab strip: the accent darkened until the text reads (4.6:1 or better).
    
    * A custom accent is darkened the same way.
    
    * An 8 px band of the window colour (`#252A34`) sits under the strip, so it doesn't run into the panes. This is a layout detail of the native build, not colour data.
    
### 4. High contrast

!!! desc "4. High contrast"

    Slate has its own High contrast greys (built, 2026-12-04), a notch deeper than normal Slate, with whiter text and firmer borders. The title bar and strip keep the window colour. It passes all of the contrast tests, including the stricter 7:1 High contrast rule.
    
    | Role | Colour |
    | :--- | :--- |
    | Window, navigation, status bar, title bar, tab strip | `#1C2029` |
    | Folder pane, lane | `#20252F` |
    | Message list, reading pane, input fields | `#262B37` |
    | Ribbon, menus | `#2D3341` |
    | Hover / pressed | `#3C455A` / `#535E75` |
    | Border / strong border | `#BDC7DA` / `#CDD5E3` |
    | Input border | `#C6CEDC` |
    | Rule, faint border | `#7A86A0` |
    | Track | `#66718A` |
    | Text (dim, group labels) / disabled | `#E8ECF4` / `#A9B2C4` |
    | Flagged row | `#432E35` |
    | Red / overdue | `#FFA3A3` / `#FFBABA` |
    | Outside working hours | `#20252E` |
    
    Accent rows in High contrast are Blue grey's High contrast rows.
    
### 5. Checks any theme must pass (from `theme_contrast_tests.rs`)

!!! desc "5. Checks any theme must pass (from `theme_contrast_tests.rs`)"

    * Text 4.5:1 against whatever sits behind it.
    
    * Icons and control outlines 3:1.
    
    * Disabled controls are exempt.
    
    * Each accent has its own row, and a custom accent is worked out to pass.
    
### 6. As a theme file

!!! desc " 6. As a theme file"

    Slate is also written as a theme file, `crates/ui-egui/src/theme/themes/slate.toml` in the native copy, with `accents = "slate"` and `accent_title_bar = true`. Colours that follow others (group labels, the hover shades, the field edge) are worked out, so the file lists fewer colours than the tables above. The format is in `themes-guide.md`.
    
## MailCraft theme files: a short guide

!!! pied-piper ""
    A theme file is a small text file that sets MailCraft's colours. It works in the native build with the theme manager patches (`theme-files-step1` to `step4`). Colours only: the layout is unchanged.
    
### 1. Where theme files go

!!! desc "1. Where theme files go"

    * The folder is `~/.config/mailcraft/themes/`. Make it with `mkdir -p ~/.config/mailcraft/themes`.
    
    * Each file ends in `.toml`. The file name (without `.toml`) is what MailCraft saves your choice under, so don't rename a theme you are using.
    
    * **MailCraft reads the folder when it starts.** After editing a file, close MailCraft and start it again.
    
    * Your themes appear in **File › Options › General › Dark theme**, after Neutral grey, Blue grey and Slate.
    
    * To test a folder somewhere else, start MailCraft with `MAILCRAFT_THEMES=/some/folder`.
    
### 2. The quickest start

!!! desc "2. The quickest start"

    Copy Slate and change it:
    
    ```zsh
    mkdir -p ~/.config/mailcraft/themes
    cp ~/mailcraft/crates/ui-egui/src/theme/themes/slate.toml ~/.config/mailcraft/themes/my-theme.toml
    ```
    
    Change the `name` line, change a colour or two, restart MailCraft, and pick your theme.
    
### 3. The settings at the top of the file

!!! desc "3. The settings at the top of the file"

    | Setting | What it does |
    | :--- | :--- |
    | `name = "My Theme"` | The name in the picker. Required. |
    | `base = "blue"` | The palette you start from: `"neutral"` or `"blue"` (Blue grey). Any colour you leave out keeps the base's. Default `"blue"`. |
    | `accents = "slate"` | Which set of accent colours (Blue, Teal, Violet, Graphite) fits your greys: `"neutral"`, `"blue"` or `"slate"`. Left out, it follows `base`. |
    | `accent_title_bar = false` | The title bar and tab strip are the colours in the file. Left out, this is `true`: they become a darker shade of the accent, with readable text on them, like Slate. Whatever the file says, the **Coloured title bar** tick box (File > Options > General) turns the coloured bar off for everyone, and High contrast always has a plain bar. |
    
    Anything else at the top of the file is rejected as an unknown setting.
    
### 4. The colours

!!! desc "4. The colours"

    Under `[colours]`, one line per colour: `name = "#rrggbb"`. A name that doesn't exist, or a value that isn't `#rrggbb`, makes MailCraft skip the file and write the reason to `mailcraft.log`. Every problem in a file is reported, not only the first.
    
    The main ones, as Slate uses them:
    
    | Colour | Where it shows |
    | :--- | :--- |
    | `canvas`, `nav`, `status_bar` | The window, the left module bar, the status bar; what shows between panes |
    | `title_bar`, `tab_strip` | The title bar and the row of ribbon tabs (used only when the bar is plain: `accent_title_bar = false`, or the tick box off) |
    | `panel`, `lane`, `backstage_column` | The folder pane and similar side panels |
    | `surface`, `input` | The message list, the reading pane, input fields |
    | `ribbon`, `menu` | The ribbon and menus |
    | `hover`, `pressed` | A button under the pointer, and pressed |
    | `border`, `border_strong`, `border_faint`, `rule`, `track`, `input_border` | Outlines, dividing lines, scroll and slider tracks, field edges |
    | `text`, `text_dim`, `text_disabled` | Normal, dimmer and disabled text |
    | `selection`, `selection_unfocused`, `selection_edge_unfocused` | The selected message, with and without focus |
    | `flagged_row`, `off_hours`, `today`, `pill_quiet` | Flagged messages, calendar shading, small pills |
    | `red`, `green`, `orange`, `blue`, `overdue` | Status colours |
    | `icon_red`, `icon_yellow`, `icon_green`, `icon_purple` | Icon colours |
    
    The full list of names is: title_bar, ribbon, tab_strip, nav, canvas, panel, surface, border, border_strong, text, text_dim, text_disabled, icon, hover, pressed, checked, input, input_border, group_label, status_bar, selection, find_highlight, flagged_row, overdue, off_hours, today, menu, blue, red, green, orange, icon_red, icon_yellow, icon_green, icon_purple, text_selection, selection_unfocused, group_header, selection_edge, selection_edge_unfocused, accent_soft, accent_soft_text, pill_quiet, border_faint, selection_pill, hover_subtle, hover_nav, surface_sunken, focus_ring, rule, track, lane, field_edge, backstage_column, backstage_ink, backstage_mark, band_chosen, band_meeting, ribbon_edge. Not every one has been looked at on screen; try a change and see where it shows.
    
    **Colours that follow others.** If your file sets one of these but not the colour beside it, MailCraft works it out: `group_label` from `text_dim`, `field_edge` from `input_border`, `ribbon_edge` from `border`, `hover_subtle` and `hover_nav` from `hover` and `panel`, `surface_sunken` from `surface`. If your file names the colour itself, yours is used.
    
### 5. The contrast check and the `(!)` mark

!!! desc "5. The contrast check and the `(!)` mark"

    When MailCraft starts, each theme is checked against the same contrast rules the built-in themes pass (text 4.5:1 against what is behind it, icons and outlines 3:1, disabled controls exempt), in all four accents.
    
    * A theme that passes shows its plain name.
    
    * A theme that falls short is still listed, as **Name (!)**. Hover over it to see which rules it misses, for example `text on ribbon is 3.10, needs 4.5`. The full list is in `mailcraft.log`.
    
    * You can still use it. The mark is a warning, not a lock.
    
### 6. High contrast and custom accents

!!! desc "6. High contrast and custom accents"

    * **High contrast** ignores a theme's colours and draws the theme as its `base` is drawn in High contrast (Blue grey's, for `"blue"`). A file sets the normal colours only.
    
    * **Custom colour** accents are fitted to your theme's greys, the same way as for the built-in themes.
    
### 7. A small example

!!! desc "7. A small example"

    ```toml
    name = "Plum Slate"
    base = "blue"
    accents = "slate"
    
    [colours]
    canvas = "#252A34"
    ribbon = "#4A3F5C"
    menu   = "#4A3F5C"
    ```
    
    Everything not listed comes from Blue grey, so for a full look start from a copy of `slate.toml`. (The coloured title bar is on by default; add `accent_title_bar = false` for a plain one.)
    
---
    
### Diagrams Setup (MaterialX + Kroki + Mermaid)

#### 1. Environment & CLI

- **Plugin**: `mkdocs-kroki-plugin` (`uv pip install mkdocs-kroki-plugin`)
- **Suppress ProperDocs banner when using `mkdocs` CLI**:
  
```zsh
export DISABLE_MKDOCS_2_WARNING=true
```

or if you want to make it permanent add the following to your zshrc file.

```zsn
echo 'export DISABLE_MKDOCS_2_WARNING=true' >> ~/.zshrc
```

---

#### 2. mkdocs.yml Configuration

```zsh
plugins:
  - search
  - kroki:
      server_url: https://kroki.io # Optional; defaults to public Kroki server
```

---

#### 3. Kroki Diagrams (kroki-<type>)

Use kroki-d2, kroki-plantuml, kroki-c4plantuml, kroki-graphviz, kroki-wireviz, etc. (Note: lini is not yet supported in mkdocs-kroki-plugin v1.8.0.)

D2 Grid Architecture Example

• Use style.fill: transparent and 6-digit hex colors (D2 does not accept 8-digit RGBA hex codes).

```kroki-d2
direction: down
style.fill: transparent

classes: {
  rose: { style: { fill: "#ffe4e6"; stroke: "#e11d48"; stroke-width: 2; border-radius: 6 } }
  sky: { style: { fill: "#e0f2fe"; stroke: "#0284c7"; stroke-width: 2; border-radius: 6 } }
  amber: { style: { fill: "#fef3c7"; stroke: "#d97706"; stroke-width: 2 } }
  lime: { style: { fill: "#ecfccb"; stroke: "#65a30d"; stroke-width: 2 } }
  arrow: { style: { stroke: "#94a3b8"; stroke-width: 2; font-color: "#94a3b8" } }
}

users: Users { class: rose }

svc: Service {
  grid-columns: 2
  grid-gap: 60
  style: { fill: transparent; stroke: "#94a3b8"; stroke-width: 2; border-radius: 10; font-color: "#94a3b8" }

  api: API { class: sky }
  db: Postgres { shape: cylinder; class: amber }
  worker: Worker { shape: oval; class: lime }
  mail: Mail { class: rose }

  api -> db: { class: arrow }
  api -> worker: jobs { class: arrow; style.stroke-dash: 4 }
  worker -> mail: { class: arrow }
}

users -> svc.api: HTTPS { class: arrow }
```

---

#### 4. Native MaterialX Mermaid (Light & Dark Mode Safe)

• Use native ```mermaid instead of kroki-mermaid so MaterialX dynamically swaps text colors between light and dark themes.
• Use 8-digit RGBA hex tints (#RRGGBB38, ~22% opacity) instead of rgba(...) (commas break Mermaid's classDef parser) so text remains legible in both modes.


```mermaid
flowchart TD
    users[Users]:::rose -->|HTTPS| api

    subgraph svc [Service]
        api[API]:::sky --> db[(Postgres)]:::amber
        api -.->|jobs| worker([Worker]):::lime
        worker --> mail[Mail]:::rose
    end

    classDef rose fill:#e11d4838,stroke:#e11d48,stroke-width:2px
    classDef sky fill:#0284c738,stroke:#0284c7,stroke-width:2px
    classDef amber fill:#d9770638,stroke:#d97706,stroke-width:2px
    classDef lime fill:#65a30d38,stroke:#65a30d,stroke-width:2px
    style svc fill:transparent,stroke:#94a3b8,stroke-width:2px
```

---

```kroki-plantuml
@startuml
Alice -> Bob: Hello MaterialX!
@enduml
```

---

```kroki-plantuml
@startuml
skinparam ranksep 20
skinparam dpi 125
<style>
  rectangle {
    HorizontalAlignment: left;
  }
</style>

rectangle "Main" {
  (main.view)
  (singleton)
}
rectangle "Base" {
  (base.component)
  (component)
  (model)
}
rectangle "<b>main.ts</b>" as main_ts

(component) ..> (base.component)
main_ts ==> (main.view)
(main.view) --> (component)
(main.view) ...> (singleton)
(singleton) ---> (model)
@enduml
```

---


### 1. C4 Container Diagram (kroki-c4plantuml)

Ideal for system architecture overviews without manually laying out boxes. Using UpdateElementStyle keeps the cards readable in both light and dark modes:

```kroki-c4plantuml
@startuml
!include <C4/C4_Container>

skinparam backgroundColor transparent
skinparam DefaultFontColor #94a3b8
skinparam ArrowColor #94a3b8

Person(user, "User", "Browser / CLI client")
System_Boundary(sys, "Afridyne Platform") {
    Container(api, "API Gateway", "Rust / Axum", "Handles HTTPS requests")
    ContainerDb(db, "Database", "PostgreSQL", "Stores state & logs")
    Container(worker, "Background Worker", "Python", "Processes async jobs")
}

Rel(user, api, "Uses", "HTTPS")
Rel(api, db, "Reads/Writes", "SQL")
Rel(api, worker, "Queues jobs", "Redis")
@enduml
```

### 2. GraphViz Directed Graph (kroki-graphviz)

Best for dependency trees, state machines, and network topologies where automatic edge routing matters. Setting bgcolor="transparent" and #94a3b8 edges ensures clean contrast in both modes:

```kroki-graphviz
digraph G {
  bgcolor="transparent";
  rankdir=LR;
  node [shape=box, style="rounded,filled", fontname="sans-serif", fontsize=11, penwidth=2];
  edge [color="#94a3b8", fontcolor="#94a3b8", fontsize=10, penwidth=1.5];

  src [label="Markdown Docs", fillcolor="#e0f2fe", color="#0284c7"];
  mkdocs [label="MaterialX Build", fillcolor="#fef3c7", color="#d97706"];
  kroki [label="Kroki Server", fillcolor="#ffe4e6", color="#e11d48"];
  site [label="Static HTML/SVG", fillcolor="#ecfccb", color="#65a30d"];

  src -> mkdocs [label="parse"];
  mkdocs -> kroki [label="render diagrams", style=dashed];
  kroki -> mkdocs [label="SVG"];
  mkdocs -> site [label="deploy"];
}
```

### 3. WireViz Pinout & Cable Diagram (kroki-wireviz)

Great for hardware, microcontroller, or audio/electronics documentation—it generates a full pinout table and color-coded wiring harness from YAML:

```kroki-wireviz
connectors:
  X1:
    type: Molex KK 254
    subtype: female
    pins: [1, 2, 3, 4]
    pinlabels: [VCC, GND, TX, RX]
  X2:
    type: USB-TTL Header
    subtype: female
    pins: [1, 2, 3, 4]
    pinlabels: [5V, GND, RX, TX]

cables:
  W1:
    gauge: 0.25 mm2
    length: 0.3
    color_code: DIN
    wirecount: 4
    shield: true

connections:
  -
    - X1: [1-4]
    - W1: [1-4]
    - X2: [1-4]
  -
    - X1: 2
    - W1: s
```

!!! recommendation "Bytefield"

    Here are Bytefield (kroki-bytefield) and PlantUML Timing (kroki-plantuml)—two formats that are notoriously painful to draw in Mermaid or D2, but effortless in Kroki.
    
### 4. Bytefield Bit-Layout Diagram (kroki-bytefield) `css`

Ideal for documenting network packet headers, binary file formats, I2C/SPI registers, or memory frames. Each row maps bit offsets cleanly using Clojure-style syntax:

!!! recommendation "TCP Header Bit Layout (`kroki-bytefield`)"
    ```kroki-bytefield
    (def box-width 48)
    (defattrs :bg-sky {:fill "#e0f2fe"})
    (defattrs :bg-amber {:fill "#fef3c7"})
    (defattrs :bg-rose {:fill "#ffe4e6"})
    (defattrs :bg-lime {:fill "#ecfccb"})
    (defattrs :bg-gray {:fill "#f1f5f9"})

    (draw-column-headers {:fill "#64748b" :font-weight "bold"})
    (draw-box "Source Port (16 bits)" [{:span 8} :box-first :bg-sky])
    (draw-box "Destination Port (16 bits)" [{:span 8} :box-last :bg-sky])
    (draw-box "Sequence Number (32 bits)" [{:span 16} :bg-amber])
    (draw-box "Flags" [{:span 4} :box-first :bg-rose])
    (draw-box "Window Size (16 bits)" [{:span 8 :borders #{:top :bottom}} :bg-lime])
    (draw-box "Checksum" [{:span 4} :box-last :bg-rose])
    (draw-box "Payload Data (Variable Length)" [{:span 16} :bg-gray {:borders #{:left :right :bottom}}])
    ```
    
### 5. PlantUML Digital Timing Diagram (kroki-plantuml)

Great for electronics, audio DSP clocks, state transitions over time, or protocol handshakes—styled with transparent background and #94a3b8 lines for both light and dark modes:

```kroki-plantuml
@startuml
skinparam backgroundColor transparent
skinparam DefaultFontColor #64748b
skinparam DefaultFontStyle bold
skinparam ArrowColor #64748b
skinparam timing {
  LineColor #64748b
  FontColor #64748b
  FontStyle bold
}

clock "SYS_CLK" as clk with period 2
binary "CS_N" as cs
concise "SPI_STATE" as state

@0
cs is high
state is Idle

@2
cs is low
state is "Addr Phase" #e0f2fe

@6
state is "Data Read" #ecfccb

@12
cs is high
state is Idle
@enduml
```

---


## Installing yay with PR #3019 via makepkg — Session Summary

**Date:** Thursday, 10 December 2026
**System:** Arch Linux x86_64 · Kernel 7.3.7-zen1-1-zen · GNOME 51.2 · Mutter (Wayland) · Go 2:1.27.5-1
**PR:** [Jguer/yay #3019](https://github.com/Jguer/yay/pull/3019) — *"fix: cancel interactive input and lock waits on interrupt"*

---

## 1. The original question

The starting point was a plan to clone yay, fetch PR #3019 and build it with Go:

```bash
git clone https://github.com/Jguer/yay.git
cd yay
git fetch origin pull/3019/head:pr-3019
git checkout pr-3019
go build -o yay .
```

Three questions followed:

1. To install system-wide through pacman, is it necessary to clone `yay-git` from the AUR, or should the PKGBUILD be pointed at the PR branch or patch?
2. Which install method is preferable: a local binary, or makepkg / yay-git?
3. How do you switch back to a standard release once the fix lands upstream?

### Answers given

- **The URLs were truncated** in the original message. The correct ones are:
  - Source: `https://github.com/Jguer/yay.git`
  - AUR package: `https://aur.archlinux.org/yay-git.git` (not `archlinux.org`)
- **Use `yay-git` from the AUR.** Its PKGBUILD already builds from Git with the correct flags, so the only change needed is to add the PR on top.
- **Add the PR as a patch file**, not as a branch. A PR is not a real branch that `#branch=` can point to.
- **Test first, then package.** Running `./yay` locally changes nothing on the system. Once it works, install it with `makepkg -sicf` so pacman tracks it and it can be cleanly replaced later. Never copy a bare binary into `/usr/bin`.
- **Pin it in `IgnorePkg`** so chaotic-aur cannot silently overwrite the local build, as happened previously with tilix.

---

## 2. Getting the yay-git PKGBUILD

```bash
git clone https://aur.archlinux.org/yay-git.git
cd yay-git
cat PKGBUILD
```

Key findings in the PKGBUILD:

- It builds from the **`next`** branch: `source=("yay::git+https://github.com/Jguer/yay.git#branch=next")`
- It has **no existing `prepare()` function**.
- `conflicts=('yay')` and `provides=('yay')`, so it cleanly replaces release yay.

Working folder confirmed: `/home/johnpc/yay-git`

---

## 3. First attempt: patch downloaded from GitHub

### 3.1 Back up the PKGBUILD

```bash
cp PKGBUILD PKGBUILD.bak
```

### 3.2 Edit the PKGBUILD (Python one-shot with an assert)

```bash
python3 - <<'EOF'
p = "PKGBUILD"
s = open(p).read()
old = 'source=("yay::git+https://github.com/Jguer/yay.git#branch=next")\nsha256sums=("SKIP")\n'
new = '''source=("yay::git+https://github.com/Jguer/yay.git#branch=next"
        "pr3019.patch::https://github.com/Jguer/yay/pull/3019.patch")
sha256sums=('SKIP'
            'SKIP')

prepare() {
  cd "$srcdir/$_pkgname"
  patch -Np1 -i "$srcdir/pr3019.patch"
}
'''
assert s.count(old) == 1, "original source/sha256sums lines not found exactly once"
open(p, "w").write(s.replace(old, new))
print("PKGBUILD patched")
EOF
diff PKGBUILD.bak PKGBUILD
```

The diff confirmed that only the `source`/`sha256sums` lines changed and that `prepare()` was added.

### 3.3 Dry run (download and patch only)

```bash
makepkg -o
```

**Result:** failure.

```
==> ERROR: Failure while downloading https://github.com/Jguer/yay/pull/3019.patch
```

---

## 4. Detour 1: why did the download fail?

**Theory:** the PR number was wrong or the PR no longer existed (404). An earlier web search had also failed to find it.

```bash
curl -sIL https://github.com/Jguer/yay/pull/3019.patch | grep -i '^HTTP'
```

```
HTTP/2 302
HTTP/2 503
```

> ❌ **Theory disproven.** The `302` meant GitHub *found* the PR and redirected to its patch server. The `503` meant that server was failing ("Service Unavailable"). The PR existed; the problem was on GitHub's side.

**New direction:** build the patch locally from a Git clone instead of relying on GitHub's patch service.

---

## 5. Detour 2: the wrong `~/yay` folder

**Assumption:** `~/yay` was the GitHub source clone from the original plan, with `pr-3019` already fetched.

```bash
cd ~/yay
git fetch origin
git log --oneline origin/master..pr-3019
git log --oneline origin/next..pr-3019
```

**Result:**

```
From https://aur.archlinux.org/yay
fatal: ambiguous argument 'origin/master..pr-3019': unknown revision ...
```

> ❌ **Assumption disproven.** `~/yay` was the **AUR packaging repo for release yay** (origin `aur.archlinux.org/yay`), not the GitHub source. The truncated URL in the original message meant the GitHub clone had never been made.

**Decision:** leave `~/yay` alone, since it will be useful for switching back later, and make a fresh source clone under a different name.

---

## 6. Corrected path: a fresh source clone

```bash
cd ~
git clone https://github.com/Jguer/yay.git yay-src
cd yay-src
git fetch origin pull/3019/head:pr-3019
git log --oneline origin/master..pr-3019
git log --oneline origin/next..pr-3019
```

**Result:**

- `[new ref] refs/pull/3019/head -> pr-3019`: the PR fetch worked, because it goes through Git rather than the patch server.
- `origin/master` **does not exist**, since yay's main branch on GitHub is `next`.
- Against `next`, the PR adds two commits:

```
1df8ec0 (pr-3019) fix: preserve interrupt status and cancel editor selection
7bdaefc fix: cancel interactive input and lock waits on interrupt
```

---

## 7. Second attempt: local patch file

### 7.1 Generate the patch

```bash
git diff origin/next...pr-3019 > ~/yay-git/pr3019.patch
head -5 ~/yay-git/pr3019.patch
```

The three-dot `...` produces one combined diff of both commits against the point where the PR branched off `next`. The output started with `diff --git a/cancel_exit_test.go ...`, which is valid.

### 7.2 Point the PKGBUILD at the local file

```bash
cd ~/yay-git
python3 - <<'EOF'
p = "PKGBUILD"
s = open(p).read()
old = '"pr3019.patch::https://github.com/Jguer/yay/pull/3019.patch")'
new = '"pr3019.patch")'
assert s.count(old) == 1, "patch URL line not found exactly once"
open(p, "w").write(s.replace(old, new))
print("PKGBUILD updated")
EOF
diff PKGBUILD.bak PKGBUILD
```

### 7.3 Dry run

```bash
makepkg -o
```

**Result:** most files patched, but one file failed:

```
patching file pkg/settings/exe/cmd_builder.go
Hunk #1 FAILED at 238.
Hunk #2 FAILED at 249.
Hunk #3 FAILED at 258.
3 out of 3 hunks FAILED -- saving rejects to file pkg/settings/exe/cmd_builder.go.rej
==> ERROR: A failure occurred in prepare().
```

---

## 8. Detour 3: the `cmd_builder.go` conflict

**Theory:** `next` had changed that file since the PR branched off.

```bash
cd ~/yay-src
git log --oneline pr-3019..origin/next -- pkg/settings/exe/cmd_builder.go
```

```
1a4ba1d fix(exec): cancel pacman lock waits (#3030)
9c0fe78 chore(ci): bump golangci-lint to v2.15.0 in builder image (#3017)
```

> ✅ **Theory confirmed, with a twist.** Commit `1a4ba1d` (**#3030**) had already merged the "lock waits" half of the fix into `next` as a separate PR. The `.patch` failed because `next` already had its own version of the change.

### 8.1 Rebase the PR onto current `next`

```bash
git checkout pr-3019
git rebase origin/next
```

```
Auto-merging main.go
CONFLICT (content): Merge conflict in pkg/settings/exe/cmd_builder.go
error: could not apply 7bdaefc... fix: cancel interactive input and lock waits on interrupt
```

### 8.2 Inspect the conflict

```bash
git diff pkg/settings/exe/cmd_builder.go
```

**Analysis:**

- **`next` (#3030):** `waitLock()` returns an `error` and cancels on `ctx.Done()`. The pacman command is cancelled properly.
- **PR version:** `waitLock()` has no return value but also cancels on `ctx.Done()`.
- `next`'s version does the same job, in a slightly better form.
- **Hidden trap:** Git's auto-merged area outside the conflict markers contained `ticker := time.NewTicker(...)` **twice**, once from each side. Resolving the markers by hand would still have failed to compile with "ticker redeclared".

**Decision:** keep `next`'s version of this file in full.

### 8.3 Resolve and continue (run in `~/yay-src`)

> ℹ️ This had to be run in **`~/yay-src`**, where the rebase was in progress, not in `~/yay-git`. Check with `git status`, which shows *"interactive rebase in progress"*.

```bash
git checkout --ours pkg/settings/exe/cmd_builder.go   # during a rebase, "ours" = next
git add pkg/settings/exe/cmd_builder.go
GIT_EDITOR=true git rebase --continue                 # accept the commit message as-is
```

```
Successfully rebased and updated refs/heads/pr-3019.
```

### 8.4 Confirm it compiles

```bash
go build -o /tmp/yay-test . && echo BUILD OK
```

```
BUILD OK
```

> ℹ️ The PR's `pkg/settings/exe/interrupt_test.go` may have been written for the PR's `waitLock()` signature. Test files are not compiled by `go build` or the PKGBUILD, so this does not affect the package. It may only matter if `go test` is run.

---

## 9. Third attempt: rebased patch, successful

### 9.1 Regenerate the patch from the rebased branch

```bash
git diff origin/next...pr-3019 > ~/yay-git/pr3019.patch
```

### 9.2 Clean dry run

```bash
cd ~/yay-git
makepkg -Co
```

> ℹ️ **`-C` was needed** to remove the `src/` folder left by the failed attempt. Without it, files already created by the first patch would trigger *"Reversed (or previously applied) patch detected"*.

**Result:** every file patched, no failures, and `cmd_builder.go` no longer in the list.

```
==> Updated version: yay-git 13.1.0.r12.g959f0d52-1
==> Sources are ready.
```

### 9.3 Build and install

```bash
makepkg -Csicf
```

> ℹ️ `-C` again, so that `prepare()` does not try to apply the patch a second time to the already-patched `src/`.

At the conflict prompt:

```
:: yay-git-13.1.0.r12.g959f0d52-1 and yay-13.1.0-1 are in conflict. Remove yay? [y/N] y
```

**Result:** release `yay 13.1.0` removed, and `yay-git 13.1.0.r12.g959f0d52-1` installed. ✅

*(The "You cheating scum!" message was sudo's `insults` option reacting to a mistyped password.)*

---

## 10. Detour 4: the `%` after Ctrl+C

**Observation:** running `yay -Syyu` and pressing Ctrl+C at the `==>` prompt showed `==> ^C%` instead of `==> ^C`.

**Cause:**

- Release yay printed a **newline** after `^C` when exiting.
- The PR's new interruptible input reader (`pkg/text/context_reader.go` / `input.go`) exits **mid-line**.
- zsh marks an unfinished line with an inverted `%` (`PROMPT_EOL_MARK`).
- This is cosmetic: yay still cancels correctly, which is the PR's purpose. But it is a small regression introduced by the PR.

**Options considered:**

1. Hide the marker in zsh ✅ *chosen*
2. Report it on the PR ✅ *chosen*
3. Patch `input.go` locally ❌ *not worth it, since the upstream fix will likely handle it*

### 10.1 Hide the marker in zsh

```bash
cp ~/.zshrc ~/.zshrc.bak-eolmark
printf '\n%s\n' "PROMPT_EOL_MARK=''" >> ~/.zshrc
tail -3 ~/.zshrc
```

> ℹ️ `printf '\n%s\n'` adds a leading newline on purpose. If `~/.zshrc` does not end with a newline, a plain `echo >>` would join the new line onto the previous one. That is the same "two commands run together" problem as the earlier line-645 MkDocs issue.

Result: `PROMPT_EOL_MARK=''` appears on its own line, and the MkDocs export above it is intact. ✅

### 10.2 Comment posted on PR #3019

Posted at <https://github.com/Jguer/yay/pull/3019>:

```markdown
Tested this locally on Arch (zsh), rebased onto current `next`. Note that `pkg/settings/exe/cmd_builder.go` conflicts with #3030, which already makes `waitLock` cancellable; I kept `next`'s version, and the rest applied and built fine.

Ctrl+C at a `==>` prompt (e.g. during `yay -Syu`) now cancels correctly, thanks! One small regression: release yay printed a newline after `^C` on exit, but with this PR it exits mid-line, so zsh shows its partial-line `%` marker (`==> ^C%`). Printing a newline on the cancel path would restore the old behaviour.
```

---

## 11. Pin yay-git in IgnorePkg

```bash
grep -n '^IgnorePkg' /etc/pacman.conf
# 10:IgnorePkg = tilix-git ncmpcpp-git

sudo cp /etc/pacman.conf /etc/pacman.conf.bak-yaygit
sudo sed -i '10s/^IgnorePkg = tilix-git ncmpcpp-git$/IgnorePkg = tilix-git ncmpcpp-git yay-git/' /etc/pacman.conf
grep -n '^IgnorePkg' /etc/pacman.conf
```

```
10:IgnorePkg = tilix-git ncmpcpp-git yay-git
```

✅ Done.

---

## 12. Final state

| Item | State |
|---|---|
| Installed package | `yay-git 13.1.0.r12.g959f0d52-1` (`next` + PR #3019, rebased) |
| Release yay | Removed (replaced via `conflicts`/`provides`) |
| Pinned | `IgnorePkg = tilix-git ncmpcpp-git yay-git` |
| zsh | `PROMPT_EOL_MARK=''` added |
| PR feedback | Comment posted on #3019 |

### Folders

| Folder | Purpose |
|---|---|
| `~/yay-git` | Patched package: `PKGBUILD`, `PKGBUILD.bak`, `pr3019.patch` |
| `~/yay-src` | GitHub source with `pr-3019` rebased onto `next` |
| `~/yay` | AUR release yay packaging, kept for switching back |

### Backups made

- `~/yay-git/PKGBUILD.bak`
- `~/.zshrc.bak-eolmark`
- `/etc/pacman.conf.bak-yaygit`

---

## 13. Future procedures

### If the PR is updated before merging

```bash
cd ~/yay-src
git fetch origin
git fetch origin pull/3019/head:pr-3019 --force
git checkout pr-3019
git rebase origin/next                 # resolve any conflicts as before
go build -o /tmp/yay-test . && echo BUILD OK
git diff origin/next...pr-3019 > ~/yay-git/pr3019.patch
cd ~/yay-git
makepkg -Co                            # check that the patch applies cleanly
makepkg -Csicf                         # build and install
```

### Switching back to release yay once the fix lands

1. Remove `yay-git` from line 10 of `/etc/pacman.conf`:

   ```bash
   sudo sed -i '10s/ yay-git$//' /etc/pacman.conf
   grep -n '^IgnorePkg' /etc/pacman.conf
   ```

2. Rebuild release yay from the AUR packaging repo:

   ```bash
   cd ~/yay
   git pull
   makepkg -Csicf
   ```

3. Answer **y** when asked to remove `yay-git`.
4. Optionally rename `~/yay-git` and `~/yay-src` to `.bak` folders.

> 💡 To stay on the Git version after the merge instead, remove the patch lines from the PKGBUILD. If you forget, `prepare()` will fail with "Reversed (or previously applied) patch detected", which acts as a reminder.

---

## 14. Lessons learned

- **Check that URLs are complete.** The truncated clone URL in the original plan meant the GitHub source clone was never made.
- **`302` followed by `503` is not a `404`.** The resource exists, and the server is the problem.
- **Avoid GitHub's `.patch` endpoint when possible.** `git fetch origin pull/N/head` goes through Git and is more reliable.
- **yay's main branch is `next`**, not `master`.
- **A PR can go stale while open.** Part of #3019 had already landed upstream as #3030. Rebasing onto the target branch shows this straight away.
- **During a rebase, `--ours` means the branch you are rebasing onto**, which is the reverse of a merge.
- **Look outside the conflict markers.** Auto-merged lines can still break the build (the duplicate `ticker`).
- **Use `makepkg -C` after any failed or partial `prepare()`**, so a patch is never applied twice.
- **Use `printf '\n…\n' >>`, not `echo >>`**, when appending to dotfiles.

[Generated by](https://gitdiagram.com/UCSLabs/mailcraft)

[![Architecture diagram of ucslabs/mailcraft](https://gitdiagram.com/ucslabs/mailcraft/diagram.png)](https://gitdiagram.com/ucslabs/mailcraft?utm_source=readme&utm_medium=picture)

[![Architecture diagram of johnpiers/afridyne-systems](https://gitdiagram.com/johnpiers/afridyne-systems/diagram.png)](https://gitdiagram.com/johnpiers/afridyne-systems?utm_source=readme&utm_medium=picture)

[![Architecture diagram of johnpiers/mailcraft](https://gitdiagram.com/johnpiers/mailcraft/diagram.png)](https://gitdiagram.com/johnpiers/mailcraft?utm_source=readme&utm_medium=picture)