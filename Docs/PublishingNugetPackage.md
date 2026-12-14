# Publishing A NuGet Package to GitHub

## Generating a GitHub Access Token
1. Go to GitHub, and click on your profile picture in the right hand corner.
2. Go to Settings.
3. Go to Developer Settings.

![GitHub Developer Settings](..\Assets\DeveloperSettings.png)

4. Go to Tokens (classic) and click “create new token.”

![GitHub Create New Token](..\Assets\Token-Selection.png)

5. Copy the token once it is generated. This establishes access to your account from a generate token.

![GitHub Generate Token](..\Assets\PostTokenGeneration.png)

## Preparing Package Meta Data for package upload
1. Create a nuget.config file in the Release directory:
- UserName is your GitHub username. 
- The https link will always be the same except you will replace “DeepSigma-LLC” with your repository name.
- The ClearTextPassword will be generated token from your GitHub account. 

``` xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear/>
    <add key="github" value="https://nuget.pkg.github.com/YOUR-REPOSITORY-NAME/index.json"/>
</packageSources>
  <packageSourceCredentials>
	<github>
		<add key="Username" value="YOUR-USERNAME"/>
		<add key="ClearTextPassword" value="YOUR-ACCESS-TOKEN"/>
	</github>
  </packageSourceCredentials>
</configuration>
```

## Publishing NuGet Package to GitHub
1. Add the documentation file to your build (in your project settings) to ensure XML (method, property, and class) documentation is included in the final build.

![Package Properties](..\Assets\PackageProperties.png)

2. Set generate NuGet package on build = true.
3. Set URLs to GitHub repositories for the project.
4. Publish the package to your local bin\Release folder.
5. Add the nuget.config file to the Release folder.
6. Open the terminal and navigate to the Release folder.
7. Push the package to GitHub using the PowerShell Command to push package to GitHub:
``` powershell
dotnet nuget push "YOUR-PACKAGE-NAME.1.0.0.0.nupkg" --source "github"
```

## Adding the NuGet Package to your project
1. Configure your project to use the GitHub NuGet feed by adding:
```
https://nuget.pkg.github.com/YOUR-REPOSITORY-NAME/index.json
```
To your NuGet package sources in Visual Studio or by editing your nuget.config file.

![NuGet Package Manager Settings]("..\Assets\NugetPackages.png")

2. Add the package to your project using the NuGet Package Manager in Visual Studio or by running the following command in the Package Manager Console:
``` powershell
Install-Package YOUR-PACKAGE-NAME -Version
```