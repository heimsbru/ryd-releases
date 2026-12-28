# Polyglot SDKs

Prebuilt `ryd` SDK packages are published to language package registries and attached as downloadable archives on [GitHub Releases](https://github.com/heimsbru/ryd-releases/releases) under `sdk-v*` tags (and `v*` tags for `@ryd/cli`).

See [`manifests/sdks.json`](../manifests/sdks.json) for a machine-readable index of published SDK releases.

## Node.js / TypeScript (`@ryd/cli`)

Published to npm alongside each `ryd` release:

```sh
npm install @ryd/cli
```

Platform binary packages (`@ryd/amd64`, `@ryd/arm64`, `@ryd/aarch64`) are installed automatically via `optionalDependencies`.

## JVM / Kotlin (`io.heimsbru:ryd-sdk`)

Published to GitHub Packages Maven (`https://maven.pkg.github.com/heimsbru/ryd-releases`) and attached as `.jar` files on `sdk-v*` GitHub Releases.

Gradle (Kotlin DSL):

```kotlin
repositories {
    mavenCentral()
    maven {
        url = uri("https://maven.pkg.github.com/heimsbru/ryd-releases")
        credentials {
            username = System.getenv("GITHUB_ACTOR")
            password = System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    implementation("io.heimsbru:ryd-sdk:<version>")
    // Add the native classifier matching your target platform:
    runtimeOnly("io.heimsbru:ryd-sdk:<version>:linux-x86_64")
    // or :linux-aarch64 / :macos-aarch64
}
```

## Ruby (`ryd-sdk`)

Published to GitHub Packages RubyGems (`https://rubygems.pkg.github.com/heimsbru`) and attached as platform `.gem` files (`x86_64-linux`, `aarch64-linux`, `arm64-darwin`) on `sdk-v*` GitHub Releases.

```ruby
source "https://rubygems.pkg.github.com/heimsbru" do
  gem "ryd-sdk", "~> <version>"
end
```

## .NET / C# (`Ryd.Sdk`)

Published to GitHub Packages NuGet (`https://nuget.pkg.github.com/heimsbru/index.json`) and attached as `.nupkg` files (`Ryd.Sdk`, `Ryd.Sdk.runtime.linux-x64`, `Ryd.Sdk.runtime.linux-arm64`, `Ryd.Sdk.runtime.osx-arm64`) on `sdk-v*` GitHub Releases.

```sh
dotnet add package Ryd.Sdk --source https://nuget.pkg.github.com/heimsbru/index.json
```
