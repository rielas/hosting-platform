# What Do We Build?
- A webservice, simplifying the management of Kubernetes resources and enforcing security policies on them.

# User Stories
- As a developer, I want to create a resource on Kubernetes, so that I don't have to deal with Kubernetes API and `kubectl`
- As a developer, I want to be sure that my resource is compliant with security policies, so that I don't have to worry about security issues in infrastructure configuration
- As a security engineer, I want Kubernetes resources to be checked in runtime, so that system stays compliant with security policies even if resources were created outside of the webservice
- As a security engineer, I want to have mTLS between services, so that zero-trust security model is enforced

# What options are we taking off the table that I’d consider in a real situation?

- Using ready-to-use solutions like *Spotify Backstage* or *Rancher*
- Use Helmcharts and helm repository for validation and app management

# Core Principles


# Out of Scope
- Templating
- Versioning
- Drift Detection

# Repository

- Can be in-cluster CRD.
- SQL DB. Familiar for developers, easier to implement complex queries, can be used for audit logs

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
{
    publicKey: base64(string),
}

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

# Requesting Certificates for User Identities

User identity: `alice.users.serviceaccount.identity.linkerd.cluster.local`
Resources Service creates Certificate CRD, which is picked up by cert-manager and certificate is issued for the user. Resource Service then allows user to download the certificate and use it for mTLS authentication.

# Architecture

[tldraw](https://www.tldraw.com/f/WKUKsfj5ciC5WQz69rYke?d=v-809.-953.2410.1393.j5BObDYI3OpuzwwSYyqnw)

## Links
- https://cert-manager.io/docs/usage/certificaterequest/
- https://linkerd.io/2-edge/tasks/adding-non-kubernetes-workloads/
- https://cert-manager.io/docs/installation/

![Linkerd mTLS](scheme.tldr)
