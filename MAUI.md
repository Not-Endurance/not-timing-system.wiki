# Android

## Publish troubleshooting

### Terminal is using outdated Java SDK
Publish script fails with:
> C:\Program Files\dotnet\packs\Microsoft.Android.Sdk.Windows\34.0.154\tools\Xamarin.Android.Common.targets(2447,2): error MSB6006: "java.exe" exited with code 2. [D:\source\NTS
\endurance-management-system\src\Witness\EMS.Witness\EMS.Witness.csproj::TargetFramework=net8.0-android]

#### Solution
*NOTE: Once done you may need to keep removing the JDK path before every build*
1. Download compatible Microsoft [OpenJDK version](https://learn.microsoft.com/en-us/java/openjdk/download)
1. Install (by default it installs in `C:/Program Files/Microsoft/jdk-<version>`)
1. Remove old jdk versions from System PATH env (I think dotnet process automatically adds them if not existing)
1. Restart the terminal and run the publish script again

# Apple

## Apple account configuration in VS
1. Name: Alexander Chobanov
2. Issuer ID: Apple developer ID (Alexander Chobanov)
3. Key ID: Team Key
4. Private key path: [appstore-connect-private-key](https://github.com/Not-Endurance/secrets/blob/main/Apple)
Find information here: 
![image](https://github.com/user-attachments/assets/db7444d3-a360-41bd-9614-eaa4d875a212)

## Publish troubleshooting
### Distribution certificate is untrusted by the macOS
Solution: install [Developer Relations Intermediate Certificate (something like AppleWWDRCAG3.cer)](https://github.com/Not-Endurance/secrets/tree/main/Apple) on macOS keychain

## No valid iOS code signing keys found in keychain error
Check:
 - If the developer apple ID is logged in on the mac
 - If the distribution certificate (see csproj) is loaded and trusted in macOS keychain
 - If dotnet publish is correct - I had a case where I had Release stored as variable `build` and then reference that variable with typo: `buid`. This caused. Fixing that resolved the "No valid iOS code signing keys found in keychain error" for some reason..
 - If the certificate is trusted on the macOS: keychain > certificate > right-click > get info > expand Trust > select "Always Trust" (macincloud creds are sufficient)
 - If the certificate is valid signing option: macOS terminal > security find-identity -v -p codesigning 
   Should return the expected certificate
 - Unlock keychain: macOS terminal > security unlock-keychain ~/Library/Keychains/login.keychain-db
 - Check certificate name match (name in keychain should match name in csproj <CodesignKey> **exactly**)
 - Check terminal logs for warning stating that it cannot connect to the mac (does not fail the publish, but does not build an APK)

## No iOS signing identities match the specified provisioning profile 
 - Install the profisioning profile on macOS: download the `.mobileprovision` file (Profile section, Apple developer)
 - Check that the profisioning profile matches the installed certificate. Can also recreate the profile if not sure
 - Check that the profile name matches <CodesignProvision> in csproj

## Disconnects right after successful connection
I think this happens when:
- you attempt to connect to the same mac from 2 different PCs
- you somehow mess up the dotnet configuration on the MAC (not sure what exactly messes it up)

### Solution:
1. run [reset-pair-to-mac.bat](https://github.com/Not-Endurance/not-timing-system/blob/dev/main/scripts/reset-pair-to-mac.bat) on the PC
2. run [uninstall-dotnet-mac.sh](https://github.com/Not-Endurance/not-timing-system/blob/dev/main/scripts/uninstall-dotnet-mac.sh) on the MAC
3. Restart the MAC
4. Restart VisualStudio on the PC
5. Pair to Mac

This essentially resets the pairing process completely on both sides and should establish successful conneciton.

