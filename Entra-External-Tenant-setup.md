Overview
-
External tenant define a scope for end-user accounts.

NTS
-
2. Create NTS.Server.MessageBus registration
  - Expose API scope - 
1. Create NoTiming System App registration - this is the client static web app resource. Name is client-visible, hence breaking from the NTS.Client/NTS.Server convention
  - Add redirect urls for Auth
  - Configure NClientAuthenticationSettings.ClientId - Application Client Id
  - Add `nts-client-scope` API permission for `NTS.Server.MessageBus`