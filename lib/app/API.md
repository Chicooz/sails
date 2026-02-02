# Public APIs

This document provides an overview of the public APIs available in Sails.

## Sails Object

The `Sails` object is the main entry point for interacting with the Sails framework. It is an instance of an EventEmitter and provides methods for loading, lifting, and lowering the application.

### Methods

- `lift(configOverride, cb)`: Loads the app and starts all attached servers.
- `lower(cb)`: Stops the app and performs cleanup.
- `getBaseurl()`: Returns the base URL of the application.
- `request(req, res)`: Handles incoming requests.

## Configuration

Sails configuration can be accessed and modified through the `sails.config` object. This object contains all the configuration settings for the application.

## Events

Sails emits several events during its lifecycle, such as `lifted`, `ready`, and `lower`. These events can be listened to for custom behavior.