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
    - Instance - the external tenant OpenID host. 

      _Important: looks like `https://ntsexternal.ciamlogin.com` and not like `https://ntsexternal.onmicrosoft.com`_
    - TenantId - the external tenant Id
    - ClientId - the client application ClientId
    - ResourceClientId - the MessageBug applicaiton ClientId

4. Enable User flow
    - Create a signup-and-signin User flow in external tennant
    - Link application - User > Applications > Add