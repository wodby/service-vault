# Vault service for Kubernetes on Wodby

Run HashiCorp Vault, the secrets manager, as a service for Kubernetes applications managed by
Wodby.

This repository defines the Wodby service manifests and operational
configuration for Vault.

- [Browse Wodby services](https://wodby.com/services)
- [Wodby service documentation](https://wodby.com/docs/2.0/services/)
- [Service manifest reference](https://wodby.com/docs/2.0/services/template/)

## Wodby stacks using this service

- [Vault application stack](https://github.com/wodby/stack-vault)

## Service overview

| Property | Manifest configuration |
| --- | --- |
| Service name | `vault` |
| Type | Service |
| Versions | `2.2` by default |
| Workloads | `main` (Statefulset, primary) |
| Containers | `vault` using `hashicorp/vault` |
| Endpoints | `vault`: HTTP 8200 (main, public) |
| Service links | None |
| Application build | Not buildable from application source |
| Helm | chart `oci://registry-1.docker.io/wodby/stateful`; version `0.4.0` |
| Configuration and operations | 1 volumes, 1 configs |

## Sign in

Vault answers at the service's HTTPS domain, with the web UI at `/ui/`. The first deployment creates the `admin` user
with the **Admin password** you set; sign in with the **Username** method. The password setting is used only once;
change the password in Vault afterwards.

A KV version 2 secrets engine is enabled at `secret/`. Give applications their own auth method and policy, such as
AppRole, rather than the admin user.

## Unsealing and backups

Vault unseals itself on every start with its unseal key, which Wodby keeps on the volume encrypted with a key it
generates for the service (token `seal_key`). Never change that key: Vault can't unseal its data without it.

Wodby doesn't back up Vault. Save Raft snapshots with `vault operator raft snapshot save`.

## License

HashiCorp Vault is licensed under the [Business Source License 1.1](https://github.com/hashicorp/vault/blob/main/LICENSE).
This repository contains only the Wodby service manifest and runs the official `hashicorp/vault` image.

## Use this service

Use this service through [Vault application stack](https://github.com/wodby/stack-vault), or reference
`vault` from a custom Wodby stack.

A service is a reusable component and does not deploy by itself. The stack
defines its links, settings, versions, resources, and relationship to the rest
of the application.

## Maintain a custom version

1. Fork this repository.
2. Edit the service manifest and referenced files.
3. Import the repository as a [Git-backed service](https://wodby.com/docs/2.0/services/create/#create-a-git-backed-service).
4. Reference the service from a stack manifest.

Keep service, workload, container, endpoint, link, volume, config, and
derivative names stable unless dependent stacks and app-level overrides are
updated at the same time.

Validate the manifests with:

```bash
wodby service validate-manifest service.yml --org <org-id> --include GUIDANCE.md
```

See the [service manifest reference](https://wodby.com/docs/2.0/services/template/) and the [managed services index](https://github.com/wodby/services).
