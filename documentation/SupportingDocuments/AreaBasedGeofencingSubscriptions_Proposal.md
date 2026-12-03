# Proposal: Area-based Geofencing Subscriptions for authorized devices

**Related issue:** [DeviceLocation #462](https://github.com/camaraproject/DeviceLocation/issues/462)  
**Contribution:** LINKS Foundation — ENVELOPE project

## Motivation

The current CAMARA Geofencing Subscriptions API enables applications to monitor a specific device entering or leaving a geographical area. Applications managing multiple devices, such as fleet managers, must create and maintain separate subscriptions for individual devices.

This proposal introduces the possibility of subscribing to geofencing events for multiple authorized devices through an area-based subscription without listing every device in the request.

## Proposed approach

An application would create a subscription specifying a geographical area and a geofencing event type. The API provider would determine which devices the application is authorized to monitor, based on the applicable authorization context or pre-established device associations.
When an eligible device triggers the subscribed event, the application would receive a notification identifying that device. Devices outside the authorized set would not be disclosed.

The existing device-specific subscription mechanism would remain unchanged.

## Fleet management example

A fleet manager operates 100 connected vehicles and has the necessary permissions to receive their location-related events. Instead of creating 100 subscriptions, one for each vehicle, the application creates one subscription for a given area, such as a parking area. When an authorized vehicle enters the area, the provider sends a notification that allows the application to recognize the vehicle. Unrelated vehicles in the same area are not reported.

## ENVELOPE experience

An area-based geofencing prototype was developed and tested in the ENVELOPE project at the Italian outdoor private 5G SA trial site, using location observations supplied by participating smartphones and vehicle on-board units. The prototype demonstrated the possibility of monitoring multiple participating devices within a common geographical area and generating the corresponding geofencing notifications.

The prototype did not implement CAMARA-aligned multi-device authorization, consent or group management.

## Points for discussion

1. How should the set of authorized devices be determined for an area-based subscription?
2. How should area-based subscriptions be distinguished from device-specific subscriptions, and how should devices be identified in notifications?


This document is a preliminary proposal for discussion. It does not modify the [Geofencing Subscriptions OpenAPI definition](https://github.com/camaraproject/DeviceLocation/blob/main/code/API_definitions/geofencing-subscriptions.yaml).
