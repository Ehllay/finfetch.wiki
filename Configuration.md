Finfetch utilizes a simple TOML configuration syntax provided by the [Confy](https://crates.io/crates/confy) crate. Finfetch creates a default config on first run, stored in `~/.config/finfetch/config.toml`

# List of settings

| Setting | Type | Description | Default | 
| ------- | ---- | ----------- | --------|
| `fetches` | Array| List of fetches | `OS, Host, Kernel, Packages, Uptime, DE, Shell, Terminal, CPU, GPU, Memory`|
| `color`| Color | Color of the fetch list | Blue (default when logos are implemented) |
| `user_color`| Color | Color of the username | Green |
| `fake_user` | String | Displays a different user than your current one. Useful for privacy. | None |
| `host_color`| Color | Color of the hostname | Green |
| `hostname_symbol` | String | Symbol for separating user and host names | `@` |
| `separator` | String | Character used for separating the fetch list | `:` |
| `separator_color`| Color | Color used in the separator character | White |
| `alignment` | Bool | Whether to use string formatting to make the fetch list prettier | True |
| `display_os_arch` | Bool | Whether to include architecture in the OS fetch (eg: x86_64) | true | 

# Types
## Array
Example syntax:
```
fetches = [
    "OS",
    "Host",
    "Kernel",
]
```  

### Full fetch info list
| Fetch | Description |
| ----- | ----------- |
| OS | Prints the name of the OS (eg: Arch Linux) | 
| Host | Prints the hostname (needs rework for vendor name) |
| Kernel | Kernel name and version | 
| Packages | Package count and package manager |
| DE | Name of the current DE/WM |
| Shell | Name of the shell finfetch is running with |
| Terminal | Name of the terminal finfetch is running with |
| CPU | CPU vendor name, model and frequency |
| GPU | Name of the GPU(s) |
| Memory | Used and total RAM |
| Battery | Battery percentage |

## Color
Text color is provided by the [Colored](https://crates.io/crates/colored) crate, which by default provides the following colors: 

`black red green yellow blue magenta cyan white` 

Please note that these colors rely on the terminal colorscheme. 

## Bool
Can be either `true` or `false`. No in between.