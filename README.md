# Alfred

Alfred is a minimal .NET repository template with consistent build, code style, and dependency settings. It provides a starting point without prescribing your application's architecture.

It includes:

- An ASP.NET Core minimal API and an xUnit integration test.
- A solution organized into `src` and `tests`.
- Shared build settings with nullable references, analyzers, and warnings as errors.
- Central NuGet package versions and an explicit package source.
- EditorConfig, Git ignore rules, and line-ending settings.

## Install and use

Requires **.NET SDK 11.0.100** or a later stable patch within the **11.0.1xx** feature band.

Clone this repository and install the template from its source folder:

```bash
git clone https://github.com/georgy-kirilov/alfred.git
cd alfred
dotnet new install ./template-content
```

Create a repository with your chosen name, then build and test it:

```bash
dotnet new alfred -n MyApp -o ../MyApp
cd ../MyApp
dotnet build
dotnet test
```

Creation restores packages automatically. Add `--skipRestore` to skip that step.
