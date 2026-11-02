# 07. Manual Setup

Every scripted onboarding step done by hand. The scripts are described in [06](06-automated-setup.md).

## Step 7: Keycloak Realm and Client Administrator

Keycloak imports the `openhie` realm from `keycloak/realm-export.json` at first start and keeps it in its PostgreSQL database. OpenHIM and HAPI read signing keys from the realm JWKS endpoint; no key file is needed.

The Keycloak administration console is reachable only on the host (`http://localhost:8083`), or from a workstation through an SSH tunnel ("Service URLs on a local or single host").

Create the Keycloak client administrator `hie-client-admin` (role `realm-management/manage-clients`, not full realm administration), either with the script:

```bash
./scripts/create-realm-client-admin.sh
```

or manually:

1. In Keycloak, select realm **openhie**.
2. Go to **Users**, **Add user**. Create `hie-client-admin` and enable it.
3. Open **Credentials** and set a permanent password.
4. Open **Role mapping**, **Assign role**.
5. Choose **Filter by clients**, select **realm-management**, check **manage-clients** and assign it. Keep **create-client** if Keycloak also shows it.

The script prompts for both passwords and does not place them in shell history.

Then bring the realm to the configuration the platform expects:

```bash
./scripts/apply-realm-config.sh
```

It installs the client policy `dpop-for-all-clients` (executor `dpop-bind-enforcer`), which makes every client's tokens DPoP-bound; creates one client scope for each SMART v2 scope named in `keycloak/client-types.json`; and removes the demo client and user. It is idempotent. Run it after every upgrade, because `--import-realm` never changes a realm that already exists.

## Appendix A. Manual Facility Onboarding

Use a real NHFR code in place of `<NHFR_CODE>`.

1. **HAPI Organization.** HAPI accepts no write without a token, so the Organization is written with the onboarding client. The conditional `PUT` keeps exactly one Organization per NHFR code:

```bash
TOKEN="$(./scripts/get-hospital-token.sh onboarding)"
curl -fsS -X PUT 'http://localhost:8081/fhir/Organization?identifier=http://nhfr.digitalhealth.gov.np|<NHFR_CODE>' \
  -H "Authorization: DPoP $TOKEN" -H 'Content-Type: application/fhir+json' -d '{
    "resourceType": "Organization",
    "meta": {"profile": ["http://fhir.digitalhealth.gov.np/core/StructureDefinition/np-core-organization"]},
    "active": true,
    "name": "<Facility name>",
    "identifier": [{"use": "official",
      "type": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "FI"}]},
      "system": "http://nhfr.digitalhealth.gov.np", "value": "<NHFR_CODE>"}]
  }'
```

2. **Key pair.**

```bash
mkdir -p keys
chmod 700 keys
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 \
  -out keys/<NHFR_CODE>.key.pem
openssl pkey -in keys/<NHFR_CODE>.key.pem -pubout \
  -out keys/<NHFR_CODE>.pub.pem
chmod 600 keys/<NHFR_CODE>.key.pem
```

3. **Keycloak client** (as `hie-client-admin`, realm **openhie**): **Clients**, **Create client**; OpenID Connect; Client ID `<NHFR_CODE>`; enable **Client authentication** and **Service accounts roles**; disable **Standard flow**; save. In **Credentials**, set the client authenticator to **Signed JWT** and the algorithm to RS256. In **Keys**, disable **Use JWKS URL** and import `keys/<NHFR_CODE>.pub.pem`. In **Advanced**, **Advanced settings**, turn on **OAuth 2.0 DPoP Bound Access Tokens Enabled** and save. In **Client scopes**, **Add client scope**, add every scope listed for the type (`hospital` or `laboratory`) in `keycloak/client-types.json` as **Default**.

4. **Mapper.** **Client scopes**, `<NHFR_CODE>-dedicated`, **Mappers**, **Configure a new mapper**, **Hardcoded claim**, with the values in "Hardcoded claim mapper values".

**Hardcoded claim mapper values**

| Field | Value |
| --- | --- |
| Name | `sub-as-client-id` |
| Token Claim Name | `sub` |
| Claim value | `<NHFR_CODE>` |
| Claim JSON Type | String |
| Add to access token | On |
| Add to ID token | Off |
| Add to userinfo | Off |

5. **OpenHIM client** (Console as root): **Clients**, **+ Client**; Client ID `<NHFR_CODE>`; name; role `hospital` or `laboratory`; leave Basic-auth credentials empty; save.

6. Transfer `keys/<NHFR_CODE>.key.pem` to the facility through a secure channel and remove the local copy.
