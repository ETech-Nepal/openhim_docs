# 07 — Manual Setup (no automation scripts)

Everything the scripts in [06](06-automated-setup.md) do, done by hand. An
administrator can install and operate the system using only this document plus
[05](05-vps-deployment.md) for host prep.

Run from the repo root unless stated. `<like-this>` = placeholder.

---

## 1. Host prep (manual equivalent of `deploy-vps.sh`)

```bash
sudo apt-get update && sudo apt-get -y upgrade
sudo apt-get install -y ca-certificates curl git jq openssl python3 wireguard ufw
curl -fsSL https://get.docker.com | sh
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER" && newgrp docker

sudo mkdir -p /opt/openhie && sudo chown "$USER:$(id -gn)" /opt/openhie
cd /opt && git clone https://github.com/ETech-Nepal/openhim.git openhie && cd openhie

for d in mediator admin-mediator patient-portal-mediator fhir-intake-mediator; do
  cp "$d/.env.example" "$d/.env"
done
mkdir -p openhim-config
[ -f openhim-config/realm-public.pem ] || touch openhim-config/realm-public.pem
chmod 600 */.env openhim-config/realm-public.pem
```

Root `.env` (domain mode):

```bash
cat > .env <<'EOF'
DOMAIN=hie.example.org
KEYCLOAK_PUBLIC_URL=https://keycloak.hie.example.org
KEYCLOAK_ISSUER=https://keycloak.hie.example.org/realms/openhie
EOF
```

Root `.env` (raw-IP mode): replace with `VPS_IP=`, `KEYCLOAK_PUBLIC_URL=http://<ip>`,
`KEYCLOAK_ISSUER=http://<ip>/realms/openhie`.

---

## 2. Start the stack

```bash
docker compose --profile vps up -d --build      # or --profile vps-ip, or no flag for local
docker compose ps
```

---

## 3. OpenHIM root password (manual equivalent of `SETUP.md` §2)

There is no CLI for the first-login password change — it must be done in the
Console ([08 §3](08-gui-setup.md)) or via the API after login. GUI:

1. Accept the self-signed cert: browse `https://<host>:8080/heartbeat`.
2. `http://<host>:9000` → log in `root@openhim.org` / `openhim-password` → set a
   new password.

Propagate by hand:

```bash
NEWPW='<new-password>'
for d in mediator admin-mediator patient-portal-mediator fhir-intake-mediator; do
  sed -i "s/^OPENHIM_PASSWORD=.*/OPENHIM_PASSWORD=${NEWPW}/" "$d/.env"
done
docker compose up -d --force-recreate mediator admin-mediator patient-portal-mediator fhir-intake-mediator
```

---

## 4. Keycloak realm (manual equivalent of `setup.sh`)

### 4a. Realm

```bash
KC="docker exec keycloak /opt/keycloak/bin/kcadm.sh"
$KC config credentials --server http://localhost:8080 --realm master --user admin --password admin
$KC get realms/openhie >/dev/null 2>&1 || $KC create realms -s realm=openhie -s enabled=true
```

(Or GUI: Admin Console `http://<host>:8083` → realm dropdown → **Create realm** →
`openhie`.)

### 4b. Demo client + user (only if you want password-grant demo tokens)

```bash
$KC create clients -r openhie -s clientId=demo-client -s publicClient=true \
  -s standardFlowEnabled=false -s directAccessGrantsEnabled=true
$KC create users -r openhie -s username=demo -s enabled=true
$KC set-password -r openhie --username demo --new-password demo123
DEMO_SUB=$($KC get users -r openhie -q username=demo --fields id --format csv --noquotes)
$KC update users/$DEMO_SUB -r openhie -s 'requiredActions=[]' -s emailVerified=true \
  -s email=demo@example.com -s firstName=Demo -s lastName=User
```

The last `update` matters: the realm's default User Profile requires
email/firstName/lastName, and without them the password grant fails with
"Account is not fully set up" (`keycloak/setup.sh` comment).

---

## 5. Realm public key into OpenHIM (manual equivalent of `extract-realm-pubkey.sh`)

```bash
KEY=$(curl -fsS http://localhost:8083/realms/openhie | jq -r .public_key)
mkdir -p openhim-config
{ echo "-----BEGIN PUBLIC KEY-----"; echo "$KEY" | fold -w64; echo "-----END PUBLIC KEY-----"; } \
  > openhim-config/realm-public.pem

openssl pkey -pubin -in openhim-config/realm-public.pem -noout && echo OK

docker compose up -d --force-recreate openhim-core
docker compose restart mediator admin-mediator patient-portal-mediator fhir-intake-mediator
```

If `realm-public.pem` was created as a directory by Docker:
`docker compose stop openhim-core && rm -rf openhim-config/realm-public.pem` then
redo the block.

The `openhim-core` entrypoint reads this file into
`authentication_jwt_secretOrPublicKey` at boot
(`docker-compose.yml` `entrypoint:`). OpenHIM's JWT settings are already in the
compose file: `authentication_jwt_algorithms: "RS256"` (plain string, **not**
`["RS256"]`), `authentication_jwt_audience: "account"`,
`authentication_jwt_issuer: ${KEYCLOAK_ISSUER:-http://localhost:8083/realms/openhie}`.

---

## 6. Onboard a hospital by hand (manual equivalent of `onboard-hospital.sh`)

Let `NHFR=3130400221`, `NAME="Bharatpur Hospital"`,
`NHFR_SYS=http://mohp.gov.np/fhir/NamingSystem/nhfr`.

### 6a. HAPI Organization (== `create-org.sh`)

```bash
curl -sS -k -X PUT "http://localhost:8081/fhir/Organization?identifier=${NHFR_SYS}|${NHFR}" \
  -H 'Content-Type: application/fhir+json' \
  -d "{\"resourceType\":\"Organization\",\"active\":true,\"name\":\"${NAME}\",
       \"identifier\":[{\"use\":\"official\",
         \"type\":{\"coding\":[{\"system\":\"http://terminology.hl7.org/CodeSystem/v2-0203\",\"code\":\"FI\"}]},
         \"system\":\"${NHFR_SYS}\",\"value\":\"${NHFR}\"}]}" | jq .
```

### 6b. RSA keypair + Keycloak private_key_jwt client (== `create-jwt-client.sh`)

```bash
mkdir -p keycloak/keys
openssl genrsa -out "keycloak/keys/${NHFR}.key.pem" 2048
openssl rsa -in "keycloak/keys/${NHFR}.key.pem" -pubout -out "keycloak/keys/${NHFR}.pub.pem"
PUB_DER_B64=$(openssl rsa -in "keycloak/keys/${NHFR}.key.pem" -pubout -outform DER 2>/dev/null | base64 -w0)

KC="docker exec keycloak /opt/keycloak/bin/kcadm.sh"
$KC config credentials --server http://localhost:8080 --realm master --user admin --password admin
$KC create clients -r openhie \
  -s clientId=$NHFR -s publicClient=false -s standardFlowEnabled=false \
  -s serviceAccountsEnabled=true -s clientAuthenticatorType=client-jwt \
  -s "attributes.\"jwt.credential.public.key\"=$PUB_DER_B64" \
  -s 'attributes."token.endpoint.auth.signing.alg"=RS256' \
  -s 'attributes."use.jwks.url"=false'
CLIENT_UUID=$($KC get clients -r openhie -q clientId=$NHFR --fields id --format csv --noquotes)
```

### 6c. Protocol mapper: force token `sub` = NHFR code

```bash
$KC create "clients/$CLIENT_UUID/protocol-mappers/models" -r openhie \
  -s name=sub-as-nhfr -s protocol=openid-connect \
  -s protocolMapper=oidc-hardcoded-claim-mapper \
  -s 'config."claim.name"=sub' -s "config.\"claim.value\"=$NHFR" \
  -s 'config."jsonType.label"=String' -s 'config."access.token.claim"=true' \
  -s 'config."id.token.claim"=false' -s 'config."userinfo.token.claim"=false'
```

If Keycloak refuses to override `sub`: skip this and use the
`FACILITY_REGISTRY_JSON` fallback (§6f).

### 6d. Verify the token `sub`

```bash
TOKEN=$(./keycloak/get-jwt-client-token.sh $NHFR)   # or inline the assertion+grant, see 6e
python3 -c 'import base64,json,sys; p=sys.stdin.read().strip().split(".")[1]; p+="="*(-len(p)%4); print(json.loads(base64.urlsafe_b64decode(p))["sub"])' <<<"$TOKEN"
# must print 3130400221
```

### 6e. Get a token without the script (== `get-jwt-client-token.sh`)

```bash
CLIENT_ID=$NHFR
TOKEN_EP=http://localhost:8083/realms/openhie/protocol/openid-connect/token
b64url(){ openssl base64 -A | tr '+/' '-_' | tr -d '='; }
HDR=$(printf '{"alg":"RS256","typ":"JWT"}' | b64url)
NOW=$(date +%s)
PL=$(printf '{"iss":"%s","sub":"%s","aud":"%s","jti":"%s","exp":%d,"iat":%d}' \
  "$CLIENT_ID" "$CLIENT_ID" "$TOKEN_EP" "$(openssl rand -hex 16)" $((NOW+60)) $NOW | b64url)
SIG=$(printf '%s' "$HDR.$PL" | openssl dgst -sha256 -sign "keycloak/keys/${NHFR}.key.pem" | b64url)
ASSERTION="$HDR.$PL.$SIG"
TOKEN=$(curl -s -X POST "$TOKEN_EP" \
  -d grant_type=client_credentials -d client_id="$CLIENT_ID" \
  -d client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer \
  -d client_assertion="$ASSERTION" | jq -r .access_token)
```

### 6f. OpenHIM Client (== `create-hip-client.js`)

Register `clientID` = the token `sub` with role `np-fhir-clients`, no password.
Simplest is still the bundled script:

```bash
docker exec -e HIP_CLIENT_SUB="$NHFR" -e HIP_CLIENT_NAME="$NAME" \
  mediator node scripts/create-hip-client.js
```

Fully by hand via the OpenHIM API (needs an auth handshake — the API uses a
salted-token scheme, so a raw `curl` is awkward; the GUI is easier):

- GUI: OpenHIM Console → **Clients** → **+ Client** → Client ID `<sub>`, add role
  `np-fhir-clients`, Authentication **Custom Token** / none (JWT-only), Save
  ([08 §3](08-gui-setup.md)).

**Fallback when 6c failed:** leave `clientID` as the Keycloak service-account
UUID and add to `mediator/.env`:

```
FACILITY_REGISTRY_JSON={"<keycloak-uuid>":"3130400221"}
```

then `docker compose up -d --force-recreate mediator`. `resolveFacility()` in
`mediator/src/providers/jempiProvider.js` maps the UUID → NHFR code.

---

## 7. System (BFF) clients — manual

### Admin portal BFF client

```bash
docker exec -e ADMIN_CLIENT_PASSWORD='<same-as-BFF>' \
  admin-mediator node scripts/create-admin-client.js
```

Or GUI: **Clients** → **+ Client** → ID `admin-portal`, role `np-admin-clients`,
Authentication **Basic**, set the password.

### Patient portal BFF client

```bash
docker exec -e PORTAL_CLIENT_PASSWORD='<same-as-BFF>' \
  patient-portal-mediator node scripts/create-portal-client.js
```

Or GUI: ID `patient-portal`, role `patient-portal-clients`, Basic auth.

---

## 8. Channels — manual (normally automatic)

Mediators upsert their channels on boot (`syncChannels()`), so this is only
needed if you disabled that or want to inspect it. GUI: OpenHIM Console →
**Channels** → **+ Channel** with the values from
[06 §6.9](06-automated-setup.md) (URL pattern, methods, allowed roles, route
host = the compose service name, route port = the mediator's `MEDIATOR_PORT`).

---

## 9. JeMPI connectivity — manual

Identical to [05 §9](05-vps-deployment.md): edit `JEMPI_BASE_URL` in
`mediator/.env` and `admin-mediator/.env`, `docker compose up -d --force-recreate
mediator admin-mediator`, verify with `curl <base>/countRecords`.

---

## 10. JeMPI linker config — manual (on the JeMPI host, not here)

See [11 — MPI](11-mpi-jempi.md) §7 and `jempi-config/README.md`. Summary: copy
`jempi-config/config-reference-link-dp.json` onto the JeMPI host's
`data-config` dir, run `./use.sh config-reference-link-dp.json`, set
`LINKER_MATCH_THRESHOLD=0.75` / `LINKER_MATCH_THRESHOLD_MARGIN=0.10` on the
linker service, and **regenerate the Dgraph schema** (the change adds a `dob`
index — a plain restart is not enough).

---

## 11. Verify (manual)

```bash
TOKEN=$(./keycloak/get-jwt-client-token.sh 3130400221)
curl -k -sS -X POST https://localhost:5000/fhir/Patient \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/fhir+json' \
  -d '{"resourceType":"Patient","name":[{"family":"SHRESTHA","given":["KAMANA"]}],
       "gender":"female","birthDate":"2001-06-25"}' | jq '{id, identifier, meta}'
```

`201`/`200` + `nepal-health-id` + `jempi-golden-uid` in `identifier`, and a
`source-facility` tag = `3130400221` in `meta.tag`.
