# Static Code Analysis Tools

## [Golangci-lint](https://golangci-lint.run/)

> `golangci-lint` is a fast Go linters runner. It runs linters in parallel, uses caching, supports yaml config, has integrations with all major IDE and has dozens of linters included.

This tool has been selected due to its wide selection of avaiable tools and configurabilty. By using a `.golangci.yml` config file in the tools working directory (`src/webser`) it will be possible to add and modify the execution of a range different static code analysis tool.

This is more of a bundle of tools rather than one single tool. Of particular interest are the tools:

- `deadcode`: Find unused code. This will improve maintainability
- `errcheck`: Ensure all errors are checked for, this will improve reliability
- It also includes `staticcheck` (see below).

We have also enabled `wsl` for a more uniform whitespace style to help improve readability through consistency.

By default it includes 10 static code analysis tools (+ 1 for wsl we enabled).


## [Staticcheck](https://staticcheck.io/)

> Go static analysis that specialises in finding bugs, simplifying code and improving performance.

This analysis tool was chosen due to the facts that it is inherently go-specific, and provides functionality for potentially improving the quality of the code base. Furthermore, staticcheck provides integration via GitHub actions, which the team already utilizes. 

Staticcheck features over 100 checks verifying the overall correctness, simplicity and and maintainability of the code base, with a complete index with descriptions of all the performed checks.

## Snyk

https://app.snyk.io/org/antonpalmfolkmann/projects

## CodeClimate

https://codeclimate.com/github/antonPalmFolkmann/DevOps2022

SonarCloud: https://sonarcloud.io/project/overview?id=antonPalmFolkmann_DevOps2022

BetterCodeHub: https://bettercodehub.com/results/antonPalmFolkmann/DevOps2022

## [ScanCode toolkit] (https://scancode-toolkit.readthedocs.io/en/stable/)

This tool is run via a script (ScanCode.txt). The script installs the toolkit, runs it in a python3 virtual environment, and runs a JS program checking for unwanted licenses in the code. 

## Future Considerations

- ShellCheck