Welcome to the service-cache wiki! In this wiki, you will learn how service-cache help you enhance the service performance and reduce latency by using cache.

# Tagging service

When you want to enable cache for a service, what you have to do is simply adding a label for the service.

You could use different types of labels for different purposes of service cache.

## Cache for the whole service

```yaml
metadata:
  annotations:
    service-cache.github.io/default: "true"
```

## Cache for only some of URIs of the service

```yaml
metadata:
  annotations:
    service-cache.github.io/default: 'true'
    service-cache.github.io/URLs: '["/foo", "/bar"]'
```

or disabled caching by default, but allow caching for some of resources:

```yaml
metadata:
  annotations:
    service-cache.github.io/default: 'false'
    service-cache.github.io/URLs: '["/foo", "/bar"]'
```

# Create Custom Resource

An alternative way to add cache for services is, create a custom resource, in this wiki, we say it 'ServiceCache'. By creating a ServiceCache resource, you tell Service Cache what service and its resources are going to be cached.

# Under the hood

To process above two ways of caching for services, you need to deploy a kubernetes operator. The kubernetes operator monitors services and ServiceCache and correlates them.

The kubernetes operator has two controllers, each of them is used to do following.

## service's annotation

The first Kubernetes controller is used to monitor what services are to be service-cache enabled. When a service is annotated, the kubernetes controller creates a custom resource - ServiceCache for it.

When the annotations in a service are updated or deleted, its corresponding ServiceCache object is also updated and deleted.

## Custom Resource - ServiceCache

The second Kubernetes controller is used to monitor ServiceCache. Once it knows a ServiceCache has been created or updated, it checks and ensures the service related to this ServiceCache is annotated and synced.

When a ServiceCache object is deleted, the operator also removes the annotations from the related service.

## Envoy filter

An Envoy filter is added to retrieve value from cache if the accessed URI is matched by annotations.