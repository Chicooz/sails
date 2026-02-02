# Configuration

This document provides an overview of the configuration options available in Sails.

## Default Configuration

The default configuration is defined in `lib/app/configuration/defaultHooks.js` and `lib/app/configuration/rc.js`. These files set up the default hooks and load the `.sailsrc` file if it exists.

## Custom Configuration

Users can override the default configuration by providing their own configuration files or by passing options to `sails.load()` or `sails.lift()`.

## Environment Variables

Sails supports configuration via environment variables. For example, you can set the `NODE_ENV` variable to change the environment setting.

## Command-line Options

Sails can be configured using command-line options. These options take precedence over other configuration methods.

## Hooks

Hooks are loaded in a specific order, as defined in `defaultHooks.js`. Users can customize which hooks are loaded by modifying the `loadHooks` configuration option.