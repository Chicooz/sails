# Public APIs

This document covers the public APIs available in the Sails framework. It provides an overview of the methods and properties that are intended for use by developers building applications with Sails.

## Sails Object

The `sails` object is the main application instance and provides access to various methods and properties.

### Methods

- `sails.lift([config], [callback])`: Lifts the Sails application with the specified configuration.
- `sails.lower([callback])`: Lowers the Sails application, shutting down any running servers.
- `sails.getBaseurl()`: Returns the base URL of the application.

### Properties

- `sails.config`: The configuration object for the application.
- `sails.hooks`: An object containing all loaded hooks.
- `sails.models`: An object containing all loaded models.

## Configuration

Sails configuration can be customized through various means, including environment variables, configuration files, and programmatic overrides.

### Configuration Files

Configuration files are located in the `config` directory of a Sails application. They are automatically loaded and merged into the `sails.config` object.

### Environment Variables

Environment variables can be used to override configuration options. Common variables include `NODE_ENV` for setting the environment and `PORT` for setting the server port.

### Programmatic Configuration

Configuration can also be passed programmatically when lifting the application using the `sails.lift()` method.

## Hooks

Hooks are modular components that add functionality to a Sails application. They can be customized or replaced with custom implementations.

### Built-in Hooks

Sails includes several built-in hooks, such as `blueprints`, `controllers`, `orm`, and `sockets`. Each hook can be configured or disabled as needed.

### Custom Hooks

Developers can create custom hooks to extend the functionality of their Sails applications. Custom hooks are defined in the `api/hooks` directory.

## Middleware

Sails uses middleware to process incoming requests. Middleware can be added or customized in the `config/http.js` file.

## FAQ

For more information on using Sails, please refer to the official [Sails documentation](http://sailsjs.org/documentation) or the [Sails GitHub repository](https://github.com/balderdashy/sails).