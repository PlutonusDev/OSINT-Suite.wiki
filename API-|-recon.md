# Recon

This page declares the API for the root of a reconnaissance job.

## Structure

> **Suite>** recon `[options]` `<type>`

Begin reconnaissance.

Options:

| Short | Long | Causes |
|----|-----------|--------------------------|
| -d | --deep | Deep reconnaissance. |
| -v | --verbose | Show debug messages. |
|  | --help | output usage information |

Types:

| Type | Description |
|----|-----------|
| phone | Landline and mobile lookup |
| social | ~Social profile lookup~ |
| domain | DNS, WhoIS, and network scan |