Read up at [Create a development container](https://code.visualstudio.com/docs/devcontainers/create-dev-container)

Prerequisites:

Docker Desktop: Ensure it's installed and running on your MacBook. Download it from https://www.docker.com/products/docker-desktop/ if needed.

VS Code: Have it installed along with the "Remote Development" [extension pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

Read up on [Dev Containers Implementation](https://containers.dev/implementors/json_reference/)

Steps:

1. Open your Flutter project: In VS Code, open the root directory of your Flutter project.

2. Add devcontainer.json:
- Open the Command Palette (Ctrl+Shift+P or Cmd+Shift+P).
- Type "Remote-Containers: Add Development Container Configuration Files..." and select it.
- Choose a sample configuration (e.g., "Node.js 16 - Debian") to create a .devcontainer folder with devcontainer.json.

3. Customize devcontainer.json:
- Edit the `devcontainer.json` file to specify Flutter dependencies and tools:
JSON
```
{
  "image": "mcr.microsoft.com/vscode/devcontainers/base:debian-11",
  "extensions": [
    "dart-code.flutter"
  ],
  "postCreateCommand": "flutter pub get"
}
```

4.Build and reopen in container:
- Open the Command Palette again and run "Remote-Containers: Reopen in Container".
- VS Code will build the container, install dependencies, and reopen within the container environment.

5. Run your Flutter app:
- You can now use Flutter commands and extensions directly within the container.
Start debugging, running, and testing your app as usual.

Additional tips:

- Customize image: Choose a base image that suits your project's needs (e.g., Ubuntu-based for specific tools).
- Add extensions: Include any additional extensions required for your development workflow in the extensions array.
- Forward ports: If your app needs to access external services or ports, add port forwarding in devcontainer.json.
- Manage container: Use the "Remote-Containers" extension commands for rebuilding, attaching, or stopping the container.

Benefits of using dev containers:

- Consistent development environment: Ensures the same setup across machines and teams.
- Isolated environment: Prevents conflicts with system-wide dependencies.
- Reproducible builds: Easily share and reproduce development environments.
- Cross-platform development: Develop on different platforms without compatibility issues.



Any additional VS Code extensions can be added by finding the Identifier. [Configuring Extensions](https://code.visualstudio.com/docs/editor/extension-marketplace#_configuring-extensions)

<img width="500" alt="Screenshot 2024-01-26 at 15 08 08" src="https://github.com/ZanderCowboy/multichoice/assets/59666243/2b1a4cf9-c905-4029-92ac-46f9343bd610">

# Container Features
https://containers.dev/features

# Troubleshooting:

## Setting up Git
### Trying to Push code
```
git push
remote: Permission to <username>/<repository.git> denied to <some other username>.
fatal: unable to access <https://github.com/username/repository.git>: The requested URL returned error: 403
```

- Check Current Remote URL: 
```
git remote -v
```

- Change Remote URL to SSH: 
```
git remote set-url origin git@github.com:<your-username>/<repository>.git
```

- Try Pushing Again: 
```
git push origin <branch-name>
```


# Terminal Settings
- [Terminal Appearance](https://code.visualstudio.com/docs/terminal/appearance)


https://dev.to/deadlybyte/please-add-gitattributes-to-your-git-repository-1jld

![image](https://github.com/ZanderCowboy/multichoice/assets/59666243/75bc2bcc-f128-40f5-8451-40bd6879b6f5)

https://stackoverflow.com/a/74698437
