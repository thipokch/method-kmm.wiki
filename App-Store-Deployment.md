## App Store Connect API Keys

1. Go to Developer Portal > App Store Connect > Keys
2. Create key for 'Developer' role
3. Download it
4. Encode the .p8 it to base64 string using following command
`openssl base64 -in <file> | pbcopy`
5. KeyID and Issuer ID is in the portal

## Certificate

With Xcode
1. Go to Preferences > Account > Manage Certificates
2. Select both "Apple Developer" and "Apple Distribution" certificates
3. Export it with Password
4. Encode the .p12 it to base64 string using following command
`openssl base64 -in <file> | pbcopy`

With Developer portal
1. Go to Developer Portal > Certificates
2. Create both "Apple Developer" and "Apple Distribution" certificates
3. Download it
4. Encode the .p12 it to base64 string using following command
`openssl base64 -in <file> | pbcopy`


## Provisioning profile

1. Checked for auto signing
2. Click on info icon
3. Drag profile icon to destination to extract the development profile
4. Delete other profiles in `~/Library/MobileDevice/Provisioning Profiles`
5. Go to Preferences > Account 
6. Click on Download Manual Profile for distribution profile to be downloaded to the folder above
7. Encode the .mobileprovision it to base64 string using following command
`openssl base64 -in <file> | pbcopy`

## GitHub Secrets

`APPLE_DEV_CERTIFICATE`
'AppleDevelopment.p12 file from Xcode Account as a base64 string.'

`APPLE_DEV_CERTIFICATE_PASSWORD`
'Password for the AppleDevelopment.p12 certificate.'

`APPLE_DEV_PROVISIONING_PROFILE`
'Developer provisioning profile as a base64 string.'

`APPLE_DEV_PROVISIONING_PROFILE_UUID`
'Developer provisioning profile as a base64 string.'

`APPLE_DIS_CERTIFICATE`
'AppleDistribution.p12 file from Xcode Account as a base64 string.'

`APPLE_DIS_CERTIFICATE_PASSWORD`
'Password for the AppleDistribution.p12 certificate.'

`APPLE_DIS_PROVISIONING_PROFILE`
'Distribution provisioning profile as a base64 string.'

`APPLE_DIS_PROVISIONING_PROFILE_UUID`
'Distribution provisioning profile as a base64 string.'

`KEYCHAIN_PASSWORD`
'Keychain password.'