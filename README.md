# OpenXR.NET

This repository contains low-level bindings for OpenXR used in Evergine for .NET 11.
This binding is generated from xr.xml file included in the KhronosRegistry:
https://github.com/KhronosGroup/OpenXR-SDK/blob/main/specification/registry/xr.xml

[![CI](https://github.com/EvergineTeam/OpenXR.NET/actions/workflows/CI.yml/badge.svg)](https://github.com/EvergineTeam/OpenXR.NET/actions/workflows/CI.yml)
[![CD](https://github.com/EvergineTeam/OpenXR.NET/actions/workflows/CD.yml/badge.svg)](https://github.com/EvergineTeam/OpenXR.NET/actions/workflows/CD.yml)
[![Nuget](https://img.shields.io/nuget/v/Evergine.Bindings.OpenXR?logo=nuget)](https://www.nuget.org/packages/Evergine.Bindings.OpenXR)

> Targets .NET 11 (`net11.0`). On .NET 10, stay on `Evergine.Bindings.OpenXR` 2026.11.4.23, the last version built for it.

## Features

- OpenXR 1.0, 1.1
- All OpenXR Extensions
- Raw low level binding using unsafe c# code.
