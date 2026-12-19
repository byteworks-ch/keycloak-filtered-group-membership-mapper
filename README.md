# Keycloak: Filtered Group Membership Mapper

A Keycloak Protocol Mapper that extends the built-in **Group Membership Mapper** by allowing regex-based exclusion of groups before they are included in tokens.

This is useful when you want to:
- Prevent specific groups from being exposed to a client
- Reduce token size by removing irrelevant groups

---

## ✨ Features

- 🔍 Regex-based **exclusion filtering** of group names
- 🎯 Works per client scope
- 🔐 Prevents sensitive or internal groups from appearing in tokens
- 🧩 Fully compatible with Keycloak Group Membership mapper
- ⚙️ Drop-in replacement for the default mapper

---

## 💡 Why this exists

Keycloak’s built-in **Group Membership mapper** always includes all groups assigned to a user.

In many real-world setups this becomes a problem:
- Users belong to many groups
- Some groups are internal and should not be exposed to clients
- Different clients should only see a subset of group memberships

Keycloak does not provide native support for filtering groups per client scope. This mapper solves that by allowing regex-based exclusion rules.

---

## 🚀 How it works

This mapper behaves like the standard Group Membership mapper, but applies a **regex exclusion filter** before adding groups to the token.

### Important behavior

- If a group **matches** the regex → ❌ it is removed
- If a group **does NOT match** → ✅ it is included

---

### Example

Given user groups:

```
/app1/user
/app1/admin
/app2/user
/app2/admin
/shared/auditors
```

With regex:

```
^/app1/.*$
```

Groups excluded from the token:

```
/app1/user
/app1/admin
```

Final token content:

```
/app2/user
/app2/admin
/shared/auditors
```

---

## ⚙️ Configuration

After deploying the provider JAR to Keycloak, add the mapper in the admin console, either for a single client:

```
Clients → <client> → Client scopes → <client>-dedicated → Add mapper → By configuration
```

or for a shared client scope:

```
Client scopes → <scope> → Mappers → Add mapper → By configuration
```

### OIDC mapper settings

Mapper type: **Filtered Group Membership**

| Setting | Description |
|--------|-------------|
| Token Claim Name | Name of the claim (e.g. `groups`) |
| Full group path | Include full group path, e.g. `/top/level1/level2` (default: on) |
| Exclude Groups (Regex) | Regex used to exclude matching groups |
| Add to ID token / access token / userinfo / … | Which tokens contain the claim (same options as the built-in mapper) |

### SAML mapper settings

Mapper type: **Filtered Group list**

| Setting | Description |
|--------|-------------|
| Group attribute name | Name of the SAML attribute, e.g. `member` or `memberOf` (default: `member`) |
| Friendly Name | Optional friendly name of the attribute |
| SAML Attribute NameFormat | `Basic`, `URI Reference` or `Unspecified` |
| Single Group Attribute | On: one attribute with multiple values. Off: one attribute per group (default: on) |
| Full group path | Include full group path, e.g. `/top/level1/level2` (default: on) |
| Exclude Groups (Regex) | Regex used to exclude matching groups |

---

## 🧠 Exclusion filter behavior

The regex is applied to each group's **full path** individually (e.g. `/app1/admin`), even if *Full group path* is turned off:

- Match → group is removed
- No match → group is included

The pattern matches **anywhere** in the path (Java `Matcher.find()`), so `admin` removes every group with `admin` in its path. Use `^` and `$` to anchor it.

If the regex is empty or not set, all groups are included, as with the built-in Keycloak mapper.

With *Full group path* turned off, a group name can appear more than once (e.g. `user` from both `/app1/user` and `/app2/user`), as with the built-in mapper.

---

## 🧪 Regex examples

| Goal | Regex (excluded groups) |
|------|-------------------------|
| Hide all `/app1` groups | `^/app1/.*$`            |
| Hide all admin groups | `.*admin.*`             |
| Hide shared groups | `^/shared/.*$`          |
| Hide multiple apps | `^/(app1\|app2)/.*$`    |
| Hide everything except app1 | `^(?!/app1/).*`         |

---

## 🔐 Security considerations

This mapper is useful in multi-tenant or microservice environments where:
- Group visibility must be restricted per client
- Internal group structure should not leak into tokens
- Tokens should remain minimal and relevant

⚠️ Important:
Regex misconfiguration can unintentionally expose or hide groups. Always validate patterns carefully.

---

## ⚠️ Limitations

- Only filters **group names (paths)**, not attributes or roles
- Does not modify Keycloak group assignments—only token output
- Requires careful regex design to avoid accidental exclusions
- Applies per token generation, not at user/group storage level

---

## 🛠 Compatibility

| | |
|---|---|
| Minimum Keycloak version | **26.0.0** |
| Tested with | **26.8.3** |
| Java (build) | 17 or newer |
| Protocols | OpenID Connect (OIDC), SAML |

The plugin is compiled against the minimum version (`keycloak.version` in `pom.xml`), which makes sure it does not use any API newer than that. It is tested against the latest version via `docker-compose.yml`.

ℹ️ Keycloak logs the warning `KC-SERVICES0047 … is implementing the internal SPI protocol-mapper` on startup. This is expected for custom protocol mappers: the SPI is internal and may change without notice, so test the plugin again after each Keycloak update.

---

## 📦 Installation

### 1. Build the JAR

Requires JDK 17+ and Maven.

```bash
mvn clean package
```

### 2. Install the JAR

Copy `target/filtered-group-membership-mapper.jar` to the `providers/` directory of your Keycloak installation (`/opt/keycloak/providers/` in the official container image).

### 3. Restart Keycloak

Restart Keycloak. If you run an optimized server (`start --optimized`), run `kc.sh build` first.

---

## 🧑‍💻 Local testing

```bash
mvn clean package
docker compose up
```

This starts Keycloak 26.8.3 at http://localhost:8080 (admin / admin) with the plugin loaded and the realm from `src/test/resources/` imported. A remote debugger can be attached on port 8787.
