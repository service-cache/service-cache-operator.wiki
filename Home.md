Welcome to the service-cache wiki! In this wiki, you will learn how service-cache help you enhance the service performance and reduce latency by using cache.

# Tagging service

When you want to enable cache for a service, what you have to do is simply adding a label for the service.

You could use different types of labels for different purposes of service cache.

## Cache for the whole service

```yaml
metadata:
  annotations:
    service-cache.github.io/default: true
```

## Cache for only some of URIs of the service

```yaml
metadata:
  annotations:
    service-cache.github.io/default: true
    service-cache.github.io/URLs: "[\"/foo\", \"/bar\"]"
```

or disabled caching by default, but allow caching for some of resources:

```yaml
metadata:
  annotations:
    service-cache.github.io/default: false
    service-cache.github.io/URLs: "[\"/foo\", \"/bar\"]"
```

# Under the hood

## Processing annotations

A Kubernetes controller is used to monitor what services are to be service-cache enabled.

## Envoy filter

An Envoy filter is added to retrieve value from cache if the accessed URI is matched by annotations.