# What Do We Build?
- A webservice, simplifying the management of Kubernetes resources and enforcing security policies on them.

# User Stories
- As a developer, I want to create a resource on Kubernetes, so that I don't have to deal with Kubernetes API and `kubectl`
- As a developer, I want to be sure that my resource is compliant with security policies, so that I don't have to worry about security issues in infrastructure configuration
- As a security engineer, I want Kubernetes resources to be checked in runtime, so that system stays compliant with security policies even if resources were created outside of the webservice
- As a security engineer, I want to have mTLS between services, so that zero-trust security model is enforced

# Core Principles


# Out of Scope
- Templating
- Versioning
- Drift Detection

# mTLS
- Implemented on LinkerD
- user certificate - non-kubernetes workload
- Every new Deployment gets its own certificate and identity. By default, all non-authorised traffic is restricted. `config.linkerd.io/default-inbound-policy: "deny"`
- User can download certificate for his identity: `alice.users.serviceaccount.identity.linkerd.cluster.local`. They can set access to the deployments for particular users and services

# Validation
- static analysis on server: `kube-linter` and `checkov`
- Kyverno after resource was created. Prevents violations in runtime.

# Repository

## Users

- `userId`

## Resources

- `id`
- `userId`

## Authorization Policies

- `id`
- `source: ResourceId`
- `destination: ResourceId`

# API Design

```
POST /users -> UserId
{
    name: string
}

GET /users/me/certificate -> Certificate

PUT /authorizationpolicies -> AuthorizationPolicyId
{
    source: ResourceId,
    destination: ResourceId
}

DELETE /authorizationpolicies/{id}

// Submits resource for validation. If validation is successful, resource is created and user gets access to it. Otherwise, error is returned
POST /resources -> ResourceId
{
    content: string
}

// Updates resource content. If validation is successful, resource is updated and user keeps access to it. Otherwise, error is returned
PATCH /resources/{id}
{
    content: string
}

DELETE /resources/{id}
```

![Linkerd mTLS](scheme.tldr)

## Links
- https://linkerd.io/2-edge/tasks/adding-non-kubernetes-workloads/
- https://cert-manager.io/docs/installation/
