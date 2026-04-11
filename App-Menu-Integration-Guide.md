# App Menu Integration Guide

App Menu lets external applications publish menu categories and menu items into a FluidBars panel that follows the foreground app.

## When To Use It

Use App Menu when you want a macOS-style shared menu bar experience driven by the currently focused application.

## Integration Options

- Named Pipe transport
- Local HTTP transport

## High-Level Flow

1. Ensure the App Menu plugin is active in FluidBars.
2. Open a transport connection from the external app.
3. Register the app instance.
4. Push the current menu categories and items.
5. Handle callbacks using the mode your integration chooses.

## Next Pages

- [App Menu](App-Menu)
- [App Menu IPC Reference](App-Menu-IPC-Reference)