---
title: "Example: Changing ABAP-Managed Data Using a Python Application"
source: "https://help.sap.com/docs/abap-cloud/abap-integration-connectivity/changing-data?locale=en-US"
author:
published:
created: 2026-04-09
description: "From a simple Python application used as an example, you learn how to insert anddelete data into a database table using exposed writable CDS view entities and an SQLservice."
tags:
  - "clippings"
---
## ABAP Integration and Connectivity

## Example: Changing ABAP-Managed Data Using a Python Application

From a simple Python application used as an example, you learn how to insert and delete data into a database table using exposed writable CDS view entities and an SQL service.

A Python code sample is used to provide a compact and easy-to-read example. The Python ODBC plugin pyodbc also supports ODBC array input, which is also demonstrated using the Python sample code.

The Python sample code performs the following:

- Inserting rows using an INSERT … VALUES statement with parameter markers (array input)
- Doubling the number of rows using an INSERT … SELECT statement
- Deleting rows using an array DELETE statement with parameter markers

A subsequent DELETE is used to clean up the table. fast\_executemany=True is used so that the array data is sent to the ABAP back end in one package. As a result, the array operation is performed in one database transaction.

The output of the Python program could look as follows: