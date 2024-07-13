We will keep the npm and NuGet packages versions in sync, even if one of those
projects had no changes.<br>
This will be easier for API consumers to ensure they have properly synchronized SDKs.

We will also use strict [semantic versioning](https://semver.org).

The first time, ensure you are logged in to npm with `npm login` and
NuGet ([download](https://www.nuget.org/downloads)) with `nuget setApiKey YOUR_API_KEY`.

0. Commit all previous changes separately.
1. Update `NetDevKit/NetDevKit.csproj#Version` and `JSDevKit/package.json#version`
   with the new version number.
2. **If** there is a breaking change, update `NetDevKit/NetDevKit.csproj#AssemblyName`
   (ex. `UrbanDevKitV1` to `UrbanDevKitV2`) so mods can load different versions of the SDK.
3. Update `CHANGELOG.md` with the new version and describe additions and changes.
4. Build the projects.<br>
   The JavaScript SDK is always built in production mode. Run `bun run build`.<br>
   For .NET, ensure you switch to Release mode. Hit Build in your favorite IDE.
5. Launch the game and ensure the test mods are working as expected.
6. Commit the changes: `chore(release): publish version x.x.x`
7. Run `bun release` to publish the new version to npm and NuGet (@todo).
8. Tag the commit with the new version number.
9. Push the commit and the tag to the repository.
10. Create a GitHub release from the tag, and copy the changelog entry in the description.

The process is a bit manual for now, but at least it gives us control,
and does not necessitate a thousand deps and config files (I tried).<br>
Contributions to automate this in a reasonably simple way are welcome!