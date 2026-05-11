Overview
-
External tenant define a scope for end-user accounts.

NTS
-
1. Create NTS.Server.MessageBus registration
    - Expose API scope
2. Create NoTiming System App registration - this is the client static web app resource. Name is client-visible, hence breaking from the NTS.Client/NTS.Server convention
    - Add redirect urls for Auth
    - Configure NClientAuthenticationSettings.ClientId - Application Client Id
    - Add `nts-client-scope` API permission for `NTS.Server.MessageBus`
    - Grant permissions (table headers)
3. Configure NClientAuthenticationSettings:
    - Instance - the external tenant OpenID host. **Important**: looks like `https://ntsexternal.ciamlogin.com` and not like `https://ntsexternal.onmicrosoft.com`
    - TenantId - the external tenant Id
    - ClientId - the client application ClientId
    - ResourceClientId - the MessageBug applicaiton ClientId

4. Enable User flow
    - Create a signup-and-signin User flow in external tennant
    - Link application - User > Applications > Add

5. Configure user data inputs
    - Entra ID -> External Identifier -> Overview -> Custom user attributes - create custom attributes if required
    - User flows -> User attributes - Select the attributes to collect. This adds inputs for those properties on the MS signon page
    - User flows -> Page layouts - Configure the order and required/no

6. Configure token claims - without this step the values will not be added to the token
  Entra ID -> App registrations -> select app -> Overview -> Managed applications -> Single sign-on -> Attributes & Claims
  - built-in attributes - Add new claim:
      - Name - this is what to use in the app to match the claim value
      - Source - Select attribute
  - custom attributes - Add new claim:
      - Name - <your name>
      - Source - `Directory schema extension`
      - Select `b2c-extension-app`
      - Select the custom attribute - you should see the attributes we previously created

7. Update the app manifest
    App registrations -> select app -> Manifest - find the following values and set to `true`
    - `acceptMappedClaims` (located under `api` last time)
    - `isFallbackPublicClient` (root)


