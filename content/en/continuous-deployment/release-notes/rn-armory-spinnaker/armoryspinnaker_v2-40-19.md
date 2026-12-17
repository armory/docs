---
title: v2.40.19 Armory Continuous Deployment Release (Spinnaker™ 2026.2.5)
toc_hide: true
version: 02.40.19
date: 2026-12-17
description: >
  Release notes for Armory Continuous Deployment v2.40.19.
---

<!--
MAKE SURE TO ADD 'LTS' OR 'FEATURE' TO THE TITLE TO INDICATE RELEASE CATEGORY.
FOR EXAMPLE, "Armory Continuous Deployment Release LTS" or "Armory Continuous Deployment Release Feature" so users know release category and support time period
-->

## 2026/12/17 release notes

>Note: If you experience production issues after upgrading Armory Continuous Deployment, roll back to a previous working version and report issues to [http://go.armory.io/support](http://go.armory.io/support).

## What's new in 2.40.19

{{% alert color="success" title="Changes since 2.40.18" %}}
These are the only changes in this release. Everything after this section is unchanged from earlier 2.40.x releases.

**Changes**

- Orca stages can opt out of merging expression evaluation errors and warnings into the stage's `exception.details.errors`. Set `ignoreExpressionEvaluationSummary` in the stage context to any value other than `false` to enable it. Orca still writes `expressionEvaluationSummary` to the stage context, and `failOnFailedExpressions` is unaffected. This is off by default ([#8620](https://github.com/spinnaker/spinnaker/pull/8620)).

**Fixed issues**

- Clouddriver no longer leaves an account without caching agents while its credentials are updated. Previously, the AWS, ECS, Google, Kubernetes, Docker, Azure, App Engine, Cloud Run, and Cloud Foundry handlers removed an account's agents and then added new ones. During that gap, the SQL cache cleanup treated the account's cached data as orphaned and deleted it, for example AWS Lambda data disappearing. The handlers now swap an account's agents in one step. For AWS, an updated account also releases the per-region public image and instance type slots it held, so its replacement agents are created again. This complements the cleanup protection added in 2.40.18 ([#8556](https://github.com/spinnaker/spinnaker/pull/8556)).
- Clouddriver no longer re-parses and re-saves every AWS account on each poll when the account definition source returns new instances each time, such as remote or plugin-based sources like URL-based accounts. Previously this rescheduled the caching agents on every poll, slowed the appearance of new accounts, and caused `credentials not found` errors on some pods. The AWS credentials parser now works on a copy of the account definition ([#8588](https://github.com/spinnaker/spinnaker/pull/8588)).
- Orca stage contexts no longer become unreadable because an expression evaluation summary key is too long. Previously, a failed composite expression was recorded under its whole string, and a key longer than Jackson's 200,000 character limit made the stage context fail to deserialize. Orca now records each failing `${...}` sub-expression separately, so a composite such as `a.${ENV1}.b.${ENV2}` produces two summary entries instead of one. Keys are capped at 1024 characters and descriptions are shortened. The `detail` returned by Orca's `evaluateExpression` and `evaluateVariables` endpoints can therefore have shorter keys and more entries. To restore the previous behavior, set `expression.legacy-evaluation-summary.enabled` to `true` in `orca-local.yml`. It defaults to `false`, is deprecated, will be removed in 2027.1.0, and Orca logs a warning when it is enabled. Executions already stored with oversized keys still fail to deserialize. An error stored under an old whole-string key in an execution that is running during the upgrade isn't cleared ([#8640](https://github.com/spinnaker/spinnaker/pull/8640)).
{{% /alert %}}

{{% alert color="info" title="Unchanged from previous 2.40.x releases" %}}
The sections below are carried over from 2.40.0 through 2.40.18 for reference.
{{% /alert %}}

## Security

Armory scans the codebase as we develop and release software. Contact your Armory account representative for information about CVE scans for this release.

**Base image updates for CVEs**

- The base images are updated to address CVE-2026-114938.

**emSign ECC Root CA - G3 removed from service images**

Service images no longer trust the `emSign ECC Root CA - G3` certificate authority ([#8242](https://github.com/spinnaker/spinnaker/pull/8242)), following reports of a CA trust issue with eMudhra's emSign hierarchy. Previous images still trusted it, along with the `EM DV/OV/EV TLS CA - G3B/G3C` and `EM OV CS CA - G3B/G3C` intermediates it issued. The images now upgrade the CA packages at build time, and the build fails if the certificate is still present in the JVM trust store. If your services connect to endpoints whose certificates chain to this root, those connections fail after the upgrade.

**Dependency updates for CVEs**

- Bouncy Castle 1.86.2 (CVE-2026-8763) ([#8287](https://github.com/spinnaker/spinnaker/pull/8287)). Earlier 2.40.x releases shipped an affected Bouncy Castle version.
- Freemarker 2.3.35 (CVE-2026-84939) ([#8286](https://github.com/spinnaker/spinnaker/pull/8286)).
- Tomcat 10.1.59 (CVE-2026-65182) ([#8268](https://github.com/spinnaker/spinnaker/pull/8268)).
- Netty 4.1.137.Final (CVE-2026-75595) ([#8267](https://github.com/spinnaker/spinnaker/pull/8267)).

## Breaking changes

> Breaking changes are kept in this list for 3 minor versions from when the change is introduced. For example, a breaking change introduced in 2.21.0 appears in the list up to and including the 2.24.x releases. It would not appear on 2.25.x release notes.

### Gate: Spring Security 5 Oauth2 Migration
Armory CD 2.38.0 removes deprecate Oauth2 annotations and uses Spring Security 5 DSL. In order to configure oauth2 in `gate-local.yml` have changed to:

## Google Oauth configuration
```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: <client-id>
            client-secret: <client-secret>
            authorization-grant-type: authorization_code
            redirect-uri: "https://<your-domain>/login/oauth2/code/google"
            scope: profile,email,openid
            client-name: google
        provider:
          google:
            authorization-uri: https://accounts.google.com/o/oauth2/auth
            token-uri: https://oauth2.googleapis.com/token
            user-info-uri: https://www.googleapis.com/oauth2/v3/userinfo
            user-name-attribute: sub
```
## Github Oauth2 configuration
```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          userInfoMapping:
            email: email
            firstName: ''
            lastName: name
            username: login
          github:
            client-id: <client-id>
            client-secret: <client-secret>
            authorization-grant-type: authorization_code
            redirect-uri: "https://<your-domain>/login/oauth2/code/github"
            scope: user,email
            client-name: github
        provider:
          github:
            authorization-uri: https://github.com/login/oauth/authorize
            token-uri: https://github.com/login/oauth/access_token
            user-info-uri: https://api.github.com/user
            user-name-attribute: login
```

### Orca: Tasks configuration changes
The following configuration properties have been restructured in `orca-local.yml`:

Previous Configuration:

```yaml
tasks:
  days-of-execution-history:
  number-of-old-pipeline-executions-to-include:
```

New configuration format

```yaml
tasks:
  controller:
    days-of-execution-history:
    number-of-old-pipeline-executions-to-include:
    optimize-execution-retrieval: <boolean>
    max-execution-retrieval-threads:
    max-number-of-pipeline-executions-to-process:
    execution-retrieval-timeout-seconds:
```

These changes improve query performance and execution retrieval efficiency, particularly for large-scale pipeline applications.

### Policy Engine (OPA) is now built into Armory CD

The Policy Engine is now built into the Armory CD distribution. The `Armory.PolicyEngine` plugin and the `armory.opa` configuration block are replaced by a native `armory.policy-engine` block. Remove the `Armory.PolicyEngine` plugin from `spinnaker.extensibility.plugins` in every service that had it configured and update the configuration block in `clouddriver-local.yml`, `front50-local.yml`, and any other service profile that references OPA:

Previous:
```yaml
armory:
  opa:
    enabled: true
    url: http://opa-server.opa:8181/v1
```

New:
```yaml
armory:
  policy-engine:
    enabled: true
    baseurl: http://opa-server.opa:8181/v1
```

The OPA server deployment and policies are unchanged.

### Kubernetes Agent (Kubesvc) is now built into Armory CD

The Scale Agent plugin (`Armory.Kubesvc`) is now built into the Armory CD Clouddriver image. The plugin, its repository, and the top-level `kubesvc:` configuration block must be replaced by the native `armory.kubesvc:` block in `clouddriver-local.yml`:

Previous:
```yaml
kubesvc:
  cluster: kubernetes

spinnaker:
  extensibility:
    plugins:
      Armory.Kubesvc:
        enabled: true
        version: 0.16.2
        extensions:
          armory.kubesvc:
            enabled: true
    repositories:
      armory-agent:
        url: https://raw.githubusercontent.com/armory-io/agent-k8s-spinplug-releases/master/repositories.json
```

New:
```yaml
armory:
  kubesvc:
    enabled: true
    cluster: kubernetes
```

All sub-properties (grpc, cache, heartbeat, operations, credentials) stay the same — only the parent key changes. Remove `Armory.Kubesvc` from `spinnaker.extensibility.plugins` and `armory-agent` from `spinnaker.extensibility.repositories`. The Armory Agent **service** deployed in target clusters is unchanged.

If Clouddriver fails to start after this change with a `Table 'kubesvc_cache' already exists` migration error, see [Clouddriver fails to start with a Kubesvc migration error](#clouddriver-fails-to-start-with-a-kubesvc-migration-error) under Known issues.

### Spring Boot 3.5 upgrade

Armory CD 2.40.3 upgrades to Spring Boot 3.5, the latest supported release. This is a major upgrade from Spring Boot 3.0 introduced in Armory CD 2.39.0. Plugins built against earlier Spring Boot versions will need to be updated to be compatible with this release.

**Actuator metrics export property changes** (introduced in 2.39.0)

If upgrading from a version prior to 2.39.0, note that the metrics export properties have moved:

| Old Property Prefix | New Property Prefix |
|---------------------|---------------------|
| `management.metrics.export.<product>` | `management.<product>.metrics.export` |

**Gate session data cleanup** (introduced in 2.39.0)

If upgrading from a version prior to 2.39.0, flush Gate's Redis session cache before upgrading:

```bash
redis-cli keys "spring:session*" | xargs redis-cli del
```

**Ignored `server.*` properties**

Earlier Spring Boot upgrades removed the following properties. Spring Boot ignores them without an error, so they have no effect if still set:

| Ignored property | Ignored since | Replacement |
|------------------|---------------|-------------|
| `server.max-http-header-size` | Armory CD 2.39.0 (Spring Boot 3.0) | `server.max-http-request-header-size` |
| `server.tomcat.max-http-header-size` | Spring Boot 2.2 | `server.max-http-request-header-size` |
| `server.tomcat.protocolHeader`, `remoteIpHeader`, `internalProxies` | Spring Boot 2.5 | `server.forward-headers-strategy` and `server.tomcat.remoteip.*` |
| `server.tomcat.httpsServerPort` | Never supported | `server.tomcat.remoteip.port-header` (default `X-Forwarded-Port`) |
| `server.session.cookie.*` | Spring Boot 2.0 | `server.servlet.session.cookie.*` |

If you raised the header limit with an old property, services are back on the 8KB default and reject larger headers, such as large SAML or OAuth tokens, with HTTP 400. Set the new property in the `spinnaker` profile to apply it to every service.

For example, this Gate profile:

```yaml
server:
  servlet:
    session:
      timeout: 86400
  session:
    cookie:
      same-site: none
      secure: true
  tomcat:
    max-http-header-size: 256KB
    httpsServerPort: X-Forwarded-Port
    internalProxies: .*
    protocolHeader: X-Forwarded-Proto
    remoteIpHeader: X-Forwarded-For
```

Becomes:

```yaml
server:
  forward-headers-strategy: native
  max-http-request-header-size: 256KB
  servlet:
    session:
      cookie:
        same-site: none
        secure: true
  session:
    timeout-in-seconds: 86400
```

- On Kubernetes, Spring Boot already applies `native` when no strategy is set; setting it explicitly matters on other platforms.
- `native` trusts forwarded headers only from private and loopback addresses. For a load balancer on another address, set `server.tomcat.remoteip.internal-proxies`.
- If your proxy strips a path prefix and sends `X-Forwarded-Prefix`, use `framework` instead. It trusts these headers from any client, so the proxy must overwrite them.
- Gate's session lifetime is set by `server.session.timeout-in-seconds` (default `3600`), not `server.servlet.session.timeout`.

### YAML parsing limits now configurable

Starting with SnakeYAML 1.33, strict safety limits are enforced by default (`maxAliasesForCollections = 50`, `codePointLimit = 3145728`). These can cause large or alias-heavy YAML files such as Kubernetes manifests to fail. Two new properties allow operators to override these limits:

```yaml
snakeyaml:
  max-aliases-for-collections: 500   # default: 50
  code-point-limit: 10485760         # default: 3145728
```

### AWS JDBC Driver Update

The AWS JDBC driver has been updated from the deprecated aws-mysql-jdbc driver (version 1.0.0) to the [AWS Advanced JDBC Wrapper](https://github.com/aws/aws-advanced-jdbc-wrapper).

This update adds support for IAM authentication with AWS Aurora Global Database endpoints. The previous driver did not support global database endpoint format (`*.global.rds.amazonaws.com`) when using IAM authentication, resulting in the error:

```
java.sql.SQLException: Unsupported AWS hostname '<hostname>.global.rds.amazonaws.com'.
Amazon domain name in format *.AWS-Region.rds.amazonaws.com is expected
```

**Note:** Standard database connections (without IAM authentication) continue to work as before and do not require any configuration changes.

**Affected services:** Front50, Orca, Clouddriver, Fiat

#### Configuration for IAM Authentication with Aurora Global Database

If you are using IAM authentication and want to connect to Aurora Global Database endpoints, update your JDBC connection string:

**New JDBC URL format:**

```
jdbc:aws-wrapper:mysql://<GLOBAL_ENDPOINT>:<PORT>/<DATABASE>?wrapperPlugins=iam&globalClusterInstanceHostPatterns=?.<CLUSTER_IDENTIFIER>.<REGION1>.rds.amazonaws.com,?.<CLUSTER_IDENTIFIER>.<REGION2>.rds.amazonaws.com&iamRegion=<CURRENT_REGION>
```

**Example:** If your Aurora Global Database has:
- Global endpoint: `mydb-global.global-xxxxx.global.rds.amazonaws.com`
- Primary (us-west-2): `mydb.cluster-abc123.us-west-2.rds.amazonaws.com`
- Secondary (us-east-1): `mydb.cluster-abc123.us-east-1.rds.amazonaws.com`

Configure the JDBC URL as:
```
jdbc:aws-wrapper:mysql://mydb-global.global-xxxxx.global.rds.amazonaws.com:3306/front50?wrapperPlugins=iam&globalClusterInstanceHostPatterns=?.cluster-abc123.us-west-2.rds.amazonaws.com,?.cluster-abc123.us-east-1.rds.amazonaws.com&iamRegion=us-west-2
```

### Orca: Lambda invoke payload artifact resolution

Lambda invoke stages now support SpEL expression evaluation and expected-artifact binding in payload artifacts.

Previously, Lambda invocation used a custom `LambdaPipelineArtifact` class that did not participate in Orca's standard artifact resolution flow. The artifact was fetched inside Clouddriver's atomic `invokeLambdaFunction` operation, so Orca could not evaluate expressions or bind expected artifacts before invocation.

With this release, a new Orca task `LambdaResolveInvokeArtifactTask` runs before `LambdaInvokeTask` when the feature flag is enabled:

- Reads the `payloadArtifact` from stage context.
- Resolve expected-artifact IDs and evaluate any SpEL expressions.
- Fetches the artifact content.
- Stores the resolved content in stage context as `resolvedPayload`.

`LambdaInvokeTask` then uses `resolvedPayload` and omits `payloadArtifact` when resolution happened, or falls back to the legacy behavior of passing `payloadArtifact` to Clouddriver when `resolvedPayload` is absent.

Enable the feature by setting the following configuration in `orca-local.yml`:

```yaml
stages:
  lambda-invoke:
    resolve-payload-artifact: true
```

### OSS Spinnaker images moved to GHCR

OSS Spinnaker images are no longer published to Google Artifact Registry (GAR) and now pull from GitHub Container Registry (GHCR) at `ghcr.io/spinnaker/`. **Armory CD images continue to be published to Docker Hub** (`docker.io/armory`) and are unaffected. If you consume any OSS Spinnaker images directly alongside your Armory CD deployment, update those image references to point to GHCR before upgrading.

### Halyard fully deprecated

Halyard is no longer supported and will not receive patches or updates. Migrate to [spinnaker-kustomize](https://github.com/spinnaker/spinnaker-kustomize-patches) or a similar implementation.

### MySQL 8+ now required

Due to recent SQL library upgrades, MySQL 5.7 is no longer supported and will fail on startup. You must be running MySQL 8.0+ or an equivalent MariaDB version before upgrading to Armory CD 2.40.3.

### Redis/Valkey 7+ now required

Redis or Valkey 7.0+ is required for Armory CD 2.40.3. Older versions are not supported and may cause failures. Armory already deploys Redis 7+ by default — verify your Redis version before upgrading if you manage your own Redis instance.

### AWS SDK v1 deprecated

AWS SDK v2 support has been introduced across Spinnaker services. AWS SDK v1 is expected to be removed in an upcoming release. If you have custom implementations using SDK v1, begin migrating to the v2 integrations now.

### EDDA support removed

EDDA is no longer supported and will be removed once the AWS SDK v2 migration is complete. If you rely on EDDA, contact the Spinnaker Slack community before upgrading.

### Armory Scale Agent (Kubesvc) deprecation notice

The Armory Scale Agent (Kubesvc) is planned for deprecation in the next major release of Armory CD.

### URL trailing-slash handling changed

Due to Spring Boot changes, a new filter has been added that restores lenient handling of trailing slashes. If you have controllers (in plugins or custom code) that only register a trailing-slash route, those controllers may break. You can adjust or disable this filter per service:

```yaml
url-handler:
  trailing-slash:
    enabled: true          # set false to opt out
    path-patterns:
      - "/**"              # narrow if desired
```

It is recommended to update any affected controllers to handle both paths with and without a trailing slash.

## Known issues

{{< include "known-issues/ki-kubesvc-changelog-migration.md" >}}

## Highlighted updates

### Gate: API token authentication

Spinnaker now supports first-class, revocable API tokens for authenticating programmatic requests against Gate. Tokens are minted, listed, and revoked through a new self-service UI in Deck, persisted in Redis by Gate, and resolved on every inbound request by a dedicated Spring Security chain.

The feature is **off by default**. To enable, add the following to your `gate-local.yml`:

```yaml
api-tokens:
  enabled: true
```

Key capabilities:
- **Per-credential revocation** — revoking one token does not affect other tokens for the same user or service account
- **Bounded lifetime** — user tokens always expire; admin-tunable max lifetimes (90 days for users, 365 days for service accounts by default)
- **IAP-compatible** — tokens use the `X-Spinnaker-Token: spk_…` header, which flows cleanly through GCP IAP
- **Operator observability** — a new `gate.requests` counter tagged with `authType`, `principalKind`, `method`, `statusCode`, and `status`

### ECS: Major performance improvements

ECS caching agents have been migrated to AWS SDK v2 and significantly optimized. Previously, several agents loaded all data for all accounts into memory before filtering. These agents now load only the data relevant to the requested account, significantly reducing memory footprint and database throughput for deployments with large numbers of ECS accounts.

### Microsoft Teams: Jinja template support

The Microsoft Teams notification integration now uses configurable Jinja templates to determine notification payloads, replacing the previously hardcoded message format. Two templates are provided out of the box and can be overridden:

- `event-notification.jinja`
- `pipeline-notification.jinja`

To override with custom templates, set the template path in your `echo-local.yml`:

```yaml
microsoftteams:
  enabled: true
  templatePath: /opt/spinnaker/config/teams-templates
```

**Note:** `status` is now a required field on pipeline notification templates. Users on legacy Outlook webhook endpoints will receive deprecation warnings in logs — see the [migration guide](https://github.com/jasonmcintosh/spinnaker/blob/179e86695004fc8ec6c41ccc5b848a59a2154af1/echo/echo-notifications/src/main/resources/templates/microsoftteams/MIGRATION_GUIDE.md) for details.

### Igor: Jenkins job cancellation

When a Spinnaker pipeline is cancelled, any associated Jenkins job triggered by that pipeline is now also cancelled automatically.

### Webhooks: Stage timeout support

Webhook stages now respect the overridden `stageTimeoutMs` value set on the stage configuration. Previously this value was ignored, causing webhook stages to run until the global timeout elapsed.

### AWS SDK v2: Credentials bridge for non-AWS environments

The AWS SDK v2 credential path now bridges v1 credentials to v2, fixing credential discovery in non-AWS environments such as GKE pods using STS assume-role. Previously the v2 path used `DefaultCredentialsProvider` which could not discover credentials in these environments. All configured v1 `AWSCredentialsProvider` instances (including STS assume-role with token refresh) are now adapted for use by the v2 SDK.

### SpeL support of dash(-) in variable names
SpEL by default tokenizes - as the arithmetic minus operator, not a valid identifier character.
Enabling the following configuration in orca-local.yml now adds support to treat the - as a valid identifier character
during SpeL variable evaluation.

```yaml
expression:
  dashed-identifiers:
    enabled: true #Defaults to false
```

### Orca: Keep expression evaluation errors out of stage errors

By default, Orca merges a stage's expression evaluation errors and warnings into the stage's `exception.details.errors`. To skip that merge for a stage, set `ignoreExpressionEvaluationSummary` in the stage context to any value other than `false`. Orca still stores `expressionEvaluationSummary` in the stage context, and `failOnFailedExpressions` behaves as before ([#8620](https://github.com/spinnaker/spinnaker/pull/8620)).

```json
{
  "type": "wait",
  "ignoreExpressionEvaluationSummary": true
}
```

### Gate: API rate limiting

Gate can limit how many API requests each user or service account makes. Limits are shared across Gate instances through the Redis configured in `redis.connection`. Rate limiting is off by default. When enabled, it starts in learning mode, which logs requests that go over the limit instead of rejecting them with HTTP 429. To enable, add the following to your `gate-local.yml`:

```yaml
armory:
  rate-limit:
    enabled: true
    learning: false     # default true: log over-limit requests without rejecting them
    capacity: 60        # requests per rate-seconds window, default 60
    rate-seconds: 10    # default 10
    capacity-by-role:
      - {role: SPINNAKER_ADMIN, override: 600}
    capacity-by-principal:
      - {principal: jenkins-bot@example.com, override: 2000}
    rules:
      - {name: pipeline-start, methods: [POST], path-patterns: ["/pipelines/**"], capacity: 10, rate-seconds: 60}
```

Requests that match a rule's methods and paths count against that rule's limit instead of the default one. Don't also enable the OSS `rate-limit.enabled` property: Gate fails to start if both are enabled.

### Gate: Private GitHub organization memberships

The GitHub OAuth 2.0 `organization` requirement only sees public organization memberships, so users whose membership is private are rejected. Starting with 2.40.11, Gate can look up the user's membership directly, which includes private memberships ([#8192](https://github.com/spinnaker/spinnaker/pull/8192)). The membership must be active, and the OAuth 2.0 registration needs the `user` or `read:org` scope. This is off by default. To enable, add the following to your `gate-local.yml`:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            provider-requirements:
              organization: my-org
              include-private-memberships: true
```

### Clouddriver: Catch-all policy check for operations

Clouddriver evaluates `spinnaker.deployment.tasks.before.<operation>` for each atomic operation. To write one policy that sees every operation (`runJob`, `deployManifest`, `invokeLambdaFunction`, and so on), enable the catch-all check. Clouddriver then also queries `spinnaker/deployment/tasks/any/before` with `{deploy, operation}`. This is off by default. To enable, add the following to your `clouddriver-local.yml`:

```yaml
armory:
  policy-engine:
    fail-open: false
    evaluate-any-operation: true
    evaluate-any-operation-for: [runJob, invokeLambdaFunction]  # strongly recommended
    evaluate-operation-specific: false                          # optional, default true
```

- `evaluate-any-operation-for` limits the catch-all query to the listed operations. Every other operation skips the extra OPA call. If you leave it empty, every operation is evaluated.
- `evaluate-operation-specific` (default `true`) controls the per-operation `spinnaker.deployment.tasks.before.<operation>` query. Set it to `false` once the catch-all covers your policies, so each operation costs one OPA call instead of two. The two checks are independent.
- With `fail-open: false`, a missing catch-all policy package is treated as a denial.
- Each evaluated operation adds one synchronous OPA call, so keep OPA close to Clouddriver (sidecar or same node) and keep `deny` rules cheap.

### UI

#### Configurable pipeline execution count options

Open source Deck hardcodes the options in the "Show N executions per pipeline" dropdown. Armory Deck now reads them from `executionCountOptions` in `settings-local.js`:

```js
window.spinnakerSettings.executionCountOptions = [5, 10, 25, 100];
```

If the setting is unset or empty, Deck uses the default options (1, 2, 5, 10, 20, 30, 40, 50, 100, 200).
### Fixed issues

- Clouddriver no longer leaves an account without caching agents while its credentials are updated. Handlers now swap an account's agents in one step, so the SQL cache cleanup no longer deletes the account's cached data, such as AWS Lambda data, during the gap ([#8556](https://github.com/spinnaker/spinnaker/pull/8556)).
- Clouddriver no longer re-parses and re-saves every AWS account on each poll when the account definition source returns new instances each time. This stops the repeated caching agent rescheduling, slow appearance of new accounts, and `credentials not found` errors on some pods ([#8588](https://github.com/spinnaker/spinnaker/pull/8588)).
- Orca stage contexts no longer become unreadable because an expression evaluation summary key is too long. Orca records each failing `${...}` sub-expression separately and caps key and description lengths. Set `expression.legacy-evaluation-summary.enabled` to `true` to restore the previous behavior. The property is deprecated and will be removed in 2027.1.0 ([#8640](https://github.com/spinnaker/spinnaker/pull/8640)).
- Clouddriver's SQL cache cleanup no longer deletes cached data, Lambda data in particular, for accounts that are still configured. It skips records that belong to accounts still present in the credentials repositories, and skips the run if it can't read the configured accounts. Set `sql.unknown-agent-cleanup-agent.protectConfiguredAccounts` to `false` to restore the previous behavior ([#8555](https://github.com/spinnaker/spinnaker/pull/8555)).
- Clouddriver restores Cloud Foundry error handling. Cloud Foundry errors keep their error code and description, a 404 returns an empty result again, route creation reuses an existing route when the host, path, or port is already taken, and creating a service binding ignores an already-bound service instance ([#8580](https://github.com/spinnaker/spinnaker/pull/8580)).
- Orca sends the Clouddriver requests that its Retrofit 2 migration left unsent. Clouddriver's cache is refreshed again after stages delete a load balancer, create, update, or delete a security group, destroy a job, or change a Lambda function. Canceling a Run Job stage, or letting it time out, now stops the job instead of leaving it running ([#8144](https://github.com/spinnaker/spinnaker/pull/8144)).
- Clouddriver's SQL task, account definition, and event repositories retry transient database errors, such as failovers, dropped connections, and deadlocks, using the `sql.retries` settings (by default, 5 attempts with a 100 ms backoff). Previously, the retry configuration had no effect and these errors failed on the first attempt ([#8111](https://github.com/spinnaker/spinnaker/pull/8111)).
- ECS accounts pick up changes to their backing AWS account, such as a new region, without restarting Clouddriver ([#8196](https://github.com/spinnaker/spinnaker/pull/8196)).
- Echo compares GitHub webhook signatures in constant time and no longer logs the computed digest ([#8162](https://github.com/spinnaker/spinnaker/pull/8162)).
- Fiat role syncs are faster for installations with many users and restricted resources ([#8136](https://github.com/spinnaker/spinnaker/pull/8136)).
- Fiat renews GitHub App installation tokens. Previously, GitHub team role syncs failed with `401 Bad credentials` about an hour after Fiat started and used stale roles until Fiat restarted ([#8224](https://github.com/spinnaker/spinnaker/pull/8224)).
- A failed GitHub membership refresh no longer removes every user's roles in Fiat. Fiat keeps the last known memberships and retries ([#8224](https://github.com/spinnaker/spinnaker/pull/8224)).
- Front50 no longer overwrites its pipeline cache with an older snapshot when cache refreshes run concurrently ([#8228](https://github.com/spinnaker/spinnaker/pull/8228)).
- Kustomize 3 bakes no longer fail with `yaml: invalid trailing UTF-8 octet` when resource comments contain non-ASCII characters. Rosco ships Kustomize 3.8.10 again instead of 3.10.0.

###  Spinnaker community contributions

There have also been numerous enhancements, fixes, and features across all of Spinnaker's other services. See the
[Spinnaker v1.40.0](https://www.spinnaker.io/changelogs/1.40.0-changelog/) changelog for details.

## Detailed updates

### Bill Of Materials (BOM)

<details><summary>Expand to see the BOM</summary>
<pre class="highlight">
<code>artifactSources:
  dockerRegistry: docker.io/armory
dependencies:
  redis:
    commit: null
    version: 2:2.8.4-2
services:
  clouddriver:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  deck:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  dinghy:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  echo:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  fiat:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  front50:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  gate:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  igor:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  kayenta:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  monitoring-daemon:
    commit: null
    version: 2.26.0
  monitoring-third-party:
    commit: null
    version: 2.26.0
  orca:
    commit: 81289c788efb92bad4ea0a6245a185c0031fa67d
    version: 2.40.19
  rosco:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
  terraformer:
    commit: 919b8afef69449f6e594c80d9096b036032d0f2d
    version: 2.40.19
timestamp: "2026-12-17 02:24:10"
version: 2.40.19
</code>
</pre>
</details>

### Armory


#### Armory Orca - 2.40.18...2.40.19


#### Armory Fiat - 2.40.18...2.40.19


#### Armory Front50 - 2.40.18...2.40.19


#### Armory Gate - 2.40.18...2.40.19


#### Armory Igor - 2.40.18...2.40.19


#### Armory Clouddriver - 2.40.18...2.40.19


#### Armory Deck - 2.40.18...2.40.19


#### Armory Dinghy - 2.40.18...2.40.19


#### Armory Echo - 2.40.18...2.40.19


#### Armory Kayenta - 2.40.18...2.40.19


#### Armory Rosco - 2.40.18...2.40.19


#### Armory Terraformer - 2.40.18...2.40.19



### Spinnaker


#### Spinnaker Orca - 1.40.0


#### Spinnaker Fiat - 1.40.0


#### Spinnaker Front50 - 1.40.0


#### Spinnaker Gate - 1.40.0


#### Spinnaker Igor - 1.40.0


#### Spinnaker Clouddriver - 1.40.0


#### Spinnaker Deck - 1.40.0


#### Spinnaker Dinghy - 1.40.0


#### Spinnaker Echo - 1.40.0


#### Spinnaker Kayenta - 1.40.0


#### Spinnaker Rosco - 1.40.0


#### Spinnaker Terraformer - 1.40.0

