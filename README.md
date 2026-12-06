# Microsoft Entra ID and Okta SAML Federation Lab

This lab connects Microsoft Entra ID to Okta using SAML 2.0. Entra authenticates the lab users, and Okta accepts that authentication to establish a session. Existing Okta accounts are linked rather than creating new users through Just In Time (JIT) provisioning.

The validation covers sign in from Microsoft My Apps, sign in starting at Okta, separate MFA requirements, direct administrative access, and denial of a new federated sign in after removing an Entra application assignment.

## Results

| Validation | Observed result |
| --- | --- |
| Maya and Liam launch the application from Microsoft My Apps | Both reach their Okta dashboards |
| Maya and Liam start at the Okta sign in page | Both route to Entra and return to Okta successfully |
| Okta administrator signs in using a fresh private session | Direct Okta password and Keeper passkey authentication succeeds without an Entra redirect |
| Liam's Entra application assignment is removed | A new federated sign in is denied with AADSTS50105 |
| Maya signs in after Liam's removal | Her assigned access remains available |
| Incoming SAML claims are aligned with the Okta IdP profile | Subsequent tests no longer show the Unknown Profile Attribute event |

## Architecture and scope

Microsoft Entra ID is the external identity provider for this trust. Okta is the SAML service provider. Okta's internal dashboard subsequently uses its own application authentication flow; the OIDC events in the logs do not change the SAML protocol used between Entra and Okta.

| Component | Responsibility in this lab |
| --- | --- |
| Entra enterprise application: Okta Federation Lab | SAML configuration and user assignment |
| Okta identity provider: Microsoft Entra ID Lab | Trusts Entra assertions and links existing accounts |
| Okta group: SG-Okta-Lab-Users | Limits automatic account linking to lab users |
| Okta routing rule: Entra Federation Lab Users | Routes the two exact lab usernames to Entra |
| Okta administrator | Retains a separate direct authentication path |

Maya Patel and Liam Carter already exist in Entra. Separate Okta accounts were created with usernames matching their Entra user principal names (UPNs). Matching names enables the configured account matching; it does not synchronize the directories.

No SCIM provisioning, group synchronization, downstream application integration, or identity governance platform was configured in this project. The dashboard is intentionally empty because no downstream applications have been assigned.

## 1. Establish the Okta baseline

Use an Okta Integrator Free Plan organization and an Entra tenant. Create the Okta group `SG-Okta-Lab-Users` and add Maya and Liam. Keep the administrator outside this group.

Create the two Okta users with usernames matching their Entra UPNs. Set initial passwords, complete the required password changes, and enroll Google Authenticator for the test users. Verify each can reach the Okta dashboard before adding federation.

The administrator uses a password and a Keeper passkey. Google Authenticator was used for the lab accounts because the Keeper extension was unavailable in the private browser session.

![Okta Admin Console](Images/01-Okta-Admin-Console.png)

![Okta Authenticators](Images/02-Okta-Authenticators.png)

![Okta Admin Authentication Policy](Images/03-Okta-Admin-Authentication-Policy.png)

![Okta Lab Group Members](Images/04-Okta-Lab-Group-Members.png)

![Maya Okta Initial Sign In](Images/05-Maya-Okta-Initial-Sign-In.png)

![Liam Okta Initial Sign In](Images/06-Liam-Okta-Initial-Sign-In.png)


## 2. Configure the SAML trust

Create a non gallery enterprise application named `Okta Federation Lab` in Entra and select SAML single sign on. Require assignment and initially assign both Maya and Liam directly.

Entra required an Identifier and Reply URL before the certificate download became available. Temporary values were used only to initialize the configuration. Replace them with the actual Okta values after creating the IdP trust; temporary URLs are not the final configuration.

Download the Entra signing certificate in Base64 format. In this lab, the file picker did not display the downloaded certificate extension. Renaming the PEM encoded certificate to `.pem` allowed upload. Renaming an extension does not convert certificate encoding.

In Okta, create a SAML 2.0 identity provider named `Microsoft Entra ID Lab`.

| Okta setting | Configured value or source |
| --- | --- |
| IdP usage | SSO only |
| IdP issuer URI | Entra's Microsoft Entra Identifier |
| IdP Single Sign On URL | Entra's Login URL |
| IdP signature certificate | Downloaded Entra signing certificate |
| Request binding | HTTP REDIRECT |
| Sign SAML authentication requests | Enabled; SHA-256 signature algorithm |
| Response signature verification | Response or Assertion |
| Response signature algorithm | SHA-256 |
| Assertion Consumer Service URL | Trust specific |
| Maximum clock skew | 2 minutes |
| Trust claims from this identity provider | Disabled |

Copy the generated values from the saved Okta trust into Entra:

| Entra Basic SAML Configuration | Okta source |
| --- | --- |
| Identifier (Entity ID) | Audience URI |
| Reply URL (Assertion Consumer Service URL) | Assertion Consumer Service URL |

Use the exact copied values for the organization, rather than constructing them manually.

![Okta Entra Identity Provider](Images/07-Okta-Entra-Identity-Provider.png)

![Entra Okta App Assignments](Images/08-Entra-Okta-App-Assignments.png)


## 3. Match existing accounts

Configure the Okta trust as follows:

| Setting | Value |
| --- | --- |
| Use Persistent Name ID | Enabled |
| IdP username | `idpuser.subjectNameId` |
| Match against | Okta Username |
| Automatic account linking | Enabled |
| Include specific groups | SG-Okta-Lab-Users |
| Exclude admins | Enabled |
| If no match is found | Redirect to Okta sign in page |
| Create new user (JIT) | Disabled |

In Entra, configure the Unique User Identifier (Name ID) with **Persistent** format and `user.userprincipalname` as the source attribute. The UPN must match the existing Okta username for the initial matching used in this lab. Using Persistent as the format does not make a UPN immutable; UPN changes were not tested.

Maya's successful event explicitly reported `Account linked to existing Okta User`, confirming the existing account was used.

![Maya Entra to Okta SSO](Images/09-Maya-Entra-to-Okta-SSO.png)

![Maya Federation Account Linking](Images/10-Maya-Federation-Account-Linking.png)


## 4. Resolve Unknown Profile Attribute events

Initial testing reached the dashboard, but logged `Unknown Profile Attribute` immediately before the successful IdP authentication event. A successful final login therefore did not mean every preceding processing step was clean.

Compare `DebugContext → DebugData → AttributeNames` with the external names defined in the Okta identity provider profile. The original Entra claim names did not match the simple external names expected by the existing Okta first name, last name, and email attributes.

Adjust the additional Entra claims to match those attributes:

| Claim name | Source attribute | Namespace |
| --- | --- | --- |
| firstName | `user.givenname` | Blank |
| lastName | `user.surname` | Blank |
| email | `user.userprincipalname` | Blank |

Using UPN for the lab email claim avoids depending on a populated `user.mail` attribute. It does not establish that the user has a working mailbox. Keep the Name ID configuration separate from these additional claims.

![Entra Okta SAML Claims](Images/11-Entra-Okta-SAML-Claims.png)


The next failure listed the remaining namespaced claims. Add optional custom attributes to the **Okta IdP user profile**, using these exact external names. They were not added to the main Okta user profile, and no additional main profile mappings were configured.

| Display name | Variable name | Data type | External name |
| --- | --- | --- | --- |
| Entra Tenant ID | entraTenantId | string | `http://schemas.microsoft.com/identity/claims/tenantid` |
| Entra Identity Provider | entraIdentityProvider | string | `http://schemas.microsoft.com/identity/claims/identityprovider` |
| Entra Object ID | entraObjectId | string | `http://schemas.microsoft.com/identity/claims/objectidentifier` |
| Entra Name | entraName | string | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name` |
| Entra Authentication Methods | entraAuthenticationMethods | string array | `http://schemas.microsoft.com/claims/authnmethodsreferences` |

The identityprovider attribute was initially missed. A later event listed only that remaining claim; adding it removed the warning from the subsequent tested flows. Follow the exact claim names in the current event rather than adding unrelated attributes.

Repeat fresh sign ins for both users and review the System Log. The final sequences show successful IdP authentication, Okta MFA, and dashboard access without the earlier attribute failure.

![Maya Federation Clean System Log](Images/12-Maya-Federation-Clean-System-Log.png)

![Liam Entra to Okta SSO](Images/13-Liam-Entra-to-Okta-SSO.png)

![Liam Federation Clean System Log](Images/14-Liam-Federation-Clean-System-Log.png)


## 5. Route sign ins that start at Okta

Create the routing rule `Entra Federation Lab Users` above the Default Rule.

| Condition | Value |
| --- | --- |
| User IP | Anywhere |
| Device platform | Any device |
| Application | Any application |
| User matches | Regex on login |
| Identity provider | Microsoft Entra ID Lab |

Use the expression below with the actual lab UPN suffix substituted for `LAB_TENANT`:

```regex
^(maya\.patel|liam\.carter)@LAB_TENANT\.onmicrosoft\.com$
```

This scopes routing to the two lab usernames. Keep the Default Rule pointed to Okta so the administrator retains direct authentication.

![Okta Entra Routing Rule](Images/15-Okta-Entra-Routing-Rule.png)


Close all private windows between user tests to avoid reusing the same private browsing session. Open a new private session, navigate directly to the Okta organization URL, and enter Maya's full username. Verify the redirect to Entra, complete authentication, and return to Okta. Repeat for Liam.

Both users completed Microsoft authentication and MFA, then a separate Google Authenticator prompt in Okta. MFA sharing was not enabled in this trust. The extra Okta challenge is recorded as CHALLENGE followed by SUCCESS; it is not itself a failed sign in.

![Maya Okta Initiated Federation](Images/16-Maya-Okta-Initiated-Federation.png)

![Maya Okta Initiated Federation Log](Images/17-Maya-Okta-Initiated-Federation-Log.png)

![Liam Okta Initiated Federation](Images/18-Liam-Okta-Initiated-Federation.png)

![Liam Okta Initiated Federation Log](Images/19-Liam-Okta-Initiated-Federation-Log.png)


Test the administrator in another fresh private session while keeping the existing administrative session available. The administrator authenticated directly with an Okta password and Keeper passkey, with no Entra redirect.

![Okta Admin Direct Authentication](Images/20-Okta-Admin-Direct-Authentication.png)


## 6. Remove one user's federation assignment

In Entra, open `Okta Federation Lab → Users and groups` and remove Liam's direct assignment. Keep Maya assigned. Do not delete either user or change the routing rule.

![Entra Liam Federation Assignment Removed](Images/21-Entra-Liam-Federation-Assignment-Removed.png)


Start a fresh private session at the Okta URL and enter Liam's full username. The routing rule still sends him to Entra, but Entra denies access to the enterprise application with **AADSTS50105** because he is no longer assigned. Completing Microsoft authentication does not grant authorization to every application.

![Liam Federation Access Denied](Images/22-Liam-Federation-Access-Denied.png)


Test Maya through the same entry point in a separate fresh session. She still reaches Okta successfully. Leave Liam unassigned as the final demonstrated state.

![Maya Federation Access Retained](Images/23-Maya-Federation-Access-Retained.png)


## Security boundaries and limitations

- Routing selects an identity provider; it was not configured as an enforcement control against all alternative authentication paths.
- Removing Liam's Entra application assignment blocked the tested new federated sign in. It did not disable his Okta account or remove his Okta group membership.
- Existing Okta sessions were not revoked or tested for termination. Local Okta authentication after assignment removal was not tested.
- JIT account creation is disabled, and automatic account linking is scoped to the lab group with administrators excluded.
- This project demonstrates federation and application assignment control, not automated employee offboarding or provisioning synchronization.
- Successful dashboard access does not demonstrate access to a downstream business application.
- Keep certificate expiration and renewal in an operational maintenance plan. Certificate rotation was not tested here.

## Lessons learned

Authentication, authorization, provisioning, and governance are separate responsibilities. This lab demonstrates that a user can authenticate to Microsoft yet be denied an application because the assignment is missing. It also shows why successful final access should be checked against the preceding log events: the original claim mismatch generated a warning even when the overall sign in completed.

Preserving direct administrative access allowed federation changes to be tested without making the administrator dependent on the external trust. Exact claim names and careful account linking scope were central to getting clean, repeatable results.

## Evidence and repository hygiene

All 23 numbered evidence images are stored in `Images/` and referenced above. Screenshots document the observed lab state, not a production deployment. Redact public client IP addresses, personal account headers, and precise location data before publishing. Do not commit passwords, MFA enrollment QR codes, recovery codes, private keys, session cookies, or token values.
