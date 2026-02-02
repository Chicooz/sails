# Public APIs

## Overview

This document covers the public APIs available in the Sails framework. These APIs are stable and can be used in your applications.

## Sails.load

### Description
Loads the Sails application without starting the server.

### Usage
```javascript
sails.load(configOverride, callback);
```

### Parameters
- `configOverride`: An optional object to override default configurations.
- `callback`: A function to be called after loading is complete.

## Sails.lift

### Description
Loads the Sails application and starts the server.

### Usage
```javascript
sails.lift(configOverride, callback);
```

### Parameters
- `configOverride`: An optional object to override default configurations.
- `callback`: A function to be called after the server is started.

## Sails.lower

### Description
Stops the Sails application.

### Usage
```javascript
sails.lower(callback);
```

### Parameters
- `callback`: A function to be called after the application is stopped.

## Configuration

### Overview

Sails configuration can be customized using various methods including environment variables, configuration files, and programmatic overrides.

### Configuration Files

- `config/env`: Environment-specific settings.
- `config/local.js`: Local development settings.

### Environment Variables

- `NODE_ENV`: Sets the environment (e.g., development, production).
- `PORT`: Sets the port for the server.

### Programmatic Overrides

You can override configurations programmatically by passing an object to `sails.load` or `sails.lift`.
